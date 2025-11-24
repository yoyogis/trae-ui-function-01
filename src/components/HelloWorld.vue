<script setup lang="ts">
import { ref } from 'vue'
import PerformanceRating from './PerformanceRating.vue'
import type { RatingResult } from './PerformanceRating.vue'

// 测试数据
const employees = [
  { id: 'emp1', name: '张三', avatar: 'https://via.placeholder.com/150/2196F3/FFFFFF?text=张' },
  { id: 'emp2', name: '李四', avatar: 'https://via.placeholder.com/150/4CAF50/FFFFFF?text=李' },
  { id: 'emp3', name: '王五', avatar: 'https://via.placeholder.com/150/FF9800/FFFFFF?text=王' },
  { id: 'emp4', name: '赵六', avatar: 'https://via.placeholder.com/150/E91E63/FFFFFF?text=赵' },
  { id: 'emp5', name: '孙七', avatar: 'https://via.placeholder.com/150/9C27B0/FFFFFF?text=孙' }
]

const indicators = [
  { 
    id: 'quality', 
    name: '工作质量', 
    description: '完成工作的准确性、完整性和专业程度', 
    weight: 0.3 
  },
  { 
    id: 'teamwork', 
    name: '团队合作', 
    description: '与团队成员协作的能力和贡献', 
    weight: 0.2 
  },
  { 
    id: 'innovation', 
    name: '创新能力', 
    description: '提出新想法和改进工作流程的能力', 
    weight: 0.2 
  },
  { 
    id: 'productivity', 
    name: '工作效率', 
    description: '完成工作的速度和效率', 
    weight: 0.2 
  },
  { 
    id: 'communication', 
    name: '沟通能力', 
    description: '与他人交流和表达的能力', 
    weight: 0.1 
  }
]

const ratingConfig = { min: 1, max: 5, step: 1 }

const ratings = ref<Record<string, RatingResult>>({})

const handleRatingsUpdate = (newRatings: Record<string, RatingResult>) => {
  console.log('评分结果更新:', newRatings)
}
</script>

<template>
  <div class="hello-world">
    <h1>绩效打分系统</h1>
    <PerformanceRating
      :employees="employees"
      :indicators="indicators"
      :config="ratingConfig"
      v-model="ratings"
      @update:modelValue="handleRatingsUpdate"
    />
  </div>
</template>

<style scoped>
.hello-world {
  width: 100%;
  height: 100vh;
  margin: 0;
  padding: 0;
}

.hello-world h1 {
  position: absolute;
  top: 20px;
  left: 50%;
  transform: translateX(-50%);
  margin: 0;
  font-size: 28px;
  font-weight: 600;
  color: #333;
  z-index: 1000;
  background-color: rgba(255, 255, 255, 0.9);
  padding: 8px 16px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}
</style>
