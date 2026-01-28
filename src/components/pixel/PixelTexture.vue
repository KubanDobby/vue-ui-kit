<template>
  <div
    :class="textureClass"
    :style="{ width, height }"
  >
    <slot />
  </div>
</template>

<script setup lang="ts">
interface Props {
  type: 'stone' | 'brick' | 'grass' | 'cloud' | 'dirt' | 'wood'
  width?: string
  height?: string
}

const props = withDefaults(defineProps<Props>(), {
  width: '100%',
  height: '100px'
})

const textureClass = {
  stone: 'texture-stone',
  brick: 'texture-brick',
  grass: 'texture-grass',
  cloud: 'texture-cloud',
  dirt: 'bg-amber-800',
  wood: 'bg-amber-700'
}[props.type]
</script>
