<script setup lang="ts">
import { computed } from 'vue'

// 定义参与者类型
interface Participant {
  id: number
  name: string
  department: string
  votes: number
}

// 定义props
const props = defineProps<{
  results: Participant[]
}>()

// 按票数排序
const sortedResults = computed(() => {
  return [...props.results].sort((a, b) => b.votes - a.votes)
})
</script>

<template>
  <div class="vote-results-list">
    <div 
      v-for="participant in sortedResults" 
      :key="participant.id"
      class="result-item"
    >
      <div class="participant-info">
        <div class="participant-name">{{ participant.name }}</div>
        <div class="participant-department">{{ participant.department }}</div>
      </div>
      <div class="participant-votes">
        <span class="votes-count">{{ participant.votes }}</span>
        <span class="votes-label">票</span>
      </div>
    </div>
    
    <!-- 空状态 -->
    <div v-if="sortedResults.length === 0" class="empty-state">
      暂无投票结果
    </div>
  </div>
</template>

<style scoped>
.vote-results-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.result-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s ease;
}

.result-item:hover {
  transform: translateY(-2px);
}

.participant-info {
  flex: 1;
}

.participant-name {
  font-size: 1.1rem;
  font-weight: 600;
  color: #333;
  margin-bottom: 0.25rem;
}

.participant-department {
  font-size: 0.9rem;
  color: #666;
}

.participant-votes {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background-color: #646cff;
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-weight: 600;
}

.votes-count {
  font-size: 1.2rem;
}

.votes-label {
  font-size: 0.9rem;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #999;
  background-color: white;
  border-radius: 8px;
}
</style>