<script setup lang="ts">
import { ref, computed } from 'vue'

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

// 组件属性
const props = defineProps<{
  person: Person
  metrics: Metric[]
  ratingConfig: RatingConfig
  currentRatings: Record<string, RatingItem>
}>()

// 定义事件
const emit = defineEmits<{
  'update-rating': [metricId: string, score: number | null, comment?: string]
}>()

// 内部状态
const commentInputs = ref<Record<string, string>>({})

// 初始化评论输入
for (const metric of props.metrics) {
  const ratingItem = props.currentRatings[metric.id]
  if (ratingItem && ratingItem.comment) {
    commentInputs.value[metric.id] = ratingItem.comment
  } else {
    commentInputs.value[metric.id] = ''
  }
}

// 获取当前评分
const getCurrentScore = (metricId: string): number | null => {
  return props.currentRatings[metricId]?.score || null
}

// 评分变化处理
const handleScoreChange = (metricId: string, score: number | null) => {
  emit('update-rating', metricId, score, commentInputs.value[metricId] || '')
}

// 评论变化处理
const handleCommentChange = (metricId: string, comment: string) => {
  commentInputs.value[metricId] = comment
  emit('update-rating', metricId, getCurrentScore(metricId), comment)
}

// 生成星级评分数组
const getStarArray = (metricId: string): (boolean | null)[] => {
  const currentScore = getCurrentScore(metricId)
  const stars: (boolean | null)[] = []
  
  for (let i = 1; i <= props.ratingConfig.max; i++) {
    if (currentScore !== null && i <= currentScore) {
      stars.push(true)
    } else if (currentScore !== null && i - 0.5 <= currentScore && currentScore < i) {
      stars.push(null) // 半星
    } else {
      stars.push(false)
    }
  }
  
  return stars
}

// 设置星级评分
const setStarRating = (metricId: string, starIndex: number) => {
  const step = props.ratingConfig.step || 1
  
  // 如果step是0.5，支持半星评分
  if (step === 0.5) {
    const currentScore = getCurrentScore(metricId)
    
    // 如果点击的是当前评分的半星位置，保持分数不变
    if (currentScore === starIndex + 0.5) {
      return
    }
    
    // 如果点击的是当前评分的整星位置，切换到半星
    if (currentScore === starIndex + 1) {
      handleScoreChange(metricId, starIndex + 0.5)
      return
    }
    
    // 否则设置为整星
    handleScoreChange(metricId, starIndex + 1)
  } else {
    // 如果step是1，只支持整星评分
    handleScoreChange(metricId, starIndex + 1)
  }
}

// 判断表单是否完成
const isFormComplete = computed(() => {
  for (const metric of props.metrics) {
    const score = getCurrentScore(metric.id)
    if (score === null) {
      return false
    }
  }
  return true
})
</script>

<template>
  <div class="rating-form">
    <!-- 人员信息头部 -->
    <div class="person-header">
      <div class="person-avatar">
        <img v-if="person.avatar" :src="person.avatar" :alt="person.name" />
        <span v-else class="avatar-placeholder">
          {{ person.name.substring(0, 1) }}
        </span>
      </div>
      <div class="person-info">
        <h3>{{ person.name }}</h3>
        <p class="rating-info">
          评分范围: {{ ratingConfig.min }} - {{ ratingConfig.max }}分
          <span v-if="ratingConfig.step === 0.5"> (支持半星)</span>
        </p>
      </div>
    </div>
    
    <!-- 评分指标列表 -->
    <div class="rating-metrics">
      <div 
        v-for="metric in metrics" 
        :key="metric.id"
        class="metric-item"
      >
        <div class="metric-header">
          <h4 class="metric-name">{{ metric.name }}</h4>
          <p v-if="metric.description" class="metric-description">
            {{ metric.description }}
          </p>
        </div>
        
        <div class="rating-controls">
          <!-- 星级评分 -->
          <div class="star-rating">
            <span 
              v-for="(filled, index) in getStarArray(metric.id)" 
              :key="index"
              :class="[
                'star', 
                { 
                  'filled': filled === true,
                  'half-filled': filled === null,
                  'empty': filled === false
                }
              ]"
              @click="setStarRating(metric.id, index)"
              title="点击评分"
            >
              {{ filled === true ? '★' : filled === null ? '★' : '☆' }}
            </span>
          </div>
          
          <!-- 数字输入 -->
          <div class="number-input">
            <input
              type="number"
              :min="ratingConfig.min"
              :max="ratingConfig.max"
              :step="ratingConfig.step || 1"
              :value="getCurrentScore(metric.id) || ''"
              @input="handleScoreChange(metric.id, ($event.target as HTMLInputElement)?.valueAsNumber || null)"
              placeholder="请输入评分"
            />
            <span class="unit">分</span>
          </div>
        </div>
        
        <!-- 评论输入 -->
        <div class="comment-input">
          <textarea
            :value="commentInputs[metric.id] || ''"
            @input="handleCommentChange(metric.id, ($event.target as HTMLTextAreaElement).value)"
            placeholder="添加评论..."
            rows="2"
          ></textarea>
        </div>
      </div>
    </div>
    
    <!-- 提交按钮 -->
    <div class="form-actions">
      <button 
        class="submit-button"
        :disabled="!isFormComplete"
      >
        提交评分
      </button>
    </div>
  </div>
</template>

<style scoped>
.rating-form {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.person-header {
  display: flex;
  align-items: center;
  padding: 20px;
  background-color: #f5f5f5;
  border-radius: 8px;
}

.person-avatar {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  overflow: hidden;
  margin-right: 16px;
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
  font-size: 24px;
}

.person-info h3 {
  margin: 0 0 8px 0;
  font-size: 20px;
  color: #333;
}

.rating-info {
  margin: 0;
  font-size: 14px;
  color: #666;
}

.rating-metrics {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.metric-item {
  padding: 20px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.metric-item:hover {
  border-color: #bbdefb;
  background-color: #fafafa;
}

.metric-header {
  margin-bottom: 16px;
}

.metric-name {
  margin: 0 0 8px 0;
  font-size: 16px;
  color: #333;
  font-weight: 500;
}

.metric-description {
  margin: 0;
  font-size: 14px;
  color: #666;
  line-height: 1.4;
}

.rating-controls {
  display: flex;
  align-items: center;
  gap: 24px;
  margin-bottom: 12px;
}

.star-rating {
  display: flex;
  gap: 4px;
}

.star {
  font-size: 28px;
  color: #ddd;
  cursor: pointer;
  transition: all 0.3s ease;
  user-select: none;
}

.star.filled {
  color: #ffeb3b;
  text-shadow: 0 0 8px rgba(255, 235, 59, 0.5);
}

.star.half-filled {
  color: #ffeb3b;
  text-shadow: 0 0 8px rgba(255, 235, 59, 0.5);
}

.star:hover {
  transform: scale(1.1);
}

.number-input {
  display: flex;
  align-items: center;
  gap: 8px;
}

.number-input input {
  width: 80px;
  padding: 8px 12px;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  font-size: 16px;
  transition: border-color 0.3s ease;
}

.number-input input:focus {
  outline: none;
  border-color: #90caf9;
}

.number-input .unit {
  font-size: 16px;
  color: #666;
}

.comment-input textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  font-size: 14px;
  resize: vertical;
  transition: border-color 0.3s ease;
  min-height: 60px;
}

.comment-input textarea:focus {
  outline: none;
  border-color: #90caf9;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
}

.submit-button {
  padding: 12px 24px;
  background-color: #2196f3;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  transition: background-color 0.3s ease;
  font-weight: 500;
}

.submit-button:hover:not(:disabled) {
  background-color: #1976d2;
}

.submit-button:disabled {
  background-color: #90caf9;
  cursor: not-allowed;
  opacity: 0.6;
}

@media (max-width: 768px) {
  .rating-controls {
    flex-direction: column;
    align-items: flex-start;
    gap: 12px;
  }
  
  .form-actions {
    justify-content: center;
  }
}
</style>