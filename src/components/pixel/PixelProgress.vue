<template>
  <div>
    <div v-if="label || showValue" class="flex justify-between items-center mb-1">
      <span v-if="label" class="text-xs text-gray-600">{{ label }}</span>
      <span v-if="showValue" class="text-xs font-bold text-gray-700">
        {{ value }}/{{ max }}
      </span>
    </div>
    <div class="pixel-progress">
      <div 
        :class="fillClass"
        :style="{ width: `${percentage}%` }"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface Props {
  value: number
  max?: number
  variant?: 'green' | 'red' | 'yellow' | 'blue'
  showValue?: boolean
  label?: string
}

const props = withDefaults(defineProps<Props>(), {
  max: 100,
  variant: 'green',
  showValue: false
})

const percentage = computed(() => {
  return Math.min(100, Math.max(0, (props.value / props.max) * 100))
})

const fillClass = computed(() => {
  const base = 'pixel-progress-fill'
  switch (props.variant) {
    case 'red': return `${base} pixel-progress-fill-red`
    case 'yellow': return `${base} pixel-progress-fill-yellow`
    case 'blue': return `${base} pixel-progress-fill-blue`
    default: return base
  }
})
</script>
