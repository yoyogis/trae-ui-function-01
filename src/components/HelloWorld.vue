<script setup lang="ts">
import { ref } from 'vue'
import PerformanceRating from './PerformanceRating.vue'

// 测试数据
const persons = [
  { id: 'p1', name: '张三', avatar: 'https://picsum.photos/seed/p1/100' },
  { id: 'p2', name: '李四', avatar: 'https://picsum.photos/seed/p2/100' },
  { id: 'p3', name: '王五', avatar: 'https://picsum.photos/seed/p3/100' },
  { id: 'p4', name: '赵六', avatar: 'https://picsum.photos/seed/p4/100' },
  { id: 'p5', name: '孙七', avatar: 'https://picsum.photos/seed/p5/100' }
]

const metrics = [
  { 
    id: 'm1', 
    name: '工作质量', 
    description: '评估工作成果的准确性、完整性和专业水平' 
  },
  { 
    id: 'm2', 
    name: '工作效率', 
    description: '评估完成工作任务的速度和时间管理能力' 
  },
  { 
    id: 'm3', 
    name: '团队合作', 
    description: '评估与团队成员协作、沟通和支持他人的能力' 
  },
  { 
    id: 'm4', 
    name: '创新能力', 
    description: '评估提出新想法、改进工作流程和解决问题的能力' 
  },
  { 
    id: 'm5', 
    name: '责任心', 
    description: '评估对工作的投入程度、主动性和责任感' 
  }
]

const ratingConfig = { min: 1, max: 5, step: 0.5 }

const ratingResults = ref({})

// 评分结果变化处理
const handleRatingChange = (results: any) => {
  console.log('评分结果变化:', results)
  ratingResults.value = results
}
</script>

<template>
  <div class="hello-world-container">
    <h1>绩效打分组件测试</h1>
    
    <div class="rating-demo">
      <PerformanceRating 
        :persons="persons"
        :metrics="metrics"
        :rating-config="ratingConfig"
        v-model="ratingResults"
        @update:model-value="handleRatingChange"
      />
    </div>
    
    <div class="rating-result-display">
      <h2>当前评分结果</h2>
      <pre>{{ JSON.stringify(ratingResults, null, 2) }}</pre>
    </div>
  </div>
</template>

<style scoped>
.hello-world-container {
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.rating-demo {
  height: 70vh;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
  margin-bottom: 30px;
}

.rating-result-display {
  padding: 20px;
  background-color: #f5f5f5;
  border-radius: 8px;
}

.rating-result-display h2 {
  margin: 0 0 15px 0;
  font-size: 18px;
  color: #333;
}

.rating-result-display pre {
  margin: 0;
  padding: 15px;
  background-color: #fff;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  overflow-x: auto;
  font-family: 'Courier New', Courier, monospace;
  font-size: 14px;
  line-height: 1.5;
}
</style>
