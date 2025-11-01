<script setup lang="ts">
import { ref } from 'vue'
import VoteComparison from './VoteComparison.vue'

// 定义参与者类型
interface Participant {
  id: number
  name: string
  department: string
  votes: number
}

// 测试数据
const initialParticipants: Participant[] = [
  { id: 1, name: '张三', department: '技术部', votes: 0 },
  { id: 2, name: '李四', department: '市场部', votes: 0 },
  { id: 3, name: '王五', department: '产品部', votes: 0 },
  { id: 4, name: '赵六', department: '设计部', votes: 0 },
  { id: 5, name: '孙七', department: '技术部', votes: 0 },
  { id: 6, name: '周八', department: '市场部', votes: 0 },
]

// 投票结果数组
const voteResults = ref<Participant[]>(initialParticipants)
</script>

<template>
  <div class="hello-world-container">
    <h1>{{ msg }}</h1>
    <VoteComparison v-model="voteResults" />
  </div>
</template>

<style scoped>
.hello-world-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 2rem;
}
</style>
