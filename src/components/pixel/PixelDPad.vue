<template>
  <div class="pixel-dpad">
    <button class="pixel-dpad-btn pixel-dpad-up" @click="$emit('up')">
      <svg viewBox="0 0 24 24" fill="white" class="w-6 h-6">
        <path d="M12 4l-8 8h16l-8-8z"/>
      </svg>
    </button>
    <button class="pixel-dpad-btn pixel-dpad-down" @click="$emit('down')">
      <svg viewBox="0 0 24 24" fill="white" class="w-6 h-6">
        <path d="M12 20l8-8H4l8 8z"/>
      </svg>
    </button>
    <button class="pixel-dpad-btn pixel-dpad-left" @click="$emit('left')">
      <svg viewBox="0 0 24 24" fill="white" class="w-6 h-6">
        <path d="M4 12l8-8v16l-8-8z"/>
      </svg>
    </button>
    <button class="pixel-dpad-btn pixel-dpad-right" @click="$emit('right')">
      <svg viewBox="0 0 24 24" fill="white" class="w-6 h-6">
        <path d="M20 12l-8-8v16l8-8z"/>
      </svg>
    </button>
    <div class="pixel-dpad-center" />
  </div>
</template>

<script setup lang="ts">
defineEmits<{
  up: []
  down: []
  left: []
  right: []
}>()
</script>
