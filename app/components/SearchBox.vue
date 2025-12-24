<template>
  <div class="search-box" :class="{ 'is-expanded': isExpanded }">
    <button class="search-toggle" @click="toggleSearch" aria-label="Toggle search">
      <span class="search-icon">🔍</span>
    </button>
    
    <div class="search-input-wrapper" v-show="isExpanded">
      <input
        ref="searchInput"
        v-model="searchQuery"
        type="text"
        placeholder="Search games, articles, guides..."
        class="search-input"
        @keyup.enter="performSearch"
        @keyup.escape="closeSearch"
      />
      <button v-if="searchQuery" class="clear-btn" @click="clearSearch">✕</button>
    </div>
  </div>
</template>

<script setup>
const router = useRouter()
const searchQuery = ref('')
const isExpanded = ref(false)
const searchInput = ref(null)

const toggleSearch = () => {
  isExpanded.value = !isExpanded.value
  if (isExpanded.value) {
    nextTick(() => {
      searchInput.value?.focus()
    })
  }
}

const closeSearch = () => {
  isExpanded.value = false
  searchQuery.value = ''
}

const clearSearch = () => {
  searchQuery.value = ''
  searchInput.value?.focus()
}

const performSearch = () => {
  if (searchQuery.value.trim()) {
    router.push(`/search?q=${encodeURIComponent(searchQuery.value.trim())}`)
    closeSearch()
  }
}
</script>

<style scoped>
.search-box {
  display: flex;
  align-items: center;
  gap: var(--space-2);
}

.search-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  cursor: pointer;
  transition: all var(--transition-base);
}

.search-toggle:hover {
  background: var(--color-surface-elevated);
  border-color: var(--color-primary);
}

.search-icon {
  font-size: 1rem;
}

.search-input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.search-input {
  width: 250px;
  padding: var(--space-2) var(--space-4);
  padding-right: var(--space-8);
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  color: var(--color-text-primary);
  font-size: var(--text-sm);
  outline: none;
  transition: all var(--transition-base);
}

.search-input::placeholder {
  color: var(--color-text-muted);
}

.search-input:focus {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(139, 92, 246, 0.1);
}

.clear-btn {
  position: absolute;
  right: 8px;
  background: none;
  border: none;
  color: var(--color-text-muted);
  cursor: pointer;
  padding: var(--space-1);
  font-size: 0.75rem;
}

.clear-btn:hover {
  color: var(--color-text-primary);
}

@media (max-width: 768px) {
  .search-box.is-expanded {
    position: absolute;
    left: var(--space-4);
    right: var(--space-4);
    top: 50%;
    transform: translateY(-50%);
    background: var(--color-background);
    padding: var(--space-2);
    z-index: 100;
  }
  
  .search-box.is-expanded .search-input-wrapper {
    flex: 1;
  }
  
  .search-box.is-expanded .search-input {
    width: 100%;
  }
}
</style>
