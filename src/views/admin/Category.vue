<script setup>
import api from '@/service/api';
import { FilterMatchMode } from '@primevue/core/api';
import { useToast } from 'primevue/usetoast';
import { onMounted, reactive, ref, watch } from 'vue';

import Button from 'primevue/button';
import Column from 'primevue/column';
import DataTable from 'primevue/datatable';
import Dialog from 'primevue/dialog';
import IconField from 'primevue/iconfield';
import InputIcon from 'primevue/inputicon';
import InputText from 'primevue/inputtext';
import Tab from 'primevue/tab';
import TabList from 'primevue/tablist';
import TabPanel from 'primevue/tabpanel';
import TabPanels from 'primevue/tabpanels';
import Tabs from 'primevue/tabs';
import Tag from 'primevue/tag';
import Textarea from 'primevue/textarea';

const toast = useToast();

const activeTab = ref('categories'); // 'categories' | 'brands'
const loadingCategories = ref(true);
const loadingBrands = ref(true);

const categories = ref([]);
const brands = ref([]);

const searchQuery = ref('');
const filters = ref({
    global: { value: null, matchMode: FilterMatchMode.CONTAINS }
});

watch(searchQuery, (val) => {
    filters.value.global.value = val || null;
});

const itemDialog = ref(false);
const statusDialog = ref(false);
const isSaving = ref(false);
const isTogglingStatus = ref(false);

const dialogEntity = ref('categories'); // 'categories' | 'brands'
const selectedItem = ref(null);
const statusEntity = ref('categories');

const form = reactive({
    id: null,
    name: '',
    description: ''
});

const errors = reactive({});

const isBrandEntity = (entity) => entity === 'brands';
const singularLabel = (entity) => (isBrandEntity(entity) ? 'Marca' : 'Categoría');
const pluralLabel = (entity) => (isBrandEntity(entity) ? 'Marcas' : 'Categorías');
const endpointFor = (entity) => (isBrandEntity(entity) ? '/brands' : '/categories');

const resetForm = () => {
    Object.assign(form, { id: null, name: '', description: '' });
    clearErrors();
};

const clearErrors = () => {
    Object.keys(errors).forEach((k) => delete errors[k]);
};

const fetchCategories = async () => {
    loadingCategories.value = true;
    try {
        const response = await api.get('/categories');
        categories.value = response.data.data || response.data || [];
    } catch (error) {
        toast.add({
            severity: 'error',
            summary: 'Error',
            detail: 'No se pudieron cargar las categorías.',
            life: 4000
        });
    } finally {
        loadingCategories.value = false;
    }
};

const fetchBrands = async () => {
    loadingBrands.value = true;
    try {
        const response = await api.get('/brands');
        brands.value = response.data.data || response.data || [];
    } catch (error) {
        toast.add({
            severity: 'error',
            summary: 'Error',
            detail: 'No se pudieron cargar las marcas.',
            life: 4000
        });
    } finally {
        loadingBrands.value = false;
    }
};

const openNew = (entity = activeTab.value) => {
    dialogEntity.value = entity;
    resetForm();
    itemDialog.value = true;
};

const editItem = (item, entity = activeTab.value) => {
    dialogEntity.value = entity;
    resetForm();
    Object.assign(form, {
        id: item.id,
        name: item.name,
        description: item.description || ''
    });
    itemDialog.value = true;
};

const validateFrontend = () => {
    clearErrors();
    let valid = true;
    const label = singularLabel(dialogEntity.value).toLowerCase();
    const list = isBrandEntity(dialogEntity.value) ? brands.value : categories.value;

    if (!form.name.trim()) {
        errors.name = `El nombre de la ${label} es obligatorio.`;
        valid = false;
    } else {
        const isDuplicate = list.some(
            (entry) =>
                entry.name?.trim().toLowerCase() === form.name.trim().toLowerCase() &&
                entry.id !== form.id
        );
        if (isDuplicate) {
            errors.name = `Esta ${label} ya existe.`;
            valid = false;
        }
    }

    return valid;
};

const saveItem = async () => {
    if (!validateFrontend()) return;
    isSaving.value = true;

    const base = endpointFor(dialogEntity.value);
    const label = singularLabel(dialogEntity.value);
    const payload = {
        name: form.name.trim(),
        description: form.description?.trim() || null
    };

    try {
        if (form.id) {
            await api.put(`${base}/${form.id}`, payload);
            toast.add({
                severity: 'success',
                summary: 'Éxito',
                detail: `${label} actualizada.`,
                life: 3000
            });
        } else {
            await api.post(base, payload);
            toast.add({
                severity: 'success',
                summary: 'Éxito',
                detail: `${label} registrada.`,
                life: 3000
            });
        }

        itemDialog.value = false;
        if (isBrandEntity(dialogEntity.value)) {
            await fetchBrands();
        } else {
            await fetchCategories();
        }
    } catch (err) {
        if (err.response && err.response.status === 422) {
            const backendErrors = err.response.data.errors || {};
            Object.keys(backendErrors).forEach((key) => {
                errors[key] = backendErrors[key][0];
            });
            toast.add({
                severity: 'warn',
                summary: 'Validación',
                detail: 'Revisa los campos del formulario.',
                life: 4000
            });
        } else {
            toast.add({
                severity: 'error',
                summary: 'Error',
                detail: 'Ocurrió un error al procesar la solicitud.',
                life: 4000
            });
        }
    } finally {
        isSaving.value = false;
    }
};

const confirmToggleStatus = (item, entity = activeTab.value) => {
    statusEntity.value = entity;
    selectedItem.value = item;
    statusDialog.value = true;
};

const toggleStatus = async () => {
    if (!selectedItem.value) return;
    isTogglingStatus.value = true;

    const base = endpointFor(statusEntity.value);
    const item = selectedItem.value;
    const nextStatus = !Boolean(item.status);

    try {
        try {
            await api.patch(`${base}/${item.id}/status`);
        } catch (patchErr) {
            const code = patchErr.response?.status;
            if (code === 404 || code === 405) {
                await api.put(`${base}/${item.id}`, {
                    name: item.name,
                    description: item.description ?? null,
                    status: nextStatus
                });
            } else {
                throw patchErr;
            }
        }

        toast.add({
            severity: 'success',
            summary: 'Éxito',
            detail: `Estado cambiado a ${nextStatus ? 'Activo' : 'Inactivo'}.`,
            life: 3000
        });
        statusDialog.value = false;

        if (isBrandEntity(statusEntity.value)) {
            await fetchBrands();
        } else {
            await fetchCategories();
        }
    } catch (err) {
        toast.add({
            severity: 'error',
            summary: 'Error',
            detail: 'No se pudo cambiar el estado.',
            life: 4000
        });
    } finally {
        isTogglingStatus.value = false;
    }
};

onMounted(() => {
    fetchCategories();
    fetchBrands();
});
</script>

<template>
    <div class="surface-ground p-4 border-round-xl">
        <!-- HEADER -->
        <div class="flex flex-column md:flex-row justify-content-between align-items-start md:align-items-center mb-4 gap-3">
            <div>
                <h2 class="text-3xl font-black text-900 m-0">Categorías y Marcas</h2>
                <p class="text-500 text-sm m-0">Clasificación de productos y gestión de marcas del catálogo</p>
            </div>
            <div class="flex gap-2">
                <Button
                    :label="activeTab === 'brands' ? 'Nueva Marca' : 'Nueva Categoría'"
                    icon="pi pi-plus"
                    class="border-round-3xl"
                    style="background-color: #2D62A3; border-color: #2D62A3;"
                    @click="openNew(activeTab)"
                />
            </div>
        </div>

        <!-- CONTENEDOR PRINCIPAL -->
        <div class="surface-card p-4 border-round-xl shadow-1">
            <div class="flex flex-column md:flex-row justify-content-between align-items-stretch md:align-items-center gap-3 mb-3">
                <IconField iconPosition="left" class="w-full md:w-20rem">
                    <InputIcon class="pi pi-search" />
                    <InputText
                        v-model="searchQuery"
                        :placeholder="activeTab === 'brands' ? 'Buscar marca...' : 'Buscar categoría...'"
                        class="p-inputtext-sm w-full"
                    />
                </IconField>
                <Button
                    v-if="searchQuery"
                    icon="pi pi-times"
                    label="Limpiar"
                    text
                    severity="secondary"
                    size="small"
                    @click="searchQuery = ''"
                />
            </div>

            <Tabs v-model:value="activeTab">
                <TabList>
                    <Tab value="categories">
                        <i class="pi pi-tags mr-2" />
                        Categorías ({{ categories.length }})
                    </Tab>
                    <Tab value="brands">
                        <i class="pi pi-verified mr-2" />
                        Marcas ({{ brands.length }})
                    </Tab>
                </TabList>

                <TabPanels class="px-0 pb-0">
                    <!-- PESTAÑA CATEGORÍAS -->
                    <TabPanel value="categories">
                        <DataTable
                            :value="categories"
                            :loading="loadingCategories"
                            :filters="filters"
                            :globalFilterFields="['name', 'description']"
                            paginator
                            :rows="10"
                            responsiveLayout="scroll"
                            class="p-datatable-sm"
                        >
                            <template #empty>
                                <div class="text-center py-4 text-500">No se encontraron categorías.</div>
                            </template>

                            <Column field="name" header="Nombre" sortable>
                                <template #body="slotProps">
                                    <span class="font-bold text-900">{{ slotProps.data.name }}</span>
                                </template>
                            </Column>

                            <Column field="description" header="Descripción">
                                <template #body="slotProps">
                                    <span class="text-600">{{ slotProps.data.description || 'Sin descripción' }}</span>
                                </template>
                            </Column>

                            <Column field="status" header="Estado" sortable>
                                <template #body="slotProps">
                                    <Tag
                                        :value="slotProps.data.status ? 'Activo' : 'Inactivo'"
                                        :severity="slotProps.data.status ? 'success' : 'secondary'"
                                    />
                                </template>
                            </Column>

                            <Column header="Acciones" style="width: 120px">
                                <template #body="slotProps">
                                    <div class="flex gap-1">
                                        <Button
                                            icon="pi pi-pencil"
                                            text
                                            rounded
                                            severity="secondary"
                                            @click="editItem(slotProps.data, 'categories')"
                                        />
                                        <Button
                                            :icon="slotProps.data.status ? 'pi pi-eye-slash' : 'pi pi-eye'"
                                            text
                                            rounded
                                            :severity="slotProps.data.status ? 'warn' : 'success'"
                                            @click="confirmToggleStatus(slotProps.data, 'categories')"
                                        />
                                    </div>
                                </template>
                            </Column>
                        </DataTable>
                    </TabPanel>

                    <!-- PESTAÑA MARCAS -->
                    <TabPanel value="brands">
                        <DataTable
                            :value="brands"
                            :loading="loadingBrands"
                            :filters="filters"
                            :globalFilterFields="['name', 'description']"
                            paginator
                            :rows="10"
                            responsiveLayout="scroll"
                            class="p-datatable-sm"
                        >
                            <template #empty>
                                <div class="text-center py-4 text-500">No se encontraron marcas.</div>
                            </template>

                            <Column field="name" header="Nombre" sortable>
                                <template #body="slotProps">
                                    <span class="font-bold text-900">{{ slotProps.data.name }}</span>
                                </template>
                            </Column>

                            <Column field="description" header="Descripción">
                                <template #body="slotProps">
                                    <span class="text-600">{{ slotProps.data.description || 'Sin descripción' }}</span>
                                </template>
                            </Column>

                            <Column field="status" header="Estado" sortable>
                                <template #body="slotProps">
                                    <Tag
                                        :value="slotProps.data.status ? 'Activo' : 'Inactivo'"
                                        :severity="slotProps.data.status ? 'success' : 'secondary'"
                                    />
                                </template>
                            </Column>

                            <Column header="Acciones" style="width: 120px">
                                <template #body="slotProps">
                                    <div class="flex gap-1">
                                        <Button
                                            icon="pi pi-pencil"
                                            text
                                            rounded
                                            severity="secondary"
                                            @click="editItem(slotProps.data, 'brands')"
                                        />
                                        <Button
                                            :icon="slotProps.data.status ? 'pi pi-eye-slash' : 'pi pi-eye'"
                                            text
                                            rounded
                                            :severity="slotProps.data.status ? 'warn' : 'success'"
                                            @click="confirmToggleStatus(slotProps.data, 'brands')"
                                        />
                                    </div>
                                </template>
                            </Column>
                        </DataTable>
                    </TabPanel>
                </TabPanels>
            </Tabs>
        </div>

        <!-- MODAL CREAR / EDITAR -->
        <Dialog
            v-model:visible="itemDialog"
            :header="form.id ? `Editar ${singularLabel(dialogEntity)}` : `Nueva ${singularLabel(dialogEntity)}`"
            modal
            class="p-fluid w-full max-w-28rem"
        >
            <div class="field mb-3">
                <label class="font-bold text-xs text-700 uppercase">Nombre *</label>
                <InputText
                    v-model="form.name"
                    :invalid="!!errors.name"
                    :placeholder="isBrandEntity(dialogEntity) ? 'Ej. Schneider Electric' : 'Ej. Materiales Eléctricos'"
                />
                <small class="text-red-500" v-if="errors.name">{{ errors.name }}</small>
            </div>

            <div class="field mb-3">
                <label class="font-bold text-xs text-700 uppercase">Descripción</label>
                <Textarea
                    v-model="form.description"
                    rows="3"
                    :placeholder="`Detalles o alcance de la ${singularLabel(dialogEntity).toLowerCase()}...`"
                />
            </div>

            <template #footer>
                <Button label="Cancelar" text severity="secondary" @click="itemDialog = false" />
                <Button
                    label="Guardar"
                    :loading="isSaving"
                    style="background-color: #2D62A3; border-color: #2D62A3;"
                    @click="saveItem"
                />
            </template>
        </Dialog>

        <!-- MODAL ESTADO -->
        <Dialog v-model:visible="statusDialog" header="Cambiar Estado" modal class="w-full max-w-25rem">
            <p>
                ¿Deseas cambiar el estado de la {{ singularLabel(statusEntity).toLowerCase() }}
                <strong>{{ selectedItem?.name }}</strong> a
                <strong>{{ selectedItem?.status ? 'Inactivo' : 'Activo' }}</strong>?
            </p>
            <template #footer>
                <Button label="Cancelar" text severity="secondary" @click="statusDialog = false" />
                <Button label="Confirmar" severity="primary" :loading="isTogglingStatus" @click="toggleStatus" />
            </template>
        </Dialog>
    </div>
</template>