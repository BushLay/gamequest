<template>
  <div class="filter-bar">
    <div class="filter-label">Filter by:</div>
    <div class="filter-chips">
      <button 
        class="filter-chip" 
        :class="{ 'is-active': !modelValue || modelValue === 'all' }"
        @click="$emit('update:modelValue', 'all')"
      >
        All
      </button>
      <button 
        v-for="option in options" 
        :key="option"
        class="filter-chip"
        :class="{ 'is-active': modelValue === option }"
        @click="$emit('update:modelValue', option)"
      >
        {{ option }}
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  options: {
    type: Array,
    required: true
  },
  modelValue: {
    type: String,
    default: 'all'
  }
})

defineEmits(['update:modelValue'])
</script>

<style scoped>
.filter-bar {
  display: flex;
  align-items: center;
  gap: var(--space-4);
  margin-bottom: var(--space-8);
  flex-wrap: wrap;
}

.filter-label {
  font-weight: 600;
  color: var(--color-text-secondary);
  font-size: var(--text-sm);
}

.filter-chips {
  display: flex;
  gap: var(--space-2);
  flex-wrap: wrap;
}

.filter-chip {
  padding: var(--space-2) var(--space-4);
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-full);
  color: var(--color-text-secondary);
  font-size: var(--text-sm);
  font-weight: 500;
  cursor: pointer;
  transition: all var(--transition-base);
}

.filter-chip:hover {
  background: var(--color-surface-elevated);
  border-color: var(--color-primary);
  color: var(--color-text-primary);
}

.filter-chip.is-active {
  background: var(--gradient-primary);
  border-color: transparent;
  color: white;
}
</style>
