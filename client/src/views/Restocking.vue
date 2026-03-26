<script setup>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

const { t, currentCurrency } = useI18n()

const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')

const inventoryItems = ref([])
const budget = ref(25000)
const loading = ref(true)
const error = ref(null)
const submitting = ref(false)
const successMessage = ref(null)

const itemsBelowReorder = computed(() => {
  return inventoryItems.value
    .filter(item => item.quantity_on_hand < item.reorder_point)
    .map(item => {
      const deficit = item.reorder_point - item.quantity_on_hand
      const urgency = deficit / item.reorder_point
      const lineTotal = deficit * item.unit_cost
      return { ...item, deficit, urgency, lineTotal }
    })
    .sort((a, b) => b.urgency - a.urgency)
})

const recommendedItems = computed(() => {
  let remaining = budget.value
  const result = []
  for (const item of itemsBelowReorder.value) {
    if (item.lineTotal <= remaining) {
      result.push(item)
      remaining -= item.lineTotal
    }
  }
  return result
})

const totalCost = computed(() =>
  recommendedItems.value.reduce((sum, item) => sum + item.lineTotal, 0)
)

const remainingBudget = computed(() => budget.value - totalCost.value)

const placeOrder = async () => {
  submitting.value = true
  successMessage.value = null
  error.value = null
  try {
    await api.createRestockOrder({
      items: recommendedItems.value.map(i => ({
        sku: i.sku,
        name: i.name,
        quantity: i.deficit,
        unit_price: i.unit_cost
      })),
      total_value: totalCost.value
    })
    successMessage.value = t('restocking.orderPlaced')
    setTimeout(() => { successMessage.value = null }, 5000)
  } catch (err) {
    error.value = t('restocking.orderFailed')
  } finally {
    submitting.value = false
  }
}

onMounted(async () => {
  try {
    loading.value = true
    inventoryItems.value = await api.getInventory()
  } catch (err) {
    error.value = 'Failed to load inventory'
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <div class="view-container">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div class="card budget-card">
      <div class="card-header">
        <h3 class="card-title">{{ t('restocking.budget') }}</h3>
      </div>
      <div class="budget-controls">
        <input
          type="range"
          min="1000"
          max="100000"
          step="1000"
          v-model.number="budget"
          class="budget-slider"
        />
        <span class="budget-label">{{ currencySymbol }}{{ budget.toLocaleString() }}</span>
      </div>
      <div class="stats-grid budget-stats">
        <div class="stat-card info">
          <div class="stat-label">{{ t('restocking.totalCost') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ totalCost.toLocaleString(undefined, { maximumFractionDigits: 0 }) }}</div>
        </div>
        <div class="stat-card success">
          <div class="stat-label">{{ t('restocking.remainingBudget') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ remainingBudget.toLocaleString(undefined, { maximumFractionDigits: 0 }) }}</div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-header">
        <h3 class="card-title">{{ t('restocking.recommendedItems') }}</h3>
      </div>

      <div v-if="loading">{{ t('common.loading') }}</div>
      <div v-else-if="error && !submitting" class="error-message">{{ error }}</div>
      <div v-else-if="itemsBelowReorder.length === 0" class="empty-state">
        {{ t('restocking.noItemsBelowReorder') }}
      </div>
      <div v-else-if="recommendedItems.length === 0" class="empty-state">
        {{ t('restocking.noBudgetFit') }}
      </div>
      <div v-else>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.itemName') }}</th>
                <th>{{ t('restocking.table.warehouse') }}</th>
                <th>{{ t('restocking.table.quantityOnHand') }}</th>
                <th>{{ t('restocking.table.reorderPoint') }}</th>
                <th>{{ t('restocking.table.deficit') }}</th>
                <th>{{ t('restocking.table.urgency') }}</th>
                <th>{{ t('restocking.table.orderQty') }}</th>
                <th>{{ t('restocking.table.unitCost') }}</th>
                <th>{{ t('restocking.table.lineTotal') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendedItems" :key="item.sku">
                <td>{{ item.sku }}</td>
                <td>{{ item.name }}</td>
                <td>{{ item.warehouse }}</td>
                <td>{{ item.quantity_on_hand }}</td>
                <td>{{ item.reorder_point }}</td>
                <td>{{ item.deficit }}</td>
                <td>
                  <span
                    class="badge"
                    :class="item.urgency >= 0.20 ? 'danger' : item.urgency >= 0.10 ? 'warning' : 'info'"
                  >
                    {{ (item.urgency * 100).toFixed(0) + '%' }}
                  </span>
                </td>
                <td>{{ item.deficit }}</td>
                <td>{{ currencySymbol }}{{ item.unit_cost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</td>
                <td>{{ currencySymbol }}{{ item.lineTotal.toLocaleString(undefined, { maximumFractionDigits: 0 }) }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="order-footer">
          <div v-if="successMessage" class="success-message">{{ successMessage }}</div>
          <div v-if="error && !loading" class="error-message">{{ error }}</div>
          <button
            class="btn-primary"
            @click="placeOrder"
            :disabled="submitting || recommendedItems.length === 0"
          >
            {{ submitting ? t('common.loading') : t('restocking.placeOrder') }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.view-container {
  padding: 0;
}

.budget-card {
  padding: 1.25rem;
}

.budget-controls {
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 1.25rem;
  margin-bottom: 1.25rem;
}

.budget-slider {
  flex: 1;
  height: 6px;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
  accent-color: #3b82f6;
}

.budget-label {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
  min-width: 120px;
  text-align: right;
  letter-spacing: -0.025em;
}

.budget-stats {
  grid-template-columns: repeat(2, 1fr);
  margin-bottom: 0;
}

.order-footer {
  display: flex;
  flex-direction: row;
  justify-content: flex-end;
  align-items: center;
  gap: 1rem;
  padding-top: 1.25rem;
  border-top: 1px solid #e2e8f0;
  margin-top: 1rem;
}

.btn-primary {
  background: #3b82f6;
  color: white;
  border: none;
  padding: 0.625rem 1.5rem;
  border-radius: 6px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.btn-primary:hover:not(:disabled) {
  background: #2563eb;
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.success-message {
  color: #059669;
  font-size: 0.875rem;
  font-weight: 500;
}

.error-message {
  color: #dc2626;
  font-size: 0.875rem;
  font-weight: 500;
}

.empty-state {
  padding: 2rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}
</style>
