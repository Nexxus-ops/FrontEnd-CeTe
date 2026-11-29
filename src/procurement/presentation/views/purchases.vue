<script setup>
import { computed, ref, onMounted } from "vue";
import { useI18n } from "vue-i18n";
import { api, errorMessage } from "../../../shared/infrastructure/base-api.js";
const { t, locale } = useI18n();
const receiveQuantities = ref({});
const pendingOnly = ref(false);
const receipt = ref(null);
const refreshRequired = ref(false);
const confirmedReceiptNeedsRefresh = ref(null);
const products = ref([]),
  orders = ref([]),
  supplierName = ref(""),
  productId = ref(""),
  quantity = ref(1),
  unitCost = ref(0),
  error = ref(""),
  busy = ref(false);
const visibleOrders = computed(() => pendingOnly.value
  ? orders.value.filter((order) => order.status !== "RECEIVED")
  : orders.value);

function pending(line) {
  return Math.max(0, Number((line.quantity - line.receivedQuantity).toFixed(2)));
}

function formatQuantity(value) {
  return new Intl.NumberFormat(locale.value.replace("_", "-"), { maximumFractionDigits: 2 }).format(value);
}

async function load() {
  [products.value, orders.value] = await Promise.all([
    api.get("/inventory").then((r) => r.data),
    api.get("/purchases").then((r) => r.data),
  ]);
}

async function refresh() {
  await load();
  refreshRequired.value = false;
  if (confirmedReceiptNeedsRefresh.value) {
    const { id, quantity } = confirmedReceiptNeedsRefresh.value;
    const order = orders.value.find((item) => item.id === id);
    if (order?.lines[0]) {
      receipt.value = { quantity, pending: pending(order.lines[0]) };
      confirmedReceiptNeedsRefresh.value = null;
    }
  }
}

async function retryRefresh() {
  busy.value = true;
  error.value = "";
  try {
    await refresh();
  } catch {
    error.value = t("purchases.refreshFailed");
  } finally {
    busy.value = false;
  }
}

async function submit() {
  if (busy.value || refreshRequired.value) return;
  busy.value = true;
  error.value = "";
  receipt.value = null;
  try {
    await api.post("/purchases", {
      supplierName: supplierName.value,
      productId: productId.value,
      quantity: quantity.value,
      unitCost: unitCost.value,
    });
    await load();
  } catch (e) {
    error.value = errorMessage(e);
  } finally {
    busy.value = false;
  }
}
async function receive(order) {
  if (busy.value || refreshRequired.value) return;
  const line = order.lines[0];
  const amount = receiveQuantities.value[order.id] ?? pending(line);
  receipt.value = null;
  if (!Number.isFinite(amount) || amount < 0.01 || amount > pending(line)) {
    error.value = t("purchases.invalidReceiptQuantity");
    return;
  }

  busy.value = true;
  error.value = "";
  try {
    await api.post("/purchases/" + order.id + "/receive", { quantity: amount });
    confirmedReceiptNeedsRefresh.value = { id: order.id, quantity: amount };
  } catch (e) {
    error.value = e.response ? errorMessage(e) : t("purchases.receiptUncertain");
  }

  try {
    delete receiveQuantities.value[order.id];
    await refresh();
  } catch {
    refreshRequired.value = true;
    error.value ||= t("purchases.refreshFailed");
  } finally {
    busy.value = false;
  }
}
onMounted(() => load().catch((e) => (error.value = errorMessage(e))));
</script>
<template>
  <section>
    <h1>{{ t("purchases.title") }}</h1>
    <p>{{ t("purchases.description") }}</p>
    <p v-if="error" role="alert" class="error-message">{{ error }}</p>
    <p v-if="receipt" role="status">{{ t("purchases.receiptSummary", { quantity: formatQuantity(receipt.quantity), pending: formatQuantity(receipt.pending) }) }}</p>
    <p v-else-if="confirmedReceiptNeedsRefresh" role="status">{{ t("purchases.receiptSaved") }}</p>
    <pv-button
      v-if="refreshRequired"
      :label="t('purchases.refreshOrders')"
      :loading="busy"
      @click="retryRefresh"
    />
    <form class="surface-panel form-stack" @submit.prevent="submit">
      <label
        >{{ t("purchases.supplier")
        }}<input v-model="supplierName" required maxlength="120" /></label
      ><label for="purchases-select-1">{{ t("inventory.product_name") }}</label
      ><select id="purchases-select-1" v-model="productId" required>
        <option disabled value="">{{ t("common.select") }}</option>
        <option v-for="p in products" :key="p.id" :value="p.id">
          {{ p.sku }} · {{ p.name }}
        </option></select
      ><label
        >{{ t("inventory.quantity")
        }}<input
          v-model.number="quantity"
          type="number"
          min="0.01"
          step="0.01"
          required /></label
      ><label
        >{{ t("purchases.cost")
        }}<input
          v-model.number="unitCost"
          type="number"
          min="0"
          step="0.01"
          required /></label
      ><pv-button
        type="submit"
        :label="t('purchases.create')"
        :loading="busy"
        :disabled="refreshRequired"
      />
    </form>
    <label class="pending-orders-filter">
      <input v-model="pendingOnly" type="checkbox" />
      {{ t("purchases.pendingOnly") }}
    </label>
    <div class="table-scroll surface-panel">
      <table>
        <thead>
          <tr>
            <th>{{ t("purchases.supplier") }}</th>
            <th>{{ t("common.state") }}</th>
            <th>{{ t("inventory.quantity") }}</th>
            <th>{{ t("common.actions") }}</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="o in visibleOrders" :key="o.id">
            <td>{{ o.supplierName }}</td>
            <td>{{ t("purchases." + o.status.toLowerCase()) }}</td>
            <td>
              {{ o.lines[0]?.receivedQuantity }} / {{ o.lines[0]?.quantity }}
            </td>
            <td>
              <input
                v-if="o.status !== 'RECEIVED'"
                type="number"
                min="0.01"
                step="0.01"
                :max="pending(o.lines[0])"
                :value="receiveQuantities[o.id] ?? pending(o.lines[0])"
                :aria-label="t('purchases.receiveQuantity')"
                :disabled="busy || refreshRequired"
                @input="receiveQuantities[o.id] = Number($event.target.value)"
                style="width: 6rem; margin-right: 0.5rem"
              /><pv-button
                v-if="o.status !== 'RECEIVED'"
                :label="t('purchases.receive')"
                :disabled="busy || refreshRequired"
                @click="receive(o)"
              />
            </td>
          </tr>
        </tbody>
      </table>
      <p v-if="!visibleOrders.length">{{ t(pendingOnly ? "purchases.noPending" : "common.empty") }}</p>
    </div>
  </section>
</template>

<style scoped>
.pending-orders-filter {
  display: inline-flex;
  align-items: center;
  gap: .5rem;
  min-height: 44px;
  margin-block: .75rem;
}
</style>
