<template>
  <div :class="panelClass">
    <div v-if="title" :class="headerClass">
      {{ title }}
    </div>
    <div class="mt-2">
      <slot />
    </div>
  </div>
</template>

<script setup lang="ts">
interface Props {
  title?: string
  variant?: 'light' | 'dark'
  headerColor?: 'red' | 'green' | 'yellow' | 'blue' | 'purple'
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'light',
  headerColor: 'red'
})

const panelClass = props.variant === 'dark' ? 'pixel-panel-dark' : 'pixel-panel'

const headerClass = {
  'pixel-panel-header': props.headerColor === 'red',
  'pixel-panel-header pixel-panel-header-green': props.headerColor === 'green',
  'pixel-panel-header pixel-panel-header-yellow': props.headerColor === 'yellow',
  'pixel-panel-header pixel-panel-header-blue': props.headerColor === 'blue',
  'pixel-panel-header pixel-panel-header-purple': props.headerColor === 'purple'
}
</script>
