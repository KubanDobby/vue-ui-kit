<template>
  <div class="pixel-slider-wrapper">
    <div v-if="label || showValue" class="pixel-slider-header">
      <span v-if="label" class="pixel-slider-label">{{ label }}</span>
      <span v-if="showValue" class="pixel-slider-value">{{ modelValue }}</span>
    </div>
    <input
      type="range"
      :min="min"
      :max="max"
      :step="step"
      :value="modelValue"
      @input="handleInput"
      class="pixel-slider"
    />
  </div>
</template>

<script setup lang="ts">
interface Props {
  modelValue: number
  min?: number
  max?: number
  step?: number
  label?: string
  showValue?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  min: 0,
  max: 100,
  step: 1,
  showValue: false
})

const emit = defineEmits<{
  'update:modelValue': [value: number]
}>()

const handleInput = (e: Event) => {
  const target = e.target as HTMLInputElement
  emit('update:modelValue', Number(target.value))
}
</script>
