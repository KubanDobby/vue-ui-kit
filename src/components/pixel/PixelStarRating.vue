<template>
  <div class="pixel-star-rating">
    <div
      v-for="i in maxStars"
      :key="i"
      class="pixel-star-rating-item"
    >
      <svg
        viewBox="0 0 24 24"
        :fill="i <= rating ? '#fbbf24' : '#4b5563'"
        class="w-full h-full"
        :style="i <= rating ? 'filter: drop-shadow(1px 1px 0 rgba(0,0,0,0.3))' : ''"
      >
        <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
      </svg>
    </div>
  </div>
</template>

<script setup lang="ts">
interface Props {
  rating: number
  maxStars?: number
}

withDefaults(defineProps<Props>(), {
  maxStars: 5
})
</script>
