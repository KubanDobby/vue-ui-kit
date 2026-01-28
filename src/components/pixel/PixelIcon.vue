<template>
  <div class="pixel-icon">
    <!-- Coin -->
    <div v-if="type === 'coin'" :class="['pixel-coin', sizeClass]">$</div>
    
    <!-- Heart -->
    <svg v-else-if="type === 'heart'" :class="['pixel-heart', sizeClass]" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
    </svg>
    
    <!-- Star -->
    <svg v-else-if="type === 'star'" :class="['pixel-star', sizeClass]" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
    </svg>
    
    <!-- Diamond -->
    <svg v-else-if="type === 'diamond'" :class="['pixel-diamond', sizeClass]" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 2L2 9l10 13 10-13-10-7z"/>
    </svg>
    
    <!-- Gem -->
    <svg v-else-if="type === 'gem'" :class="sizeClass" viewBox="0 0 24 24" fill="#a855f7" style="filter: drop-shadow(2px 2px 0 rgba(0,0,0,0.3)); width: 32px; height: 32px;">
      <path d="M12 2l-8 8 8 12 8-12-8-8z"/>
    </svg>
    
    <!-- Chest -->
    <svg v-else-if="type === 'chest'" :class="sizeClass" viewBox="0 0 24 24" fill="#d97706" style="filter: drop-shadow(2px 2px 0 rgba(0,0,0,0.3)); width: 32px; height: 32px;">
      <rect x="2" y="6" width="20" height="14" rx="2"/>
      <rect x="2" y="6" width="20" height="4"/>
      <rect x="10" y="10" width="4" height="4" fill="#fbbf24"/>
    </svg>
    
    <!-- Key -->
    <svg v-else-if="type === 'key'" :class="sizeClass" viewBox="0 0 24 24" fill="#fbbf24" style="filter: drop-shadow(2px 2px 0 rgba(0,0,0,0.3)); width: 32px; height: 32px;">
      <circle cx="8" cy="12" r="4"/>
      <path d="M12 12h8v4h-4v4h-4v-8z"/>
    </svg>
    
    <!-- Potion -->
    <svg v-else-if="type === 'potion'" :class="sizeClass" viewBox="0 0 24 24" fill="#ef4444" style="filter: drop-shadow(2px 2px 0 rgba(0,0,0,0.3)); width: 32px; height: 32px;">
      <path d="M9 2h6v4h-6V2zm3 6l-6 6v6h12v-6l-6-6z"/>
    </svg>
    
    <!-- Sword -->
    <svg v-else-if="type === 'sword'" :class="sizeClass" viewBox="0 0 24 24" fill="#9ca3af" style="filter: drop-shadow(2px 2px 0 rgba(0,0,0,0.3)); width: 32px; height: 32px;">
      <path d="M14.5 2l-4 4L4 4.5 2.5 6l6 6-4 4 2 2 4-4 6 6 1.5-1.5L17.5 13l4-4-2-2-4 4-6-6z"/>
    </svg>
    
    <!-- Shield -->
    <svg v-else-if="type === 'shield'" :class="sizeClass" viewBox="0 0 24 24" fill="#3b82f6" style="filter: drop-shadow(2px 2px 0 rgba(0,0,0,0.3)); width: 32px; height: 32px;">
      <path d="M12 2L4 5v6c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V5l-8-3z"/>
    </svg>
  </div>
</template>

<script setup lang="ts">
interface Props {
  type: 'coin' | 'heart' | 'star' | 'diamond' | 'gem' | 'chest' | 'key' | 'potion' | 'sword' | 'shield'
  size?: 'sm' | 'md' | 'lg'
}

const props = withDefaults(defineProps<Props>(), {
  size: 'md'
})

const sizeClass = {
  sm: 'w-6 h-6',
  md: '',
  lg: 'w-12 h-12'
}[props.size]
</script>
