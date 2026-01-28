<template>
  <button
    :class="[
      'pixel-btn',
      `pixel-btn-${variant}`,
      sizeClass,
      { 'opacity-50 cursor-not-allowed': disabled }
    ]"
    @click="handleClick"
    :disabled="disabled"
  >
    <span v-if="icon" class="mr-2">{{ icon }}</span>
    <slot />
  </button>
</template>

<script setup lang="ts">
interface Props {
  variant?: 'green' | 'red' | 'yellow' | 'blue' | 'purple' | 'gray'
  size?: 'sm' | 'md' | 'lg'
  disabled?: boolean
  icon?: string
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'green',
  size: 'md',
  disabled: false
})

const emit = defineEmits<{
  click: []
}>()

const sizeClass = {
  sm: 'pixel-btn-sm',
  md: '',
  lg: 'pixel-btn-lg'
}[props.size]

const handleClick = () => {
  if (!props.disabled) {
    emit('click')
  }
}
</script>
