<script setup>
import { computed, ref } from 'vue';
const registers = ref([]);
const loadingRegisters = ref(false);
const selectedRegister = ref(null);
const movementsDialog = ref(false);

const fetchRegistersHistory = async () => {
    loadingRegisters.value = true;
    try {
        const res = await api.get('/cash-registers');
        const list = Array.isArray(res.data?.data)
            ? res.data.data
            : (Array.isArray(res.data) ? res.data : []);
        registers.value = list;
    } catch {
        registers.value = currentRegister.value ? [currentRegister.value] : [];
    } finally {
        loadingRegisters.value = false;
    }
};

const openRegisterMovements = async (reg) => {
    selectedRegister.value = reg;
    movementsDialog.value = true;

    if (reg?.id && (!Array.isArray(reg.movements) || reg.movements.length === 0)) {
        try {
            const res = await api.get(`/cash-registers/${reg.id}`);
            const fullReg = res.data?.data || res.data;
            if (fullReg?.id) {
                selectedRegister.value = fullReg;
            }
        } catch {
            // Conserva el registro ya seleccionado
        }
    }
};

const selectedInflows = computed(() =>
    (selectedRegister.value?.movements || [])
        .filter(m => m.type === 'INFLOW')
        .reduce((sum, m) => sum + Number(m.amount || 0), 0)
);

const selectedOutflows = computed(() =>
    (selectedRegister.value?.movements || [])
        .filter(m => m.type === 'OUTFLOW')
        .reduce((sum, m) => sum + Number(m.amount || 0), 0)
);
</script>