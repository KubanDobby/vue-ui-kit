<template>
  <div class="pixel-level-badge">
    <span class="pixel-level-badge-prefix">LVL</span>
    <span>{{ level }}</span>
  </div>
</template>

<script setup lang="ts">
interface Props {
  level: number
}

defineProps<Props>()
</script>
