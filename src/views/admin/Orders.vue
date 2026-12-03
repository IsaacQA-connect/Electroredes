<script setup>
import api from '@/service/api';
import { useToast } from 'primevue/usetoast';
import { computed, onMounted, ref } from 'vue';

import Button from 'primevue/button';
import Column from 'primevue/column';
import DataTable from 'primevue/datatable';
import Dialog from 'primevue/dialog';
import IconField from 'primevue/iconfield';
import InputIcon from 'primevue/inputicon';
import InputText from 'primevue/inputtext';
import Select from 'primevue/select';
import Tag from 'primevue/tag';

const toast = useToast();
const loading = ref(true);
const orders = ref([]);
const searchQuery = ref('');
const statusFilter = ref('ALL');
const channelFilter = ref('ALL');
const logisticsFilter = ref('ALL');

const detailDialog = ref(false);
const statusDialog = ref(false);
const selectedOrder = ref(null);
const newStatus = ref('');
const isUpdating = ref(false);
const isPrinting = ref(false);
const cancellationReason = ref('');
const reasonError = ref('');

const statusOptions = [
    { label: 'Completado', value: 'COMPLETED' },
    { label: 'Cancelado', value: 'CANCELLED' }
];

const filterStatusOptions = [
    { label: 'Todos los estados', value: 'ALL' },
    { label: 'Pendientes (Prospectos)', value: 'PENDING' },
    { label: 'Completados', value: 'COMPLETED' },
    { label: 'Cancelados', value: 'CANCELLED' }
];

const filterChannelOptions = [
    { label: 'Todos los canales', value: 'ALL' },
    { label: 'Tienda Web', value: 'WEB' },
    { label: 'Punto de Venta (POS)', value: 'POS' }
];

const filterLogisticsOptions = [
    { label: 'Todos (Logística)', value: 'ALL' },
    { label: 'Pendiente de pago', value: 'PENDING_PAYMENT' },
    { label: 'En preparación', value: 'PREPARING' },
    { label: 'Listo para despacho', value: 'READY_FOR_DISPATCH' },
    { label: 'En ruta', value: 'SHIPPED' },
    { label: 'Entregado', value: 'DELIVERED' },
    { label: 'Entregado en tienda (POS)', value: 'STORE_DELIVERED' },
    { label: 'No aplica', value: 'NOT_APPLICABLE' }
];

const isPosOrder = (order) => String(order?.channel || '').toUpperCase() === 'POS';

const isPendingOrder = (order) => {
    const st = String(order?.status || '').toUpperCase();
    return st === 'PENDING' || st === 'PENDIENTE';
};

const isCancelledOrder = (order) => {
    const st = String(order?.status || '').toUpperCase();
    return st === 'CANCELLED' || st === 'CANCELADO' || st === 'REJECTED';
};

const isPickupOrder = (order) => {
    if (isPosOrder(order)) return true;
    const dt = String(order?.delivery_type || '').toUpperCase();
    return dt === 'PICKUP' || dt === 'STORE_PICKUP' || dt === 'TIENDA';
};

const getLogisticsKey = (order) => {
    if (!order) return 'NOT_APPLICABLE';
    if (isCancelledOrder(order)) return 'NOT_APPLICABLE';
    if (isPosOrder(order)) return 'STORE_DELIVERED';
    if (isPendingOrder(order)) return 'PENDING_PAYMENT';
    return String(order.logistics_status || 'PREPARING').toUpperCase();
};

const normalizeOrder = (raw) => {
    const channel = String(raw?.channel || 'WEB').toUpperCase();
    const status = String(raw?.status || 'PENDING').toUpperCase();
    const deliveryType = raw?.delivery_type || (channel === 'POS' ? 'PICKUP' : 'DELIVERY');
    const logisticsStatus = channel === 'POS'
        ? 'DELIVERED'
        : (raw?.logistics_status || (status === 'COMPLETED' ? 'PREPARING' : null));

    return {
        ...raw,
        id: raw?.id,
        code: raw?.code || null,
        channel,
        status,
        delivery_type: deliveryType,
        logistics_status: logisticsStatus,
        delivered_at: raw?.delivered_at || null,
        delivery_proof_url: raw?.delivery_proof_url || null,
        subtotal: Number(raw?.subtotal ?? raw?.total ?? 0),
        discount: Number(raw?.discount ?? 0),
        total: Number(raw?.total ?? raw?.total_amount ?? 0),
        details: Array.isArray(raw?.details) ? raw.details : (Array.isArray(raw?.items) ? raw.items : []),
        payments: Array.isArray(raw?.payments) ? raw.payments : []
    };
};

const getCustomerName = (order) => {
    if (!order) return '';
    return (
        order.customer?.name ||
        order.business_name ||
        (order.channel === 'POS' ? 'Cliente POS' : 'Cliente Web')
    );
};

const getCustomerDoc = (order) => {
    if (!order) return '';
    return (
        order.customer?.document_number ||
        order.customer?.document ||
        order.document_number ||
        ''
    );
};

const formatPaymentMethod = (payment) => {
    const method = (payment?.method || '').trim();
    const label = (payment?.method_label || '').trim();

    if (method.toLowerCase() === 'yape/plin' || label.toLowerCase() === 'yape/plin') {
        return 'Yape';
    }

    if (label && label.toLowerCase() !== 'desconocido') {
        return label;
    }

    const fallbacks = {
        CASH: 'Efectivo',
        ONLINE_PAYMENT: 'Pago en Línea',
        BANK_TRANSFER: 'Transferencia Bancaria',
        CARD: 'Tarjeta',
        YAPE: 'Yape'
    };

    return fallbacks[method.toUpperCase()] || method || 'Efectivo';
};

const getPaymentSummary = (order) => {
    const payments = order?.payments || [];
    if (payments.length === 0) {
        const fallback = order?.payment_method || 'Sin pago registrado';
        return fallback.trim().toLowerCase() === 'yape/plin' ? 'Yape' : fallback;
    }
    if (payments.length === 1) {
        return formatPaymentMethod(payments[0]);
    }
    return payments.map(p => formatPaymentMethod(p)).join(' + ');
};

const getInvoiceCorrelative = (order) => {
    return order?.invoice_number || order?.invoice?.number || order?.invoice?.correlative || null;
};

const getLogisticsLabel = (order) => {
    if (!order) return '—';
    if (isPosOrder(order)) return 'Entregado en tienda';
    if (isPendingOrder(order)) return 'Pendiente de pago';
    if (isCancelledOrder(order)) return 'No aplica';

    const st = String(order.logistics_status || 'PREPARING').toUpperCase();
    const map = {
        PREPARING: 'En preparación',
        READY_FOR_DISPATCH: 'Listo para despacho',
        SHIPPED: 'En ruta',
        DELIVERED: 'Entregado'
    };
    return map[st] || st;
};

const getLogisticsSeverity = (order) => {
    if (!order) return 'secondary';
    if (isPosOrder(order)) return 'success';
    if (isPendingOrder(order)) return 'warn';
    if (isCancelledOrder(order)) return 'secondary';

    const st = String(order.logistics_status || 'PREPARING').toUpperCase();
    if (st === 'DELIVERED') return 'success';
    if (st === 'SHIPPED') return 'info';
    if (st === 'READY_FOR_DISPATCH') return 'warn';
    return 'secondary';
};

const getDeliveryTypeLabel = (order) => {
    if (!order) return '—';
    if (isPosOrder(order)) return 'Entrega inmediata (Tienda / POS)';
    return isPickupOrder(order) ? 'Recojo en tienda' : 'Delivery';
};

const getMoqueguaShippingText = (order) => {
    if (!order) return '—';
    if (isPickupOrder(order)) return 'Sin costo de envío (S/ 0.00)';
    const base = Number(order.subtotal ?? order.total ?? 0);
    return base > 100
        ? 'Envío gratis Moquegua (> S/ 100.00)'
        : 'Costo de envío Moquegua: S/ 10.00';
};

const fetchOrders = async () => {
    loading.value = true;
    try {
        const response = await api.get('/orders');
        const rawOrders = Array.isArray(response.data?.data)
            ? response.data.data
            : (Array.isArray(response.data) ? response.data : []);

        orders.value = rawOrders
            .map(normalizeOrder)
            .sort((a, b) => {
                const dateA = new Date(a.order_date || a.created_at?.replace(' ', 'T'));
                const dateB = new Date(b.order_date || b.created_at?.replace(' ', 'T'));
                return dateB - dateA || b.id - a.id;
            });
    } catch (error) {
        console.error('Error al cargar pedidos:', error);
        toast.add({ severity: 'error', summary: 'Error', detail: 'No se pudieron obtener los pedidos.', life: 4000 });
    } finally {
        loading.value = false;
    }
};

const pendingCount = computed(() =>
    orders.value.filter(o => isPendingOrder(o)).length
);
const completedCount = computed(() =>
    orders.value.filter(o => ['COMPLETED', 'COMPLETADO'].includes(o.status?.toUpperCase())).length
);
const totalSalesAmount = computed(() =>
    orders.value
        .filter(o => !isCancelledOrder(o))
        .reduce((acc, o) => acc + (Number(o.total) || 0), 0)
);

const filteredOrders = computed(() => {
    return orders.value.filter(o => {
        const matchesStatus = statusFilter.value === 'ALL' || o.status?.toUpperCase() === statusFilter.value;
        const matchesChannel = channelFilter.value === 'ALL' || (o.channel || 'WEB').toUpperCase() === channelFilter.value;
        const matchesLogistics = logisticsFilter.value === 'ALL' || getLogisticsKey(o) === logisticsFilter.value;

        if (!matchesStatus || !matchesChannel || !matchesLogistics) return false;
        if (!searchQuery.value.trim()) return true;

        const query = searchQuery.value.toLowerCase().trim();
        const customerName = getCustomerName(o).toLowerCase();
        const customerDoc = getCustomerDoc(o).toLowerCase();
        const invoiceNum = (getInvoiceCorrelative(o) || '').toLowerCase();
        const logisticsText = getLogisticsLabel(o).toLowerCase();

        return (
            String(o.id).includes(query) ||
            (o.code && o.code.toLowerCase().includes(query)) ||
            customerName.includes(query) ||
            customerDoc.includes(query) ||
            invoiceNum.includes(query) ||
            logisticsText.includes(query) ||
            getStatusLabel(o.status).toLowerCase().includes(query)
        );
    });
});

const togglePendingProspectsFilter = () => {
    statusFilter.value = statusFilter.value === 'PENDING' ? 'ALL' : 'PENDING';
};

const viewOrderDetails = async (order) => {
    selectedOrder.value = order;
    detailDialog.value = true;
    try {
        const res = await api.get(`/orders/${order.id}`);
        const freshRaw = res.data?.data || res.data;
        if (freshRaw) {
            selectedOrder.value = normalizeOrder(freshRaw);
        }
    } catch {
        // Mantiene la orden ya mapeada
    }
};

const openStatusDialog = (order) => {
    selectedOrder.value = order;
    newStatus.value = ['COMPLETED', 'CANCELLED'].includes(order.status) ? order.status : null;
    cancellationReason.value = order.cancellation_reason || '';
    reasonError.value = '';
    statusDialog.value = true;
};

const updateOrderStatus = async () => {
    reasonError.value = '';

    if (!newStatus.value) {
        toast.add({ severity: 'warn', summary: 'Atención', detail: 'Selecciona un estado válido.', life: 3000 });
        return;
    }

    if (newStatus.value === 'CANCELLED' && !cancellationReason.value.trim()) {
        reasonError.value = 'Ingresa el motivo de la cancelación.';
        return;
    }

    isUpdating.value = true;
    try {
        const payload = {
            status: newStatus.value,
            cancellation_reason: newStatus.value === 'CANCELLED' ? cancellationReason.value.trim() : null
        };

        await api.patch(`/orders/${selectedOrder.value.id}/status`, payload);

        toast.add({
            severity: 'success',
            summary: 'Estado actualizado',
            detail: `La orden pasó a ${newStatus.value === 'COMPLETED' ? 'Completado' : 'Cancelado'}.`,
            life: 3000
        });

        statusDialog.value = false;
        fetchOrders();
    } catch (error) {
        const msg = error.response?.data?.message || 'No se pudo actualizar el estado de la orden.';
        toast.add({ severity: 'error', summary: 'Error', detail: msg, life: 4000 });
    } finally {
        isUpdating.value = false;
    }
};

const getPdfUrl = (order) => order?.pdf_url || order?.invoice?.pdf_url || null;
const getXmlUrl = (order) => order?.xml_url || order?.invoice?.xml_url || null;

const normalizeInvoicePath = (rawUrl) => {
    if (!rawUrl) return null;
    const match = rawUrl.match(/(\/invoices\/.+)$/);
    return match ? match[1] : rawUrl;
};

const printInvoice = async (order) => {
    if (!order) return;

    const rawPdfUrl = getPdfUrl(order);
    const normalizedPdfPath = normalizeInvoicePath(rawPdfUrl);
    const invoiceId = order.invoice?.id || rawPdfUrl?.match(/\/invoices\/(\d+)/)?.[1];

    const endpoints = [
        normalizedPdfPath,
        invoiceId ? `/invoices/${invoiceId}/stream-pdf` : null,
        invoiceId ? `/invoices/${invoiceId}/ticket` : null
    ].filter(Boolean);

    if (endpoints.length === 0) {
        toast.add({
            severity: 'warn',
            summary: 'Sin comprobante',
            detail: 'Esta orden aún no tiene un comprobante electrónico emitido.',
            life: 3500
        });
        return;
    }

    isPrinting.value = true;
    try {
        let blobData = null;

        for (const path of endpoints) {
            try {
                const response = await api.get(path, { responseType: 'blob' });
                blobData = response.data;
                break;
            } catch {
                // Intenta el siguiente endpoint
            }
        }

        if (!blobData) {
            throw new Error('No se pudo obtener el PDF');
        }

        const blob = new Blob([blobData], { type: 'application/pdf' });
        const blobUrl = window.URL.createObjectURL(blob);
        window.open(blobUrl, '_blank');
        setTimeout(() => window.URL.revokeObjectURL(blobUrl), 60000);
    } catch {
        toast.add({
            severity: 'warn',
            summary: 'Comprobante no disponible',
            detail: 'No se pudo cargar el PDF del comprobante.',
            life: 3500
        });
    } finally {
        isPrinting.value = false;
    }
};

const downloadXmlFile = async (order) => {
    const normalizedXmlPath = normalizeInvoicePath(getXmlUrl(order));
    if (!normalizedXmlPath) return;

    try {
        const response = await api.get(normalizedXmlPath, { responseType: 'blob' });
        const blob = new Blob([response.data], { type: 'application/xml' });
        const blobUrl = window.URL.createObjectURL(blob);
        const link = document.createElement('a');
        link.href = blobUrl;
        link.download = `${getInvoiceCorrelative(order) || 'comprobante-' + order.id}.xml`;
        link.click();
        window.URL.revokeObjectURL(blobUrl);
    } catch {
        toast.add({
            severity: 'warn',
            summary: 'XML no disponible',
            detail: 'No se pudo descargar el archivo XML.',
            life: 3500
        });
    }
};

const formatCurrency = (val) => {
    return new Intl.NumberFormat('es-PE', {
        style: 'currency',
        currency: 'PEN',
        minimumFractionDigits: 2
    }).format(Number(val) || 0);
};

const getStatusSeverity = (status) => {
    switch (status?.toUpperCase()) {
        case 'COMPLETED':
        case 'COMPLETADO':
            return 'success';
        case 'PENDING':
        case 'PENDIENTE':
            return 'warn';
        case 'CANCELLED':
        case 'CANCELADO':
            return 'danger';
        default:
            return 'info';
    }
};

const getStatusLabel = (status) => {
    const labels = {
        PENDING: 'Pendiente',
        PENDIENTE: 'Pendiente',
        COMPLETED: 'Completado',
        COMPLETADO: 'Completado',
        CANCELLED: 'Cancelado',
        CANCELADO: 'Cancelado'
    };
    return labels[status?.toUpperCase()] || status || 'Pendiente';
};

const formatDate = (dateString) => {
    if (!dateString) return 'N/A';
    const normalized = typeof dateString === 'string' ? dateString.replace(' ', 'T') : dateString;
    return new Date(normalized).toLocaleString('es-PE', {
        day: '2-digit',
        month: '2-digit',
        year: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
    });
};

onMounted(() => {
    fetchOrders();
});
</script>

<template>
    <div class="surface-ground p-4 border-round-xl">
        <!-- CABECERA PRINCIPAL -->
        <div class="flex flex-column md:flex-row justify-content-between align-items-start md:align-items-center mb-4 gap-3">
            <div>
                <h2 class="text-3xl font-black text-900 m-0">Gestión de Pedidos</h2>
                <p class="text-500 text-sm m-0">Administra, filtra y gestiona las ventas de Tienda Web y Punto de Venta (POS)</p>
            </div>
            <div class="flex align-items-center gap-2 flex-wrap">
                <Button
                    icon="pi pi-users"
                    :label="statusFilter === 'PENDING' ? 'Ver Todas las Órdenes' : `Pendientes / Prospectos (${pendingCount})`"
                    :severity="statusFilter === 'PENDING' ? 'warning' : 'secondary'"
                    :outlined="statusFilter !== 'PENDING'"
                    @click="togglePendingProspectsFilter"
                />
                <Button
                    icon="pi pi-refresh"
                    label="Actualizar Listado"
                    text
                    severity="secondary"
                    :loading="loading"
                    @click="fetchOrders"
                />
            </div>
        </div>

        <!-- TARJETAS DE RESUMEN DE PEDIDOS -->
        <div class="grid mb-4">
            <div class="col-12 sm:col-6 md:col-3">
                <div class="surface-card p-3 border-round-xl shadow-1 flex justify-content-between align-items-center">
                    <div>
                        <span class="text-xs text-500 font-bold uppercase block mb-1">Total Pedidos</span>
                        <span class="text-2xl font-black text-900">{{ orders.length }}</span>
                    </div>
                    <div class="border-round p-3 bg-blue-100 text-blue-700">
                        <i class="pi pi-shopping-bag text-xl"></i>
                    </div>
                </div>
            </div>

            <div class="col-12 sm:col-6 md:col-3">
                <div class="surface-card p-3 border-round-xl shadow-1 flex justify-content-between align-items-center">
                    <div>
                        <span class="text-xs text-500 font-bold uppercase block mb-1">Pendientes (Prospectos)</span>
                        <span class="text-2xl font-black text-orange-600">{{ pendingCount }}</span>
                    </div>
                    <div class="border-round p-3 bg-orange-100 text-orange-700">
                        <i class="pi pi-clock text-xl"></i>
                    </div>
                </div>
            </div>

            <div class="col-12 sm:col-6 md:col-3">
                <div class="surface-card p-3 border-round-xl shadow-1 flex justify-content-between align-items-center">
                    <div>
                        <span class="text-xs text-500 font-bold uppercase block mb-1">Completados</span>
                        <span class="text-2xl font-black text-emerald-600">{{ completedCount }}</span>
                    </div>
                    <div class="border-round p-3 bg-emerald-100 text-emerald-700">
                        <i class="pi pi-check-circle text-xl"></i>
                    </div>
                </div>
            </div>

            <div class="col-12 sm:col-6 md:col-3">
                <div class="surface-card p-3 border-round-xl shadow-1 flex justify-content-between align-items-center">
                    <div>
                        <span class="text-xs text-500 font-bold uppercase block mb-1">Ventas Válidas</span>
                        <span class="text-2xl font-black text-900">{{ formatCurrency(totalSalesAmount) }}</span>
                    </div>
                    <div class="border-round p-3 bg-green-100 text-green-700">
                        <i class="pi pi-wallet text-xl"></i>
                    </div>
                </div>
            </div>
        </div>

        <!-- TABLA Y FILTROS -->
        <div class="surface-card p-4 border-round-xl shadow-1">
            <div class="flex flex-column lg:flex-row justify-content-between align-items-stretch lg:align-items-center gap-3 mb-4">
                <IconField iconPosition="left" class="w-full lg:w-22rem">
                    <InputIcon class="pi pi-search" />
                    <InputText
                        v-model="searchQuery"
                        placeholder="Buscar N° orden, comprobante, cliente, DNI/RUC o logística..."
                        class="p-inputtext-sm w-full"
                    />
                </IconField>

                <div class="flex flex-wrap align-items-center gap-3">
                    <div class="flex align-items-center gap-2">
                        <span class="text-xs font-bold text-600 uppercase">Canal:</span>
                        <Select
                            v-model="channelFilter"
                            :options="filterChannelOptions"
                            optionLabel="label"
                            optionValue="value"
                            class="p-inputtext-sm w-12rem"
                        />
                    </div>

                    <div class="flex align-items-center gap-2">
                        <span class="text-xs font-bold text-600 uppercase">Estado:</span>
                        <Select
                            v-model="statusFilter"
                            :options="filterStatusOptions"
                            optionLabel="label"
                            optionValue="value"
                            class="p-inputtext-sm w-14rem"
                        />
                    </div>

                    <div class="flex align-items-center gap-2">
                        <span class="text-xs font-bold text-600 uppercase">Logística:</span>
                        <Select
                            v-model="logisticsFilter"
                            :options="filterLogisticsOptions"
                            optionLabel="label"
                            optionValue="value"
                            class="p-inputtext-sm w-14rem"
                        />
                    </div>
                </div>
            </div>

            <DataTable
                :value="filteredOrders"
                :loading="loading"
                paginator
                :rows="10"
                responsiveLayout="scroll"
                class="p-datatable-sm"
            >
                <template #empty>
                    <div class="text-center p-4 text-500">
                        <i class="pi pi-inbox text-3xl mb-2 block"></i>
                        No se encontraron pedidos registrados con los criterios seleccionados.
                    </div>
                </template>

                <Column field="id" header="N° Orden" sortable>
                    <template #body="slotProps">
                        <span class="font-mono text-xs font-bold text-800">
                            {{ slotProps.data.code || `#${String(slotProps.data.id).padStart(5, '0')}` }}
                        </span>
                    </template>
                </Column>

                <Column field="customer.name" header="Cliente / Canal" sortable>
                    <template #body="slotProps">
                        <div class="flex flex-column gap-1">
                            <div class="flex align-items-center gap-2">
                                <span class="font-bold text-900">
                                    {{ getCustomerName(slotProps.data) }}
                                </span>
                                <span
                                    class="text-xs font-semibold px-2 py-0 border-round"
                                    :class="slotProps.data.channel === 'POS' ? 'bg-orange-100 text-orange-800' : 'bg-blue-100 text-blue-800'"
                                >
                                    {{ slotProps.data.channel || 'WEB' }}
                                </span>
                            </div>
                            <span class="text-xs text-500" v-if="getCustomerDoc(slotProps.data)">
                                Doc: {{ getCustomerDoc(slotProps.data) }}
                            </span>
                        </div>
                    </template>
                </Column>

                <Column field="invoice_type" header="Comprobante">
                    <template #body="slotProps">
                        <div class="flex flex-column">
                            <span class="text-xs font-bold text-800">
                                {{ slotProps.data.invoice_type || 'BOLETA' }}
                            </span>
                            <span class="font-mono text-xs text-600" v-if="getInvoiceCorrelative(slotProps.data)">
                                {{ getInvoiceCorrelative(slotProps.data) }}
                            </span>
                            <span class="text-xs text-400" v-else>
                                Sin correlativo
                            </span>
                        </div>
                    </template>
                </Column>

                <Column field="order_date" header="Fecha y Hora" sortable>
                    <template #body="slotProps">
                        <span class="text-xs text-600">
                            {{ formatDate(slotProps.data.order_date || slotProps.data.created_at) }}
                        </span>
                    </template>
                </Column>

                <Column header="Método Pago">
                    <template #body="slotProps">
                        <span class="text-xs font-semibold uppercase px-2 py-1 surface-100 border-round text-700">
                            {{ getPaymentSummary(slotProps.data) }}
                        </span>
                    </template>
                </Column>

                <Column field="total" header="Total" sortable>
                    <template #body="slotProps">
                        <span class="font-bold text-900">{{ formatCurrency(slotProps.data.total) }}</span>
                    </template>
                </Column>

                <Column field="status" header="Estado">
                    <template #body="slotProps">
                        <Tag
                            :value="getStatusLabel(slotProps.data.status)"
                            :severity="getStatusSeverity(slotProps.data.status)"
                        />
                    </template>
                </Column>

                <Column header="Estado Logístico">
                    <template #body="slotProps">
                        <Tag
                            :value="getLogisticsLabel(slotProps.data)"
                            :severity="getLogisticsSeverity(slotProps.data)"
                        />
                    </template>
                </Column>

                <Column header="Acciones" style="width: 130px">
                    <template #body="slotProps">
                        <div class="flex gap-1">
                            <Button
                                icon="pi pi-eye"
                                text
                                rounded
                                severity="secondary"
                                v-tooltip.top="'Ver Detalle'"
                                @click="viewOrderDetails(slotProps.data)"
                            />
                            <Button
                                icon="pi pi-pencil"
                                text
                                rounded
                                severity="primary"
                                v-tooltip.top="'Cambiar Estado'"
                                @click="openStatusDialog(slotProps.data)"
                            />
                            <Button
                                icon="pi pi-print"
                                text
                                rounded
                                severity="help"
                                v-tooltip.top="'Imprimir Comprobante'"
                                @click="printInvoice(slotProps.data)"
                            />
                        </div>
                    </template>
                </Column>
            </DataTable>
        </div>

        <!-- MODAL VER DETALLE DE PEDIDO -->
        <Dialog
            v-model:visible="detailDialog"
            header="Detalle del Pedido"
            modal
            class="p-fluid"
            :style="{ width: '90vw', maxWidth: '640px' }"
        >
            <div v-if="selectedOrder" class="flex flex-column gap-3">
                <div class="surface-100 p-3 border-round-lg flex justify-content-between align-items-center">
                    <div>
                        <span class="text-xs text-500 uppercase font-bold block">Código de Orden</span>
                        <div class="flex align-items-center gap-2">
                            <span class="font-mono font-bold text-xl text-900">
                                {{ selectedOrder.code || `#${String(selectedOrder.id).padStart(5, '0')}` }}
                            </span>
                            <span
                                class="text-xs font-semibold px-2 py-1 border-round"
                                :class="selectedOrder.channel === 'POS' ? 'bg-orange-100 text-orange-800' : 'bg-blue-100 text-blue-800'"
                            >
                                {{ selectedOrder.channel || 'WEB' }}
                            </span>
                        </div>
                    </div>
                    <div class="text-right">
                        <Tag
                            :value="getStatusLabel(selectedOrder.status)"
                            :severity="getStatusSeverity(selectedOrder.status)"
                            class="mb-1"
                        />
                        <span class="text-xs text-500 block">
                            {{ formatDate(selectedOrder.order_date || selectedOrder.created_at) }}
                        </span>
                    </div>
                </div>

                <!-- Seguimiento Logístico -->
                <div class="surface-50 p-3 border-round-lg border-1 surface-border text-sm">
                    <span class="text-xs text-500 uppercase font-bold block mb-2">Seguimiento Logístico</span>
                    <div class="flex flex-wrap align-items-center gap-2 mb-1">
                        <Tag
                            :value="getLogisticsLabel(selectedOrder)"
                            :severity="getLogisticsSeverity(selectedOrder)"
                        />
                        <span class="text-xs font-semibold text-700">{{ getDeliveryTypeLabel(selectedOrder) }}</span>
                    </div>
                    <div class="text-xs text-600 mt-1">
                        <span>{{ getMoqueguaShippingText(selectedOrder) }}</span>
                        <span v-if="selectedOrder.delivered_at"> • Entregado: {{ formatDate(selectedOrder.delivered_at) }}</span>
                    </div>
                    <div v-if="selectedOrder.delivery_proof_url && !isPosOrder(selectedOrder)" class="mt-2">
                        <a
                            :href="selectedOrder.delivery_proof_url"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="text-xs font-bold text-blue-600 no-underline"
                        >
                            <i class="pi pi-image mr-1"></i>Ver evidencia de entrega
                        </a>
                    </div>
                </div>

                <!-- Datos del Cliente y Comprobante -->
                <div class="grid surface-border border-bottom-1 pb-2">
                    <div class="col-12 sm:col-6">
                        <span class="text-xs text-500 uppercase font-bold block mb-1">Cliente</span>
                        <span class="text-sm font-bold text-800 block">
                            {{ getCustomerName(selectedOrder) }}
                        </span>
                        <span class="text-xs text-600 block" v-if="getCustomerDoc(selectedOrder)">
                            Doc: {{ getCustomerDoc(selectedOrder) }}
                        </span>
                    </div>
                    <div class="col-12 sm:col-6">
                        <span class="text-xs text-500 uppercase font-bold block mb-1">Comprobante Electrónico</span>
                        <span class="text-sm font-semibold text-800 block">
                            {{ selectedOrder.invoice_type || 'BOLETA' }}
                            <span v-if="getInvoiceCorrelative(selectedOrder)" class="font-mono text-primary ml-1">
                                ({{ getInvoiceCorrelative(selectedOrder) }})
                            </span>
                        </span>
                        <div class="flex gap-3 mt-1" v-if="getPdfUrl(selectedOrder) || getXmlUrl(selectedOrder)">
                            <a
                                v-if="getPdfUrl(selectedOrder)"
                                href="#"
                                class="text-xs font-semibold text-red-600 no-underline"
                                @click.prevent="printInvoice(selectedOrder)"
                            >
                                <i class="pi pi-file-pdf mr-1"></i>Ver PDF
                            </a>
                            <a
                                v-if="getXmlUrl(selectedOrder)"
                                href="#"
                                class="text-xs font-semibold text-blue-600 no-underline"
                                @click.prevent="downloadXmlFile(selectedOrder)"
                            >
                                <i class="pi pi-code mr-1"></i>Ver XML
                            </a>
                        </div>
                        <span v-else class="text-xs text-400 block mt-1">Sin archivos SUNAT adjuntos</span>
                    </div>
                </div>

                <div v-if="selectedOrder.notes" class="p-3 border-round bg-blue-50 text-blue-900 text-sm">
                    <span class="text-xs font-bold uppercase block mb-1">
                        <i class="pi pi-map-marker mr-1"></i>Datos de Entrega / Notas
                    </span>
                    <span>{{ selectedOrder.notes }}</span>
                </div>

                <div>
                    <span class="text-xs text-500 uppercase font-bold block mb-2">Productos en la Orden</span>
                    <div class="border-1 surface-border border-round p-2 max-h-14rem overflow-y-auto">
                        <ul class="list-none p-0 m-0 flex flex-column gap-2">
                            <li
                                v-for="item in (selectedOrder.details || [])"
                                :key="item.id"
                                class="flex justify-content-between align-items-center text-sm py-2 border-bottom-1 surface-border last:border-none"
                            >
                                <div class="flex flex-column">
                                    <span class="font-bold text-800">
                                        {{ item.product?.name || item.name || 'Producto' }}
                                    </span>
                                    <span class="text-xs text-500">
                                        <span v-if="item.product?.code" class="font-mono mr-2">[{{ item.product.code }}]</span>
                                        Cant: {{ Number(item.quantity) }} x {{ formatCurrency(item.unit_price || item.price) }}
                                    </span>
                                </div>
                                <span class="font-bold text-900">
                                    {{ formatCurrency(item.subtotal || (Number(item.quantity) * Number(item.unit_price || item.price || 0))) }}
                                </span>
                            </li>
                        </ul>
                    </div>
                </div>

                <div v-if="selectedOrder.payments && selectedOrder.payments.length > 0">
                    <span class="text-xs text-500 uppercase font-bold block mb-2">Pagos Registrados</span>
                    <div class="flex flex-column gap-2">
                        <div
                            v-for="pay in selectedOrder.payments"
                            :key="pay.id"
                            class="surface-100 px-3 py-2 border-round flex justify-content-between align-items-center text-sm"
                        >
                            <div>
                                <span class="font-bold text-800">{{ formatPaymentMethod(pay) }}</span>
                                <span v-if="pay.transaction_code" class="text-xs text-600 ml-2 font-mono">
                                    (Op: {{ pay.transaction_code }})
                                </span>
                                <span class="block text-xs text-500">{{ pay.status_label || pay.status }}</span>
                            </div>
                            <span class="font-bold text-900">{{ formatCurrency(pay.amount) }}</span>
                        </div>
                    </div>
                </div>

                <div class="surface-50 p-3 border-round-lg flex flex-column gap-1">
                    <div v-if="Number(selectedOrder.discount) > 0" class="flex justify-content-between text-sm text-orange-600">
                        <span>Descuento aplicado:</span>
                        <span>- {{ formatCurrency(selectedOrder.discount) }}</span>
                    </div>
                    <div class="flex justify-content-between text-sm text-600">
                        <span>Op. Gravada (Subtotal):</span>
                        <span>{{ formatCurrency((Number(selectedOrder.total) || 0) / 1.18) }}</span>
                    </div>
                    <div class="flex justify-content-between text-sm text-600">
                        <span>IGV (18%):</span>
                        <span>{{ formatCurrency((Number(selectedOrder.total) || 0) - ((Number(selectedOrder.total) || 0) / 1.18)) }}</span>
                    </div>
                    <div class="flex justify-content-between align-items-center text-xl font-black pt-2 border-top-1 surface-border text-900">
                        <span>Total General:</span>
                        <span class="text-blue-600">{{ formatCurrency(selectedOrder.total) }}</span>
                    </div>
                </div>
            </div>

            <template #footer>
                <div class="flex justify-content-between w-full">
                    <Button
                        label="Imprimir"
                        icon="pi pi-print"
                        severity="help"
                        outlined
                        :loading="isPrinting"
                        @click="printInvoice(selectedOrder)"
                    />
                    <Button
                        label="Cerrar"
                        text
                        severity="secondary"
                        @click="detailDialog = false"
                    />
                </div>
            </template>
        </Dialog>

        <!-- MODAL ACTUALIZAR ESTADO -->
        <Dialog
            v-model:visible="statusDialog"
            header="Actualizar Estado de Orden"
            modal
            class="p-fluid"
            :style="{ width: '90vw', maxWidth: '400px' }"
        >
            <div class="field my-3">
                <label class="font-bold text-xs text-700 uppercase mb-2 block">Estado de la Orden *</label>
                <Select
                    v-model="newStatus"
                    :options="statusOptions"
                    optionLabel="label"
                    optionValue="value"
                    placeholder="Seleccionar estado"
                    class="w-full"
                    @change="reasonError = ''"
                />
            </div>

            <div class="field mb-3" v-if="newStatus === 'CANCELLED'">
                <label class="font-bold text-xs text-700 uppercase mb-2 block">Motivo de Cancelación *</label>
                <InputText
                    v-model="cancellationReason"
                    placeholder="Ej: Cliente desistió de la compra, error en pedido..."
                    class="w-full"
                    :invalid="!!reasonError"
                    @input="reasonError = ''"
                    @keydown.enter.prevent="updateOrderStatus"
                />
                <small class="text-red-500 text-xs block mt-1" v-if="reasonError">{{ reasonError }}</small>
            </div>

            <template #footer>
                <Button label="Cancelar" text severity="secondary" @click="statusDialog = false" />
                <Button
                    label="Guardar Cambio"
                    icon="pi pi-check"
                    :loading="isUpdating"
                    style="background-color: #2D62A3; border-color: #2D62A3;"
                    @click="updateOrderStatus"
                />
            </template>
        </Dialog>
    </div>
</template>