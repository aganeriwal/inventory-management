<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Allocate budget and place restocking orders based on demand forecasts</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error && !successMessage" class="error">{{ error }}</div>
    <div v-else>
      <div v-if="successMessage" class="success-banner">
        {{ successMessage }}
      </div>

      <div v-if="error && successMessage" class="error">{{ error }}</div>

      <!-- Budget Card -->
      <div class="card budget-card">
        <div class="stat-label">Available Budget</div>
        <div class="budget-value">${{ budget.toLocaleString() }}</div>

        <input
          type="range"
          class="budget-slider"
          min="1000"
          max="100000"
          step="1000"
          v-model.number="budget"
        />

        <div class="progress-bar-track">
          <div
            class="progress-bar-fill"
            :style="{
              width: Math.min(100, (allocatedTotal / budget) * 100) + '%',
              background: (allocatedTotal / budget) > 0.8 ? '#ea580c' : '#059669'
            }"
          ></div>
        </div>

        <div class="budget-meta">
          Allocated: ${{ allocatedTotal.toLocaleString() }} of ${{ budget.toLocaleString() }}
          &nbsp;&mdash;&nbsp;
          {{ includedItems.length }} item{{ includedItems.length !== 1 ? 's' : '' }} recommended
        </div>
      </div>

      <!-- Recommendations Table Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items ({{ includedItems.length }})</h3>
        </div>

        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>Item Name</th>
                <th>SKU</th>
                <th>Trend</th>
                <th>Forecast Qty</th>
                <th>Unit Cost</th>
                <th>Total Cost</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in recommendations"
                :key="item.item_sku"
                :class="{ 'included-row': item.included }"
              >
                <td>{{ item.item_name }}</td>
                <td><span class="sku-text">{{ item.item_sku }}</span></td>
                <td><span :class="['badge', item.trend]">{{ item.trend }}</span></td>
                <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                <td>${{ item.unit_cost.toFixed(2) }}</td>
                <td>${{ item.total_cost.toLocaleString() }}</td>
                <td>
                  <span v-if="item.included" class="status-included">&#10003; Included</span>
                  <span v-else class="status-over">Over budget</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="action-row">
          <button
            class="place-order-btn"
            :disabled="includedItems.length === 0 || submitting"
            @click="placeOrder"
          >
            {{ submitting ? 'Placing Order...' : 'Place Order' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(25000)
    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const successMessage = ref(null)
    const allForecasts = ref([])
    const inventoryItems = ref([])

    const skuCostMap = computed(() => {
      const map = {}
      inventoryItems.value.forEach(item => { map[item.sku] = item.unit_cost })
      return map
    })

    const enrichedForecasts = computed(() => {
      const trendOrder = { increasing: 0, stable: 1, decreasing: 2 }
      return [...allForecasts.value]
        .map(f => ({
          ...f,
          unit_cost: skuCostMap.value[f.item_sku] || 0,
          total_cost: f.forecasted_demand * (skuCostMap.value[f.item_sku] || 0)
        }))
        .sort((a, b) => (trendOrder[a.trend] ?? 3) - (trendOrder[b.trend] ?? 3))
    })

    const recommendations = computed(() => {
      let remaining = budget.value
      return enrichedForecasts.value.map(item => {
        const included = item.total_cost > 0 && remaining >= item.total_cost
        if (included) remaining -= item.total_cost
        return { ...item, included }
      })
    })

    const includedItems = computed(() => recommendations.value.filter(i => i.included))
    const allocatedTotal = computed(() => includedItems.value.reduce((sum, i) => sum + i.total_cost, 0))

    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        const [forecastsData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory({})
        ])
        allForecasts.value = forecastsData
        inventoryItems.value = inventoryData
      } catch (err) {
        error.value = 'Failed to load data: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (includedItems.value.length === 0) return
      submitting.value = true
      successMessage.value = null
      error.value = null
      try {
        const order = await api.createRestockingOrder({
          items: includedItems.value.map(i => ({
            sku: i.item_sku,
            name: i.item_name,
            quantity: i.forecasted_demand,
            unit_price: i.unit_cost
          })),
          warehouse: 'all',
          category: 'all',
          total_budget: budget.value
        })
        successMessage.value = `Order ${order.order_number} placed successfully. Expected delivery in 14 days. View it in the Orders tab.`
      } catch (err) {
        error.value = 'Failed to place order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    onMounted(() => loadData())

    return {
      budget,
      loading,
      error,
      submitting,
      successMessage,
      recommendations,
      includedItems,
      allocatedTotal,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-card {
  padding: 1.5rem;
  margin-bottom: 1.25rem;
}

.budget-value {
  font-size: 2.5rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
  margin: 0.5rem 0 1rem;
}

.budget-slider {
  width: 100%;
  margin-bottom: 0.875rem;
  accent-color: #2563eb;
  cursor: pointer;
}

.progress-bar-track {
  width: 100%;
  height: 8px;
  background: #e2e8f0;
  border-radius: 4px;
  overflow: hidden;
  margin-bottom: 0.625rem;
}

.progress-bar-fill {
  height: 100%;
  border-radius: 4px;
  transition: width 0.3s ease, background 0.3s ease;
}

.budget-meta {
  font-size: 0.875rem;
  color: #64748b;
}

.included-row {
  background-color: #f0fdf4;
}

.status-included {
  color: #059669;
  font-weight: 600;
  font-size: 0.875rem;
}

.status-over {
  color: #94a3b8;
  font-size: 0.875rem;
}

.sku-text {
  font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, 'DejaVu Sans Mono', monospace;
  font-size: 0.8rem;
  color: #64748b;
}

.action-row {
  display: flex;
  justify-content: flex-end;
  padding-top: 1.25rem;
  gap: 0.75rem;
}

.place-order-btn {
  background: #2563eb;
  color: white;
  padding: 0.75rem 2rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.938rem;
  border: none;
  cursor: pointer;
  transition: background 0.2s ease, opacity 0.2s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1rem;
  font-size: 0.938rem;
  font-weight: 500;
}
</style>
