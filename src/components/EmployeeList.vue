<script setup lang="ts">
import type { Employee, RatingResult } from './PerformanceRating.vue'

// Props
const props = defineProps<{
  employees: Employee[]
  ratings: Record<string, RatingResult>
  selectedEmployeeId: string | null
}>()

// Emits
const emit = defineEmits<{
  select: [employeeId: string]
}>()

// Computed
const getEmployeeRatingStatus = (employeeId: string) => {
  const rating = props.ratings[employeeId]
  if (!rating) return '未评分'
  return '已评分'
}

const getEmployeeTotalScore = (employeeId: string) => {
  const rating = props.ratings[employeeId]
  return rating ? rating.totalScore : 0
}

const getEmployeeScoreCount = (employeeId: string) => {
  const rating = props.ratings[employeeId]
  return rating ? Object.keys(rating.scores).length : 0
}
</script>

<template>
  <div class="employee-list">
    <div class="employee-list__header">
      <h2>员工列表</h2>
      <p class="employee-count">{{ employees.length }} 名员工</p>
    </div>
    <ul class="employee-list__items">
      <li
        v-for="employee in employees"
        :key="employee.id"
        class="employee-list__item"
        :class="{
          'employee-list__item--selected': selectedEmployeeId === employee.id,
          'employee-list__item--rated': getEmployeeRatingStatus(employee.id) === '已评分'
        }"
        @click="emit('select', employee.id)"
      >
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
        <div class="employee-info">
          <div class="employee-name">{{ employee.name }}</div>
          <div class="employee-rating-status">
            <span class="status-badge">
              {{ getEmployeeRatingStatus(employee.id) }}
            </span>
            <span class="score-info">
              {{ getEmployeeScoreCount(employee.id) }} 项评分 · 总分: {{ getEmployeeTotalScore(employee.id) }}
            </span>
          </div>
        </div>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.employee-list {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.employee-list__header {
  padding: 16px 20px;
  border-bottom: 1px solid #e0e0e0;
  background-color: #ffffff;
}

.employee-list__header h2 {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
  color: #333;
}

.employee-count {
  margin: 4px 0 0;
  font-size: 14px;
  color: #999;
}

.employee-list__items {
  flex: 1;
  overflow-y: auto;
  padding: 0;
  margin: 0;
  list-style: none;
}

.employee-list__item {
  display: flex;
  align-items: center;
  padding: 12px 20px;
  border-bottom: 1px solid #f0f0f0;
  cursor: pointer;
  transition: background-color 0.2s;
  background-color: #ffffff;
}

.employee-list__item:hover {
  background-color: #f5f5f5;
}

.employee-list__item--selected {
  background-color: #e3f2fd;
  border-left: 4px solid #2196f3;
}

.employee-list__item--rated {
  background-color: #e8f5e8;
}

.employee-avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  overflow: hidden;
  margin-right: 12px;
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
  font-size: 20px;
  font-weight: 600;
}

.employee-info {
  flex: 1;
  min-width: 0;
}

.employee-name {
  font-size: 16px;
  font-weight: 500;
  color: #333;
  margin-bottom: 4px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.employee-rating-status {
  font-size: 12px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.status-badge {
  padding: 2px 8px;
  border-radius: 12px;
  font-size: 11px;
  font-weight: 500;
}

.status-badge:contains('已评分') {
  background-color: #c8e6c9;
  color: #2e7d32;
}

.status-badge:contains('未评分') {
  background-color: #fff3e0;
  color: #f57c00;
}

.score-info {
  color: #999;
}
</style>