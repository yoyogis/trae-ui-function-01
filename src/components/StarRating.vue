<script setup lang="ts">
import { ref, computed } from 'vue'

// Props
const props = defineProps<{
  min?: number
  max?: number
  step?: number
  value?: number
}>()

// Emits
const emit = defineEmits<{
  'update:value': [value: number]
}>()

// Default values
const min = props.min || 1
const max = props.max || 5
const step = props.step || 1

// State
const hoverValue = ref<number | null>(null)

// Computed
const currentValue = computed(() => props.value || min)

const stars = computed(() => {
  const count = Math.floor((max - min) / step) + 1
  return Array.from({ length: count }, (_, i) => min + i * step)
})

const getStarClass = (starValue: number) => {
  const displayValue = hoverValue.value || currentValue.value
  return {
    'star': true,
    'star--filled': starValue <= displayValue,
    'star--half': Math.abs(starValue - displayValue) < step / 2,
    'star--hover': hoverValue.value !== null
  }
}

// Methods
const handleStarClick = (starValue: number) => {
  emit('update:value', starValue)
}

const handleStarMouseEnter = (starValue: number) => {
  hoverValue.value = starValue
}

const handleStarMouseLeave = () => {
  hoverValue.value = null
}
</script>

<template>
  <div class="star-rating">
    <div
      v-for="starValue in stars"
      :key="starValue"
      class="star-container"
      @click="handleStarClick(starValue)"
      @mouseenter="handleStarMouseEnter(starValue)"
      @mouseleave="handleStarMouseLeave"
    >
      <div class="star" :class="getStarClass(starValue)">
        <svg viewBox="0 0 24 24" fill="currentColor">
          <path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z" />
        </svg>
      </div>
      <div class="star-value">{{ starValue }}</div>
    </div>
    <div class="rating-value-display">
      {{ currentValue }}
    </div>
  </div>
</template>

<style scoped>
.star-rating {
  display: flex;
  align-items: center;
  gap: 8px;
  position: relative;
}

.star-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  cursor: pointer;
  transition: transform 0.2s;
  position: relative;
}

.star-container:hover {
  transform: scale(1.1);
}

.star {
  width: 40px;
  height: 40px;
  color: #e0e0e0;
  transition: color 0.2s, transform 0.2s;
  position: relative;
}

.star svg {
  width: 100%;
  height: 100%;
}

.star--filled {
  color: #ffc107;
}

.star--half {
  color: #ffc107;
  filter: brightness(0.8);
}

.star--hover {
  transform: scale(1.05);
}

.star-value {
  font-size: 12px;
  color: #666;
  margin-top: 4px;
  font-weight: 500;
}

.rating-value-display {
  min-width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #2196f3;
  color: #ffffff;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 600;
  margin-left: 12px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

@media (max-width: 768px) {
  .star {
    width: 32px;
    height: 32px;
  }

  .rating-value-display {
    min-width: 32px;
    height: 32px;
    font-size: 14px;
  }
}
</style>