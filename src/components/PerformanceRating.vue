<script setup lang="ts">
import { computed, ref } from 'vue'
import RatingSummary from './RatingSummary.vue'
import RatingForm from './RatingForm.vue'

// 定义类型
interface Person {
  id: string
  name: string
  avatar?: string
}

interface Metric {
  id: string
  name: string
  description?: string
}

interface RatingConfig {
  min: number
  max: number
  step?: number
}

interface RatingItem {
  metricId: string
  score: number | null
  comment?: string
}

interface RatingResult {
  personId: string
  ratings: Record<string, RatingItem>
  totalScore: number
}

// 组件属性
const props = defineProps<{
  persons: Person[]
  metrics: Metric[]
  ratingConfig: RatingConfig
  modelValue?: Record<string, RatingResult>
}>()

// 定义事件
const emit = defineEmits<{
  'update:modelValue': [value: Record<string, RatingResult>]
}>()

// 内部状态
const selectedPersonId = ref<string | null>(null)

// 计算属性
const selectedPerson = computed(() => {
  if (!selectedPersonId.value) return null
  return props.persons.find(p => p.id === selectedPersonId.value) || null
})

const ratingResults = ref<Record<string, RatingResult>>({ ...(props.modelValue || {}) })

// 初始化评分结果
for (const person of props.persons) {
  if (!ratingResults.value[person.id]) {
    const ratings: Record<string, RatingItem> = {}
    for (const metric of props.metrics) {
      ratings[metric.id] = { metricId: metric.id, score: null }
    }
    ratingResults.value[person.id] = { personId: person.id, ratings, totalScore: 0 }
  }
}

// 计算总分
const calculateTotalScore = (ratings: Record<string, RatingItem>): number => {
  const scores = Object.values(ratings).map(item => item.score)
  const validScores = scores.filter((score): score is number => score !== null)
  if (validScores.length === 0) return 0
  return validScores.reduce((sum, score) => sum + score, 0) / validScores.length
}

// 更新评分
const updateRating = (metricId: string, score: number | null, comment?: string) => {
  if (!selectedPersonId.value) return
  
  const result = ratingResults.value[selectedPersonId.value]
  if (result) {
    result.ratings[metricId] = { metricId, score, comment }
    result.totalScore = calculateTotalScore(result.ratings)
    
    // 更新modelValue
    emit('update:modelValue', ratingResults.value)
  }
}

// 选择人员
const selectPerson = (personId: string) => {
  selectedPersonId.value = personId
}

// 暴露给子组件的方法
defineExpose({
  selectPerson
})
</script>

<template>
  <div class="performance-rating-container">
    <!-- 左侧汇总面板 -->
    <div class="rating-summary-panel">
      <h2 class="panel-title">绩效评分</h2>
      <RatingSummary 
        :persons="persons"
        :rating-results="ratingResults"
        :selected-person-id="selectedPersonId"
        @select-person="selectPerson"
      />
    </div>
    
    <!-- 右侧评分面板 -->
    <div class="rating-form-panel">
      <h2 class="panel-title">
        {{ selectedPerson ? `评估: ${selectedPerson.name}` : '请选择评估人员' }}
      </h2>
      
      <div v-if="selectedPerson" class="rating-form-content">
        <RatingForm 
          :person="selectedPerson"
          :metrics="metrics"
          :rating-config="ratingConfig"
          :current-ratings="ratingResults[selectedPerson.id]?.ratings || {}"
          @update-rating="updateRating"
        />
      </div>
      <div v-else class="no-selection-message">
        请从左侧列表中选择一位人员进行评估
      </div>
    </div>
  </div>
</template>

<style scoped>
.performance-rating-container {
  display: flex;
  height: 100%;
  width: 100%;
  box-sizing: border-box;
}

.rating-summary-panel {
  width: 300px;
  border-right: 1px solid #e0e0e0;
  background-color: #f5f5f5;
  padding: 20px;
  overflow-y: auto;
}

.rating-form-panel {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
}

.panel-title {
  margin: 0 0 20px 0;
  font-size: 20px;
  color: #333;
  border-bottom: 1px solid #e0e0e0;
  padding-bottom: 10px;
}

.no-selection-message {
  text-align: center;
  color: #888;
  padding: 100px 20px;
  background-color: #fafafa;
  border-radius: 8px;
  margin: 20px;
}

@media (max-width: 768px) {
  .performance-rating-container {
    flex-direction: column;
  }
  
  .rating-summary-panel {
    width: 100%;
    border-right: none;
    border-bottom: 1px solid #e0e0e0;
    max-height: 300px;
  }
}
</style>