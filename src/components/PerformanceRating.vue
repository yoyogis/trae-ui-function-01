<script setup lang="ts">
import { ref, computed, watch } from 'vue'
import EmployeeList from './EmployeeList.vue'
import RatingForm from './RatingForm.vue'

// 类型定义
export interface Employee {
  id: string
  name: string
  avatar?: string
}

export interface RatingIndicator {
  id: string
  name: string
  description?: string
  weight?: number
}

export interface RatingConfig {
  min: number
  max: number
  step?: number
}

export interface RatingResult {
  employeeId: string
  scores: Record<string, number>
  totalScore: number
}

// Props
const props = defineProps<{
  employees: Employee[]
  indicators: RatingIndicator[]
  config?: RatingConfig
  modelValue?: Record<string, RatingResult>
}>()

// Emits
const emit = defineEmits<{
  'update:modelValue': [value: Record<string, RatingResult>]
}>()

// Default config
const defaultConfig: RatingConfig = {
  min: 1,
  max: 5,
  step: 1
}

const config = computed(() => props.config || defaultConfig)

// State
const selectedEmployeeId = ref<string | null>(props.employees[0]?.id || null)
const ratings = ref<Record<string, RatingResult>>({ ...props.modelValue })

// Computed
const selectedEmployee = computed(() => 
  props.employees.find(emp => emp.id === selectedEmployeeId.value)
)

const selectedRating = computed(() => 
  selectedEmployeeId.value ? ratings.value[selectedEmployeeId.value] : null
)

// Methods
const handleEmployeeSelect = (employeeId: string) => {
  selectedEmployeeId.value = employeeId
}

const handleScoreUpdate = (indicatorId: string, score: number) => {
  if (!selectedEmployeeId.value) return

  // Initialize rating if not exists
  if (!ratings.value[selectedEmployeeId.value]) {
    ratings.value[selectedEmployeeId.value] = {
      employeeId: selectedEmployeeId.value,
      scores: {},
      totalScore: 0
    }
  }

  const employeeRating = ratings.value[selectedEmployeeId.value]
  if (employeeRating) {
    // Update score
    employeeRating.scores[indicatorId] = score

    // Calculate total score
    const indicatorScores = Object.values(employeeRating.scores)
    const total = indicatorScores.reduce((sum, s) => sum + s, 0)
    employeeRating.totalScore = total

    // Emit update
    emit('update:modelValue', ratings.value)
  }
}

// Watch for external modelValue changes
watch(() => props.modelValue, (newValue: Record<string, RatingResult> | undefined) => {
  if (newValue) {
    ratings.value = { ...newValue }
  }
}, { deep: true })
</script>

<template>
  <div class="performance-rating">
    <div class="performance-rating__left">
      <EmployeeList
        :employees="employees"
        :ratings="ratings"
        :selected-employee-id="selectedEmployeeId"
        @select="handleEmployeeSelect"
      />
    </div>
    <div class="performance-rating__right">
      <RatingForm
        v-if="selectedEmployee"
        :employee="selectedEmployee"
        :indicators="indicators"
        :config="config"
        :current-scores="selectedRating?.scores || {}"
        @score-update="handleScoreUpdate"
      />
      <div v-else class="no-selection">
        <p>请选择一个员工进行评分</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.performance-rating {
  display: flex;
  height: 100vh;
  font-family: Arial, sans-serif;
}

.performance-rating__left {
  width: 300px;
  border-right: 1px solid #e0e0e0;
  overflow-y: auto;
  background-color: #fafafa;
}

.performance-rating__right {
  flex: 1;
  padding: 24px;
  overflow-y: auto;
  background-color: #ffffff;
}

.no-selection {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  color: #999;
  font-size: 18px;
}

@media (max-width: 768px) {
  .performance-rating {
    flex-direction: column;
  }

  .performance-rating__left {
    width: 100%;
    height: 200px;
  }
}
</style>