<script setup lang="ts">
import StarRating from './StarRating.vue'
import type { Employee, RatingIndicator, RatingConfig } from './PerformanceRating.vue'

// Props
defineProps<{
  employee: Employee
  indicators: RatingIndicator[]
  config: RatingConfig
  currentScores: Record<string, number>
}>()

// Emits
const emit = defineEmits<{
  'score-update': [indicatorId: string, score: number]
}>()

// Methods
const handleScoreChange = (indicatorId: string, score: number) => {
  emit('score-update', indicatorId, score)
}
</script>

<template>
  <div class="rating-form">
    <div class="rating-form__header">
      <div class="employee-info">
        <div class="employee-avatar">
          <img
            v-if="employee.avatar"
            :src="employee.avatar"
            :alt="employee.name"
          />
          <div v-else class="employee-avatar__placeholder">
            {{ employee.name.charAt(0) }}
          </div>
        </div>
        <div class="employee-details">
          <h2>{{ employee.name }}</h2>
          <p class="form-description">请为该员工的各项绩效指标进行评分</p>
        </div>
      </div>
    </div>

    <div class="rating-form__content">
      <div class="rating-section">
        <h3>绩效指标评分</h3>
        <div class="rating-items">
          <div
            v-for="indicator in indicators"
            :key="indicator.id"
            class="rating-item"
          >
            <div class="rating-item__header">
              <div class="indicator-info">
                <div class="indicator-name">
                  {{ indicator.name }}
                  <span v-if="indicator.weight" class="indicator-weight">
                    (权重: {{ indicator.weight }})</span
                  >
                </div>
                <div v-if="indicator.description" class="indicator-description">
                  {{ indicator.description }}
                </div>
              </div>
              <div class="current-score">
                当前评分: {{ currentScores[indicator.id] || 0 }}
              </div>
            </div>
            <div class="rating-item__content">
              <StarRating
                :min="config.min"
                :max="config.max"
                :step="config.step"
                :value="currentScores[indicator.id] || 0"
                @update:value="handleScoreChange(indicator.id, $event)"
              />
            </div>
          </div>
        </div>
      </div>

      <div class="rating-summary">
        <h3>评分汇总</h3>
        <div class="summary-content">
          <div class="summary-item">
            <span class="summary-label">已完成评分:</span>
            <span class="summary-value">
              {{ Object.keys(currentScores).length }} / {{ indicators.length }}
            </span>
          </div>
          <div class="summary-item">
            <span class="summary-label">当前总分:</span>
            <span class="summary-value">
              {{ Object.values(currentScores).reduce((sum, s) => sum + s, 0) }}
            </span>
          </div>
          <div class="summary-item">
            <span class="summary-label">平均得分:</span>
            <span class="summary-value">
              {{ Object.keys(currentScores).length > 0
                ? (Object.values(currentScores).reduce((sum, s) => sum + s, 0) / Object.keys(currentScores).length).toFixed(1)
                : 0
              }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.rating-form {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.rating-form__header {
  padding: 0 0 24px;
  margin-bottom: 24px;
  border-bottom: 1px solid #e0e0e0;
}

.employee-info {
  display: flex;
  align-items: center;
}

.employee-avatar {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  overflow: hidden;
  margin-right: 16px;
  flex-shrink: 0;
}

.employee-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.employee-avatar__placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #2196f3;
  color: #ffffff;
  font-size: 24px;
  font-weight: 600;
}

.employee-details h2 {
  margin: 0;
  font-size: 24px;
  font-weight: 600;
  color: #333;
}

.form-description {
  margin: 4px 0 0;
  font-size: 14px;
  color: #999;
}

.rating-form__content {
  flex: 1;
  overflow-y: auto;
}

.rating-section {
  margin-bottom: 32px;
}

.rating-section h3 {
  margin: 0 0 16px;
  font-size: 18px;
  font-weight: 600;
  color: #333;
}

.rating-items {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.rating-item {
  padding: 20px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  background-color: #fafafa;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.rating-item:hover {
  border-color: #2196f3;
  box-shadow: 0 2px 8px rgba(33, 150, 243, 0.1);
}

.rating-item__header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 16px;
}

.indicator-info {
  flex: 1;
  min-width: 0;
}

.indicator-name {
  font-size: 16px;
  font-weight: 500;
  color: #333;
  margin-bottom: 4px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.indicator-weight {
  font-size: 12px;
  color: #666;
  font-weight: normal;
}

.indicator-description {
  font-size: 14px;
  color: #666;
  line-height: 1.4;
}

.current-score {
  font-size: 14px;
  font-weight: 500;
  color: #2196f3;
  min-width: 100px;
  text-align: right;
}

.rating-summary {
  padding: 20px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  background-color: #ffffff;
}

.summary-content {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.summary-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 0;
  border-bottom: 1px solid #f0f0f0;
}

.summary-item:last-child {
  border-bottom: none;
}

.summary-label {
  font-size: 14px;
  color: #666;
}

.summary-value {
  font-size: 16px;
  font-weight: 600;
  color: #333;
}
</style>