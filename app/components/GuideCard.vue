<template>
  <NuxtLink :to="guidePath" class="guide-card">
    <div class="card-content">
      <div class="card-header">
        <span class="difficulty-badge" :class="`difficulty-${guide.difficulty?.toLowerCase()}`">
          {{ guide.difficulty || 'General' }}
        </span>
        <span class="game-badge badge badge-primary" v-if="guide.gameTitle">
          {{ guide.gameTitle }}
        </span>
      </div>
      <h3 class="card-title">{{ guide.title }}</h3>
      <p class="card-description" v-if="guide.description">{{ guide.description }}</p>
      <div class="card-meta">
        <span class="reading-time" v-if="guide.readingTime">📖 {{ guide.readingTime }}</span>
        <span class="update-date" v-if="guide.updateDate">Updated: {{ formatDate(guide.updateDate) }}</span>
      </div>
    </div>
    <div class="card-arrow">→</div>
  </NuxtLink>
</template>

<script setup>
const props = defineProps({
  guide: {
    type: Object,
    required: true
  }
})

const guidePath = computed(() => {
  const path = props.guide._path
  return path?.replace('/guides/', '/guides/') || '#'
})

const formatDate = (dateString) => {
  if (!dateString) return ''
  return new Date(dateString).toLocaleDateString('en-US', {
    month: 'short',
    day: 'numeric',
    year: 'numeric'
  })
}
</script>

<style scoped>
.guide-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: var(--color-surface);
  border-radius: var(--radius-xl);
  padding: var(--space-6);
  border: 1px solid var(--color-border);
  transition: all var(--transition-base);
  text-decoration: none;
}

.guide-card:hover {
  transform: translateX(8px);
  border-color: var(--color-primary);
  box-shadow: var(--shadow-lg);
}

.card-header {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-2);
  margin-bottom: var(--space-3);
}

.difficulty-badge {
  padding: var(--space-1) var(--space-3);
  font-size: var(--text-xs);
  font-weight: 600;
  border-radius: var(--radius-full);
  text-transform: uppercase;
}

.difficulty-beginner {
  background: rgba(16, 185, 129, 0.2);
  color: var(--color-secondary);
}

.difficulty-intermediate {
  background: rgba(245, 158, 11, 0.2);
  color: var(--color-accent);
}

.difficulty-advanced {
  background: rgba(239, 68, 68, 0.2);
  color: var(--color-danger);
}

.card-title {
  font-size: var(--text-lg);
  font-weight: 700;
  margin-bottom: var(--space-2);
  color: var(--color-text-primary);
}

.card-description {
  font-size: var(--text-sm);
  color: var(--color-text-muted);
  margin-bottom: var(--space-3);
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.card-meta {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-4);
  font-size: var(--text-sm);
  color: var(--color-text-muted);
}

.card-arrow {
  font-size: var(--text-2xl);
  color: var(--color-primary);
  opacity: 0;
  transform: translateX(-10px);
  transition: all var(--transition-base);
}

.guide-card:hover .card-arrow {
  opacity: 1;
  transform: translateX(0);
}

@media (max-width: 640px) {
  .guide-card {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .card-arrow {
    display: none;
  }
}
</style>
