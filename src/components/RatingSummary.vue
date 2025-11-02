<script setup lang="ts">
// 定义类型
interface Person {
  id: string
  name: string
  avatar?: string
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
  ratingResults: Record<string, RatingResult>
  selectedPersonId: string | null
}>()

// 定义事件
const emit = defineEmits<{
  'select-person': [personId: string]
}>()

// 计算评分状态
const getRatingStatus = (personId: string): 'completed' | 'partial' | 'not_started' => {
  const result = props.ratingResults[personId]
  if (!result) return 'not_started'
  
  const ratings = Object.values(result.ratings)
  const totalMetrics = ratings.length
  const completedMetrics = ratings.filter((item: RatingItem) => item.score !== null).length
  
  if (completedMetrics === 0) return 'not_started'
  if (completedMetrics === totalMetrics) return 'completed'
  return 'partial'
}

// 获取评分状态文本
const getStatusText = (status: 'completed' | 'partial' | 'not_started'): string => {
  switch (status) {
    case 'completed': return '已完成'
    case 'partial': return '部分完成'
    case 'not_started': return '未开始'
  }
}

// 获取状态样式类名
const getStatusClass = (status: 'completed' | 'partial' | 'not_started'): string => {
  switch (status) {
    case 'completed': return 'status-completed'
    case 'partial': return 'status-partial'
    case 'not_started': return 'status-not-started'
  }
}

// 获取进度百分比
const getProgressPercentage = (personId: string): number => {
  const result = props.ratingResults[personId]
  if (!result) return 0
  
  const ratings = Object.values(result.ratings)
  const totalMetrics = ratings.length
  const completedMetrics = ratings.filter((item: RatingItem) => item.score !== null).length
  
  return (completedMetrics / totalMetrics) * 100
}

// 获取进度条颜色
const getProgressColor = (personId: string): string => {
  const status = getRatingStatus(personId)
  switch (status) {
    case 'completed': return '#43a047'
    case 'partial': return '#fb8c00'
    case 'not_started': return '#9e9e9e'
  }
}

// 选择人员
const handleSelectPerson = (personId: string) => {
  emit('select-person', personId)
}
</script>

<template>
  <div class="rating-summary">
    <div 
      v-for="person in persons" 
      :key="person.id"
      :class="[
        'person-item', 
        { 'selected': selectedPersonId === person.id }
      ]"
      @click="handleSelectPerson(person.id)"
    >
      <!-- 头像 -->
      <div class="person-avatar">
        <img v-if="person.avatar" :src="person.avatar" :alt="person.name" />
        <span v-else class="avatar-placeholder">
          {{ person.name.substring(0, 1) }}
        </span>
      </div>
      
      <!-- 人员信息 -->
      <div class="person-info">
        <div class="person-name">{{ person.name }}</div>
        
        <div class="person-rating">
          <!-- 评分状态 -->
          <span 
            :class="['status-indicator', getStatusClass(getRatingStatus(person.id))]"
            :title="getStatusText(getRatingStatus(person.id))"
          >
            {{ getStatusText(getRatingStatus(person.id)) }}
          </span>
          
          <!-- 总分 -->
          <span class="total-score">
            {{ ratingResults[person.id]?.totalScore?.toFixed(1) || '未评分' }}
          </span>
        </div>
      </div>
      
      <!-- 评分进度条 -->
      <div class="rating-progress">
        <div 
          class="progress-bar"
          :style="{
            width: `${getProgressPercentage(person.id)}%`,
            backgroundColor: getProgressColor(person.id)
          }"
        ></div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.rating-summary {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.person-item {
  display: flex;
  align-items: center;
  padding: 12px;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 1px solid transparent;
}

.person-item:hover {
  background-color: #e3f2fd;
  border-color: #bbdefb;
}

.person-item.selected {
  background-color: #bbdefb;
  border-color: #90caf9;
}

.person-avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  overflow: hidden;
  margin-right: 12px;
  flex-shrink: 0;
}

.person-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.avatar-placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  background-color: #90caf9;
  color: white;
  font-weight: bold;
  font-size: 20px;
}

.person-info {
  flex: 1;
  min-width: 0;
}

.person-name {
  font-size: 16px;
  font-weight: 500;
  margin-bottom: 4px;
  color: #333;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.person-rating {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 14px;
}

.status-indicator {
  padding: 2px 8px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: 500;
}

.status-completed {
  background-color: #e8f5e9;
  color: #43a047;
}

.status-partial {
  background-color: #fff3e0;
  color: #fb8c00;
}

.status-not-started {
  background-color: #f5f5f5;
  color: #9e9e9e;
}

.total-score {
  color: #666;
  font-weight: 500;
}

.rating-progress {
  width: 100%;
  height: 4px;
  background-color: #e0e0e0;
  border-radius: 2px;
  margin-top: 8px;
  overflow: hidden;
}

.progress-bar {
  height: 100%;
  transition: width 0.3s ease;
}

.progress-bar.completed {
  background-color: #43a047;
}

.progress-bar.partial {
  background-color: #fb8c00;
}

.progress-bar.not-started {
  background-color: #9e9e9e;
}
</style>