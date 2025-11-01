<script setup lang="ts">
import { ref } from 'vue'

// 定义参与者类型
interface Participant {
  id: number
  name: string
  department: string
  votes: number
}

// 定义props
const props = defineProps<{
  participant1: Participant
  participant2: Participant
}>()

// 定义emit
const emit = defineEmits<{
  vote: [participantId: number]
}>()

// 记录被投票的参与者ID
const votedFor = ref<number | null>(null)

// 投票处理函数
const handleVote = (participantId: number) => {
  votedFor.value = participantId
  emit('vote', participantId)
  
  // 3秒后清除高亮
  setTimeout(() => {
    votedFor.value = null
  }, 3000)
}

// 检查是否被投票
const isVoted = (participantId: number) => {
  return votedFor.value === participantId
}
</script>

<template>
  <div class="comparison-card">
    <div class="card-header">
      <h3>谁更适合？</h3>
    </div>
    
    <div class="participants-container">
      <!-- 参与者1 -->
      <button 
        class="participant-button"
        :class="{ 'voted': isVoted(participant1.id) }"
        @click="handleVote(participant1.id)"
      >
        <div class="participant-name">{{ participant1.name }}</div>
        <div class="participant-department">{{ participant1.department }}</div>
        <div class="participant-votes">
          <span class="votes-count">{{ participant1.votes }}</span>
          <span class="votes-label">票</span>
        </div>
      </button>
      
      <div class="vs-divider">VS</div>
      
      <!-- 参与者2 -->
      <button 
        class="participant-button"
        :class="{ 'voted': isVoted(participant2.id) }"
        @click="handleVote(participant2.id)"
      >
        <div class="participant-name">{{ participant2.name }}</div>
        <div class="participant-department">{{ participant2.department }}</div>
        <div class="participant-votes">
          <span class="votes-count">{{ participant2.votes }}</span>
          <span class="votes-label">票</span>
        </div>
      </button>
    </div>
  </div>
</template>

<style scoped>
.comparison-card {
  background-color: white;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.comparison-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
}

.card-header {
  text-align: center;
  margin-bottom: 1.5rem;
}

.card-header h3 {
  font-size: 1.2rem;
  color: #333;
  margin: 0;
}

.participants-container {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.participant-button {
  flex: 1;
  background: none;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  padding: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}

.participant-button:hover {
  border-color: #646cff;
  background-color: #f5f5ff;
  transform: scale(1.05);
}

.participant-button.voted {
  border-color: #646cff;
  background-color: #646cff;
  color: white;
  animation: voteHighlight 0.6s ease;
}

@keyframes voteHighlight {
  0% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.1);
  }
  100% {
    transform: scale(1);
  }
}

.participant-name {
  font-size: 1.1rem;
  font-weight: 600;
  color: #333;
}

.participant-button.voted .participant-name {
  color: white;
}

.participant-department {
  font-size: 0.9rem;
  color: #666;
}

.participant-button.voted .participant-department {
  color: rgba(255, 255, 255, 0.8);
}

.participant-votes {
  display: flex;
  align-items: center;
  gap: 0.3rem;
  background-color: #f5f5f5;
  color: #333;
  padding: 0.3rem 0.8rem;
  border-radius: 12px;
  font-size: 0.9rem;
  font-weight: 600;
}

.participant-button.voted .participant-votes {
  background-color: rgba(255, 255, 255, 0.2);
  color: white;
}

.vs-divider {
  font-size: 1.5rem;
  font-weight: 700;
  color: #999;
  padding: 0 0.5rem;
}
</style>