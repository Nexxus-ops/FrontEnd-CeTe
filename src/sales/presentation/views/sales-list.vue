<script setup>
import { useI18n } from "vue-i18n";
import { useRouter } from "vue-router";
import { useConfirm } from "primevue/useconfirm";
import { onMounted, ref } from "vue";
import { errorMessage } from "../../../shared/infrastructure/base-api.js";
import useSalesStore from "../../application/sales.store.js";
import "../sales-workspace.css";

const { t, locale } = useI18n();
const router = useRouter();
const confirm = useConfirm();
const { querySales, cancelSale } = useSalesStore();
const sales = ref([]);
const from = ref("");
const to = ref("");
const firstRow = ref(0);
const loading = ref(false);
const historyError = ref("");
const actionError = ref("");
let appliedFilters = {};

async function loadHistory(filters = appliedFilters) {
  if (loading.value) return;
  loading.value = true;
  historyError.value = "";
  try {
    sales.value = await querySales(filters);
    appliedFilters = filters;
    firstRow.value = 0;
  } catch (error) {
    historyError.value = errorMessage(error);
  } finally {
    loading.value = false;
  }
}

function applyFilters() {
  if (from.value && to.value && from.value > to.value) {
    historyError.value = t("sales.invalid_date_range");
    return;
  }
  return loadHistory({ from: from.value || undefined, to: to.value || undefined });
}

function clearFilters() {
  from.value = "";
  to.value = "";
  return loadHistory({});
}

onMounted(() => loadHistory());

const navigateToPOS = () => {
  router.push({ name: "sales-pos" });
};

const confirmCancel = (sale) => {
  actionError.value = "";
  confirm.require({
    message: `${t("sales.cancel_sale")}: S/ ${sale.totalAmount}?`,
    header: t("common.warning"),
    icon: "pi pi-exclamation-triangle",
    acceptClass: "p-button-danger",
    acceptLabel: t("sales.cancel_sale"),
    rejectLabel: t("common.cancel"),
    accept: async () => {
      try {
        await cancelSale(sale.id);
      } catch (error) {
        actionError.value = errorMessage(error);
      }
      await loadHistory();
    },
  });
};

const formatDate = (isoString) => {
  const date = new Date(isoString);
  return date.toLocaleString(locale.value.replace("_", "-"), { timeZone: "America/Lima" });
};
</script>

<template>
  <section class="sales-page">
    <header class="sales-page-heading">
      <h1 class="text-3xl font-bold text-color m-0">
        {{ t("sales.history") }}
      </h1>
      <pv-button
        :label="t('sales.new_sale')"
        icon="pi pi-shopping-cart"
        class="bg-primary border-round-lg shadow-1"
        @click="navigateToPOS"
      />
    </header>

    <form class="sales-date-filters surface-panel" @submit.prevent="applyFilters">
      <label>
        {{ t('sales.date_from') }}
        <input v-model="from" type="date" :disabled="loading" />
      </label>
      <label>
        {{ t('sales.date_to') }}
        <input v-model="to" type="date" :disabled="loading" />
      </label>
      <div class="sales-filter-actions">
        <pv-button type="submit" :label="t('sales.filter_dates')" :disabled="loading" />
        <pv-button type="button" severity="secondary" outlined :label="t('sales.clear_dates')" :disabled="loading" @click="clearFilters" />
      </div>
      <p>{{ t('sales.lima_date_note') }}</p>
    </form>
    <p v-if="historyError" role="alert" class="error-message">{{ historyError }}</p>
    <p v-else-if="!loading" role="status">{{ t('sales.date_results', { count: sales.length }) }}</p>

    <p v-if="actionError" role="alert" class="error-message">
      {{ actionError }}
    </p>
    <pv-data-table
      :value="sales"
      :loading="loading"
      v-model:first="firstRow"
      striped-rows
      paginator
      :rows="10"
      class="sales-history-table shadow-2 border-round-xl overflow-hidden"
    >
      <pv-column field="id" :header="t('sales.transaction_no')" body-class="sales-row-reference">
        <template #body="slotProps"
          ><span class="sales-reference text-500 text-sm">{{
            slotProps.data.id
          }}</span></template
        >
      </pv-column>
      <pv-column field="createdAt" :header="t('sales.date')">
        <template #body="slotProps">
          <span class="sales-mobile-label" aria-hidden="true">{{ t('sales.date') }}</span>
          {{ formatDate(slotProps.data.createdAt) }}
        </template>
      </pv-column>
      <pv-column field="customerName" :header="t('sales.customer')">
        <template #body="slotProps">
          <span class="sales-mobile-label" aria-hidden="true">{{ t('sales.customer') }}</span>
          {{ slotProps.data.customerName }}
        </template>
      </pv-column>
      <pv-column field="totalAmount" :header="t('sales.total')">
        <template #body="slotProps">
          <span class="sales-mobile-label" aria-hidden="true">{{ t('sales.total') }}</span>
          <span class="font-bold text-lg text-primary"
            >S/ {{ Number(slotProps.data.totalAmount).toFixed(2) }}</span
          >
        </template>
      </pv-column>

      <pv-column field="status" :header="t('common.state')">
        <template #body="slotProps">
          <span class="sales-mobile-label" aria-hidden="true">{{ t('common.state') }}</span>
          <pv-tag
            :severity="
              slotProps.data.status === 'COMPLETED' ? 'success' : 'danger'
            "
            :value="
              slotProps.data.status === 'COMPLETED'
                ? t('sales.completed')
                : t('sales.cancelled')
            "
          />
        </template>
      </pv-column>
      <pv-column :header="t('common.actions')" body-class="sales-row-action-cell">
        <template #body="slotProps">
          <div class="sales-row-actions">
            <pv-button
              :label="t('receipt.view')"
              icon="pi pi-receipt"
              text
              rounded
              :aria-label="t('receipt.view')"
              @click="
                router.push({
                  name: 'sales-receipt',
                  params: { id: slotProps.data.id },
                })
              "
            />
            <pv-button
              v-if="slotProps.data.status === 'COMPLETED'"
              icon="pi pi-times-circle"
              :aria-label="t('sales.cancel_sale')"
              text
              rounded
              severity="danger"
              @click="confirmCancel(slotProps.data)"
              v-tooltip="t('sales.cancel_sale')"
            />
          </div>
        </template>
      </pv-column>
      <template #empty>{{ t("common.empty") }}</template>
    </pv-data-table>
  </section>
</template>
