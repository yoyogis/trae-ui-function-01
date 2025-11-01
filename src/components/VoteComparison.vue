<script setup lang="ts">
import { ref, computed } from 'vue'
import VoteResults from './VoteResults.vue'
import ComparisonCard from './ComparisonCard.vue'

// 定义参与者类型
interface Participant {
  id: number
  name: string
  department: string
  votes: number
}

// 定义props
const props = defineProps<{
  modelValue: Participant[]
}>()

// 定义emit
const emit = defineEmits<{
  'update:modelValue': [value: Participant[]]
}>()

// 计算属性：生成两两对比的配对
const comparisons = computed(() => {
  const pairs: [Participant, Participant][] = []
  const participants = [...props.modelValue]
  
  // 随机打乱参与者顺序
  for (let i = participants.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[participants[i], participants[j]] = [participants[j], participants[i]]
  }
  
  // 生成配对
  for (let i = 0; i < participants.length; i += 2) {
    if (i + 1 < participants.length) {
      pairs.push([participants[i], participants[i + 1]])
    }
  }
  
  return pairs
})

// 投票函数
const vote = (participantId: number) => {
  // 更新投票结果
  const updatedResults = props.modelValue.map(p => 
    p.id === participantId 
      ? { ...p, votes: p.votes + 1 } 
      : p
  )
  
  // 触发更新事件
  emit('update:modelValue', updatedResults)
}
</script>

<template>
  <div class="vote-comparison-container">
    <!-- 左侧：投票结果列表 -->
    <div class="vote-results-section">
      <h2>投票结果</h2>
      <VoteResults :results="modelValue" />
    </div>
    
    <!-- 右侧：对比投票卡片 -->
    <div class="comparison-cards-section">
      <h2>对比投票</h2>
      <div class="comparison-cards-grid">
        <ComparisonCard 
          v-for="(pair, index) in comparisons" 
          :key="index"
          :participant1="pair[0]"
          :participant2="pair[1]"
          @vote="vote"
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
.vote-comparison-container {
  display: flex;
  gap: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

.vote-results-section {
  flex: 1;
  background-color: #f5f5f5;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.comparison-cards-section {
  flex: 1;
}

.comparison-cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
}

h2 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: #333;
}

@media (max-width: 768px) {
  .vote-comparison-container {
    flex-direction: column;
  }
}
</style>