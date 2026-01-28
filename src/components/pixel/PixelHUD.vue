<template>
  <div class="pixel-hud">
    <div v-for="(stat, index) in stats" :key="index" class="pixel-hud-item">
      <PixelIcon :type="stat.icon" size="sm" />
      <span class="pixel-hud-value">
        {{ stat.max ? `${stat.value}/${stat.max}` : stat.value }}
      </span>
    </div>
  </div>
</template>

<script setup lang="ts">
import PixelIcon from './PixelIcon.vue'

interface StatItem {
  icon: 'coin' | 'heart' | 'star' | 'diamond' | 'gem'
  value: number | string
  max?: number
}

interface Props {
  stats: StatItem[]
}

defineProps<Props>()
</script>
