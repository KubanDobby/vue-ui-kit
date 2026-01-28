<template>
  <div class="pixel-tabs">
    <button
      v-for="tab in tabs"
      :key="tab.id"
      :class="['pixel-tab', { active: modelValue === tab.id }]"
      @click="selectTab(tab.id)"
    >
      <span v-if="tab.icon" class="mr-1">{{ tab.icon }}</span>
      {{ tab.label }}
    </button>
  </div>
</template>

<script setup lang="ts">
interface Tab {
  id: string
  label: string
  icon?: string
}

interface Props {
  tabs: Tab[]
  modelValue: string
}

const props = defineProps<Props>()

const emit = defineEmits<{
  'update:modelValue': [value: string]
  change: [tabId: string]
}>()

const selectTab = (tabId: string) => {
  emit('update:modelValue', tabId)
  emit('change', tabId)
}
</script>
