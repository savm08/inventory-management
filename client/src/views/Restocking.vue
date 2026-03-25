<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Generate purchase recommendations based on demand forecasts and available budget</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Budget Section -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Budget</h3>
        </div>
        <div class="budget-section">
          <div class="budget-display">
            <span class="budget-value">{{ formatCurrency(budget) }}</span>
          </div>
          <input
            type="range"
            class="budget-slider"
            v-model.number="budget"
            :min="10000"
            :max="1000000"
            :step="10000"
          />
          <div class="budget-range-labels">
            <span>{{ formatCurrency(10000) }}</span>
            <span>{{ formatCurrency(1000000) }}</span>
          </div>
          <div class="budget-stats">
            <div class="budget-stat">
              <span class="budget-stat-label">Used</span>
              <span class="budget-stat-value used">{{ formatCurrency(totalSelectedCost) }}</span>
            </div>
            <div class="budget-stat">
              <span class="budget-stat-label">Remaining</span>
              <span class="budget-stat-value" :class="budgetRemaining < 0 ? 'over' : 'remaining'">
                {{ formatCurrency(budgetRemaining) }}
              </span>
            </div>
            <div class="budget-stat">
              <span class="budget-stat-label">Items Selected</span>
              <span class="budget-stat-value">{{ selectedItems.length }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Recommendations Section -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items</h3>
          <button
            class="place-order-btn"
            :disabled="selectedItems.length === 0 || submitting"
            @click="placeOrder"
          >
            <span v-if="submitting">Placing Order...</span>
            <span v-else>Place Order</span>
          </button>
        </div>

        <div v-if="successMessage" class="success-message">{{ successMessage }}</div>
        <div v-if="submitError" class="error">{{ submitError }}</div>

        <div v-if="sortedItems.length === 0" class="empty-state">
          No matching demand forecasts found.
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Forecasted Qty</th>
                <th>Unit Cost</th>
                <th>Total Cost</th>
                <th>Trend</th>
              </tr>
            </thead>
            <tbody>
              <!-- Selected items within budget -->
              <tr v-for="item in selectedItems" :key="item.item_sku">
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                <td>{{ formatCurrency(item.unit_cost) }}</td>
                <td><strong>{{ formatCurrency(item.total_cost) }}</strong></td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
              </tr>
              <!-- Summary row for selected items -->
              <tr v-if="selectedItems.length > 0" class="summary-row">
                <td colspan="2"><strong>Total ({{ selectedItems.length }} items)</strong></td>
                <td></td>
                <td></td>
                <td><strong>{{ formatCurrency(totalSelectedCost) }}</strong></td>
                <td></td>
              </tr>
            </tbody>
          </table>

          <!-- Over-budget items -->
          <div v-if="overBudgetItems.length > 0" class="over-budget-section">
            <div class="over-budget-label">Over Budget - not included in order</div>
            <table class="over-budget-table">
              <tbody>
                <tr v-for="item in overBudgetItems" :key="item.item_sku" class="over-budget-row">
                  <td><strong>{{ item.item_sku }}</strong></td>
                  <td>{{ item.item_name }}</td>
                  <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                  <td>{{ formatCurrency(item.unit_cost) }}</td>
                  <td><strong>{{ formatCurrency(item.total_cost) }}</strong></td>
                  <td>
                    <span :class="['badge', item.trend]">{{ item.trend }}</span>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

// Priority order for sorting by trend
const TREND_PRIORITY = { increasing: 0, stable: 1, decreasing: 2 }

export default {
  name: 'Restocking',
  setup() {
    const router = useRouter()
    const { currentCurrency } = useI18n()

    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const submitError = ref(null)
    const successMessage = ref(null)

    const budget = ref(100000)
    const demandForecasts = ref([])
    const inventoryItems = ref([])

    // Join demand forecasts with inventory to get unit_cost, then sort by trend priority
    const sortedItems = computed(() => {
      const inventoryMap = new Map(inventoryItems.value.map(inv => [inv.sku, inv]))

      return demandForecasts.value
        .filter(forecast => inventoryMap.has(forecast.item_sku))
        .map(forecast => {
          const inv = inventoryMap.get(forecast.item_sku)
          const unit_cost = inv.unit_cost
          const total_cost = forecast.forecasted_demand * unit_cost
          return {
            item_sku: forecast.item_sku,
            item_name: forecast.item_name,
            forecasted_demand: forecast.forecasted_demand,
            unit_cost,
            total_cost,
            trend: forecast.trend
          }
        })
        .sort((a, b) => {
          const pa = TREND_PRIORITY[a.trend] ?? 99
          const pb = TREND_PRIORITY[b.trend] ?? 99
          return pa - pb
        })
    })

    // Greedy selection: pick items in priority order until budget is exceeded
    const selectedItems = computed(() => {
      let runningTotal = 0
      const selected = []
      for (const item of sortedItems.value) {
        if (runningTotal + item.total_cost <= budget.value) {
          runningTotal += item.total_cost
          selected.push(item)
        }
      }
      return selected
    })

    // Items that were not selected because they exceeded the remaining budget
    const overBudgetItems = computed(() => {
      const selectedSkus = new Set(selectedItems.value.map(i => i.item_sku))
      return sortedItems.value.filter(item => !selectedSkus.has(item.item_sku))
    })

    const totalSelectedCost = computed(() =>
      selectedItems.value.reduce((sum, item) => sum + item.total_cost, 0)
    )

    const budgetRemaining = computed(() => budget.value - totalSelectedCost.value)

    const formatCurrency = (value) => {
      const currency = currentCurrency.value || 'USD'
      return value.toLocaleString('en-US', { style: 'currency', currency })
    }

    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        const [forecasts, inventory] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory()
        ])
        demandForecasts.value = forecasts
        inventoryItems.value = inventory
      } catch (err) {
        error.value = 'Failed to load restocking data: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (selectedItems.value.length === 0) return

      submitting.value = true
      submitError.value = null
      successMessage.value = null

      const items = selectedItems.value.map(item => ({
        sku: item.item_sku,
        name: item.item_name,
        quantity: item.forecasted_demand,
        unit_price: item.unit_cost
      }))

      try {
        await api.createRestockingOrder(items, totalSelectedCost.value)
        successMessage.value = 'Order placed successfully. Redirecting to Orders...'
        setTimeout(() => {
          router.push('/orders')
        }, 1500)
      } catch (err) {
        submitError.value = 'Failed to place order: ' + err.message
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadData)

    return {
      loading,
      error,
      submitting,
      submitError,
      successMessage,
      budget,
      sortedItems,
      selectedItems,
      overBudgetItems,
      totalSelectedCost,
      budgetRemaining,
      formatCurrency,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding-bottom: 2rem;
}

/* Budget section */
.budget-section {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.budget-display {
  text-align: center;
}

.budget-value {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.budget-slider {
  width: 100%;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
  transition: box-shadow 0.15s ease;
}

.budget-slider::-webkit-slider-thumb:hover {
  box-shadow: 0 2px 8px rgba(37, 99, 235, 0.5);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border: none;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
}

.budget-range-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #94a3b8;
}

.budget-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  padding-top: 0.5rem;
  border-top: 1px solid #f1f5f9;
}

.budget-stat {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.budget-stat-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.budget-stat-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

.budget-stat-value.used {
  color: #2563eb;
}

.budget-stat-value.remaining {
  color: #059669;
}

.budget-stat-value.over {
  color: #dc2626;
}

/* Place order button */
.place-order-btn {
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 0.625rem 1.5rem;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s ease, opacity 0.15s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* Success message */
.success-message {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1rem;
  font-size: 0.938rem;
  font-weight: 500;
}

/* Summary row */
.summary-row td {
  background: #f8fafc;
  border-top: 2px solid #e2e8f0;
  font-size: 0.875rem;
  color: #0f172a;
}

/* Over-budget section */
.over-budget-section {
  margin-top: 1.5rem;
  opacity: 0.4;
}

.over-budget-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  padding: 0.5rem 0.75rem;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 6px 6px 0 0;
  border-bottom: none;
}

.over-budget-table {
  width: 100%;
  border-collapse: collapse;
  border: 1px solid #e2e8f0;
  border-radius: 0 0 6px 6px;
}

.over-budget-row td {
  padding: 0.5rem 0.75rem;
  border-top: 1px solid #f1f5f9;
  color: #334155;
  font-size: 0.875rem;
}

/* Empty state */
.empty-state {
  padding: 3rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}
</style>
