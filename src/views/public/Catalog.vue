<script setup>
import api from '@/service/api';
import { useAuthStore } from '@/stores/auth';
import { useCartStore } from '@/stores/cart';
import { computed, onMounted, ref, watch } from 'vue';
import { useRoute, useRouter } from 'vue-router';

import Button from 'primevue/button';
import Select from 'primevue/select';
import Toast from 'primevue/toast';
import { useToast } from 'primevue/usetoast';

const route = useRoute();
const router = useRouter();
const cart = useCartStore();
const auth = useAuthStore();
const toast = useToast();

const products = ref([]);
const categories = ref([]);
const brands = ref([]);

const selectedCategory = ref(null);
const selectedBrand = ref(null);

const sortOrder = ref('name-asc');
const loading = ref(true);

const sortOptions = [
    { label: 'Nombre (A-Z)', value: 'name-asc' },
    { label: 'Nombre (Z-A)', value: 'name-desc' },
    { label: 'Precio: Menor a Mayor', value: 'price-asc' },
    { label: 'Precio: Mayor a Menor', value: 'price-desc' }
];

const getCartQuantity = (productId) => {
    const items = cart.items || [];
    const found = items.find((item) => {
        const id = item.id ?? item.product?.id ?? item.product_id;
        return id === productId;
    });
    return Number(found?.quantity || 0);
};

const isAtMaxStock = (prod) => {
    const stock = Number(prod.stock ?? 0);
    return stock <= 0 || getCartQuantity(prod.id) >= stock;
};

const addToCart = (prod) => {
    const stock = Number(prod.stock ?? 0);
    const currentQty = getCartQuantity(prod.id);

    if (stock <= 0 || currentQty >= stock) {
        toast.add({
            severity: 'warn',
            summary: 'Stock máximo alcanzado',
            detail: `Solo hay ${stock} unidad(es) disponible(s) de "${prod.name}".`,
            life: 3000
        });
        return;
    }

    cart.addItem(prod);
};

const fetchCatalogData = async () => {
    loading.value = true;
    try {
        const params = {};
        if (route.query.search) params.search = route.query.search;
        if (selectedCategory.value) params.category_id = selectedCategory.value;
        if (selectedBrand.value) params.brand_id = selectedBrand.value;

        const [prodRes, catRes, brandRes] = await Promise.all([
            api.get('/products', { params }),
            api.get('/categories'),
            api.get('/brands')
        ]);

        const rawProducts = prodRes.data.data || prodRes.data || [];
        const rawCategories = catRes.data.data || catRes.data || [];
        const rawBrands = brandRes.data.data || brandRes.data || [];

        categories.value = rawCategories.filter(c => c.status !== false && c.status !== 0);
        brands.value = rawBrands.filter(b => b.status !== false && b.status !== 0);

        products.value = rawProducts.filter(p => {
            const isProductActive = (p.status === undefined || p.status === null || Boolean(p.status)) && Number(p.stock) > 0;
            const categoryInactive = p.category && (p.category.status === false || p.category.status === 0);
            const brandInactive = p.brand && (p.brand.status === false || p.brand.status === 0);

            return isProductActive && !categoryInactive && !brandInactive;
        });
    } catch (err) {
        console.error('Error al cargar catálogo:', err);
    } finally {
        loading.value = false;
    }
};

const filterByCategory = (catId) => {
    selectedCategory.value = catId;
    fetchCatalogData();
};

const filterByBrand = (brandId) => {
    selectedBrand.value = brandId;
    fetchCatalogData();
};

watch(() => route.query.search, () => {
    fetchCatalogData();
});

const filteredProducts = computed(() => {
    let list = [...products.value];
    const searchQuery = (route.query.search || '').toString().toLowerCase().trim();
    if (searchQuery) {
        list = list.filter(p => {
            const nameMatch = p.name?.toLowerCase().includes(searchQuery);
            const descMatch = p.description?.toLowerCase().includes(searchQuery);
            const catMatch = p.category?.name?.toLowerCase().includes(searchQuery);
            const brandMatch = p.brand?.name?.toLowerCase().includes(searchQuery);

            return nameMatch || descMatch || catMatch || brandMatch;
        });
    }

    if (sortOrder.value === 'name-asc') list.sort((a, b) => a.name.localeCompare(b.name));
    if (sortOrder.value === 'name-desc') list.sort((a, b) => b.name.localeCompare(a.name));
    if (sortOrder.value === 'price-asc') {
        list.sort((a, b) => Number(a.sale_price || a.price) - Number(b.sale_price || b.price));
    }
    if (sortOrder.value === 'price-desc') {
        list.sort((a, b) => Number(b.sale_price || b.price) - Number(a.sale_price || a.price));
    }

    return list;
});

onMounted(async () => {
    if (typeof fetchCatalogData === 'function') {
        fetchCatalogData();
    }

    const paymentId = Array.isArray(route.query.payment_id)
        ? route.query.payment_id[0]
        : route.query.payment_id;

    const rawStatus = Array.isArray(route.query.status)
        ? route.query.status[0]
        : (route.query.collection_status || route.query.status);

    const orderId = Array.isArray(route.query.external_reference)
        ? route.query.external_reference[0]
        : (route.query.external_reference || route.query.order_id);

    const statusString = String(rawStatus || '').toLowerCase();

    if (paymentId && (statusString === 'approved' || statusString === 'success')) {
        try {
            await api.post('/payments/confirm', {
                order_id: orderId,
                payment_id: paymentId,
                status: statusString
            });

            toast.add({
                severity: 'success',
                summary: '¡Pago Confirmado!',
                detail: orderId ? `Tu orden #${orderId} se completó con éxito.` : 'Tu compra fue procesada correctamente.',
                life: 6000
            });

            localStorage.removeItem('cart');
            router.replace({ path: route.path, query: {} });

        } catch (error) {
            console.error('Error al registrar el pago en la BD:', error);
        }
    }
});
</script>

<template>
    <div class="min-h-screen surface-ground py-4">
        <!-- Notificación Flotante -->
        <Toast />

        <div class="mx-auto px-4" style="max-width: 1200px;">
            <div class="grid">
                <!-- Sidebar (Categorías + Marcas) -->
                <div class="col-12 md:col-3">
                    <!-- Sidebar Categorías -->
                    <div class="surface-card p-3 border-round shadow-1 mb-3">
                        <h5 class="mb-3 font-bold text-900">Categorías</h5>
                        <ul class="list-none p-0 m-0">
                            <li
                                class="py-2 px-3 border-round cursor-pointer hover:surface-hover mb-1 flex align-items-center"
                                :style="selectedCategory === null ? 'background-color: #EBF2FA; color: #2D62A3; font-weight: bold;' : ''"
                                @click="filterByCategory(null)"
                            >
                                <i class="pi pi-th-large mr-2"></i> Todas
                            </li>

                            <li
                                v-for="cat in categories"
                                :key="cat.id"
                                class="py-2 px-3 border-round cursor-pointer hover:surface-hover mb-1 flex align-items-center"
                                :style="selectedCategory === cat.id ? 'background-color: #EBF2FA; color: #2D62A3; font-weight: bold;' : ''"
                                @click="filterByCategory(cat.id)"
                            >
                                <i class="pi pi-tag mr-2"></i> {{ cat.name }}
                            </li>
                        </ul>
                    </div>

                    <!-- Sidebar Marcas -->
                    <div class="surface-card p-3 border-round shadow-1">
                        <h5 class="mb-3 font-bold text-900">Marcas</h5>
                        <ul class="list-none p-0 m-0">
                            <li
                                class="py-2 px-3 border-round cursor-pointer hover:surface-hover mb-1 flex align-items-center"
                                :style="selectedBrand === null ? 'background-color: #EBF2FA; color: #2D62A3; font-weight: bold;' : ''"
                                @click="filterByBrand(null)"
                            >
                                <i class="pi pi-bookmark mr-2"></i> Todas las Marcas
                            </li>

                            <li
                                v-for="brand in brands"
                                :key="brand.id"
                                class="py-2 px-3 border-round cursor-pointer hover:surface-hover mb-1 flex align-items-center"
                                :style="selectedBrand === brand.id ? 'background-color: #EBF2FA; color: #2D62A3; font-weight: bold;' : ''"
                                @click="filterByBrand(brand.id)"
                            >
                                <i class="pi pi-briefcase mr-2"></i> {{ brand.name }}
                            </li>
                        </ul>
                    </div>
                </div>

                <!-- Lista de Productos -->
                <div class="col-12 md:col-9">
                    <!-- Barra de Filtros y Conteo -->
                    <div class="surface-card p-3 border-round shadow-1 mb-4 flex justify-content-between align-items-center">
                        <div>
                            <span class="text-600 font-medium">{{ filteredProducts.length }} Productos encontrados</span>
                            <span v-if="route.query.search" class="text-sm text-500 block">
                                Filtrando por: <strong>"{{ route.query.search }}"</strong>
                            </span>
                        </div>
                        <div class="flex align-items-center gap-2">
                            <label class="text-sm font-bold text-600">Ordenar por:</label>
                            <Select v-model="sortOrder" :options="sortOptions" optionLabel="label" optionValue="value" class="p-inputtext-sm w-12rem" />
                        </div>
                    </div>

                    <!-- Cards en Grilla -->
                    <div class="grid">
                        <div v-for="prod in filteredProducts" :key="prod.id" class="col-12 sm:col-6 lg:col-4">
                            <div class="surface-card p-3 border-round shadow-1 h-full flex flex-column justify-content-between hover:shadow-3 transition-duration-200">
                                <div>
                                    <div class="w-full border-round surface-100 flex align-items-center justify-content-center overflow-hidden mb-3" style="height: 180px;">
                                        <img :src="prod.image_path || '/demo/images/product/placeholder.png'" :alt="prod.name" class="max-h-full max-w-full object-contain" />
                                    </div>
                                    <div class="flex justify-content-between align-items-center mb-1">
                                        <small class="text-400 font-bold uppercase">{{ prod.category?.name || 'GENERAL' }}</small>
                                        <small v-if="prod.brand?.name" class="text-500 font-semibold px-2 py-1 surface-200 border-round">{{ prod.brand.name }}</small>
                                    </div>
                                    <div class="text-900 font-bold text-lg mb-1">{{ prod.name }}</div>
                                    <p class="text-500 text-sm mb-2 line-clamp-2">{{ prod.description || 'Sin descripción disponible.' }}</p>
                                    <div class="text-xs text-600 mb-2"><i class="pi pi-box mr-1"></i>Stock: {{ prod.stock }}</div>
                                </div>
                                <div>
                                    <div class="text-2xl font-bold mb-3" style="color: #2D62A3;">S/ {{ Number(prod.sale_price || prod.price).toFixed(2) }}</div>
                                    <Button
                                        :label="isAtMaxStock(prod) ? 'Stock máximo en carrito' : 'Añadir al carrito'"
                                        icon="pi pi-shopping-cart"
                                        :disabled="isAtMaxStock(prod)"
                                        class="w-full border-round-3xl"
                                        style="background-color: #2D62A3; border-color: #2D62A3;"
                                        @click="addToCart(prod)"
                                    />
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>