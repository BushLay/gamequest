<template>
  <NuxtLink :to="`/articles/${article._path?.split('/').pop()}`" class="article-card">
    <div class="card-image" v-if="article.featuredImage">
      <img :src="article.featuredImage" :alt="article.title" />
      <span class="category-badge badge badge-accent" v-if="article.category">
        {{ article.category }}
      </span>
    </div>
    <div class="card-content">
      <div class="card-meta">
        <span class="date">{{ formatDate(article.publishDate) }}</span>
        <span class="reading-time" v-if="article.readingTime">{{ article.readingTime }}</span>
      </div>
      <h3 class="card-title">{{ article.title }}</h3>
      <p class="card-excerpt" v-if="article.excerpt">{{ article.excerpt }}</p>
      <div class="card-footer">
        <span class="author" v-if="article.author">By {{ article.author }}</span>
      </div>
    </div>
  </NuxtLink>
</template>

<script setup>
defineProps({
  article: {
    type: Object,
    required: true
  }
})

const formatDate = (dateString) => {
  if (!dateString) return ''
  return new Date(dateString).toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'short',
    day: 'numeric'
  })
}
</script>

<style scoped>
.article-card {
  display: block;
  background: var(--color-surface);
  border-radius: var(--radius-xl);
  overflow: hidden;
  border: 1px solid var(--color-border);
  transition: all var(--transition-base);
  text-decoration: none;
}

.article-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-xl);
  border-color: var(--color-primary);
}

.card-image {
  position: relative;
  aspect-ratio: 16 / 9;
  overflow: hidden;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform var(--transition-slow);
}

.article-card:hover .card-image img {
  transform: scale(1.05);
}

.category-badge {
  position: absolute;
  top: var(--space-3);
  left: var(--space-3);
}

.card-content {
  padding: var(--space-6);
}

.card-meta {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  margin-bottom: var(--space-3);
  font-size: var(--text-sm);
  color: var(--color-text-muted);
}

.card-title {
  font-size: var(--text-xl);
  font-weight: 700;
  margin-bottom: var(--space-3);
  color: var(--color-text-primary);
  line-height: 1.3;
}

.card-excerpt {
  font-size: var(--text-sm);
  color: var(--color-text-secondary);
  margin-bottom: var(--space-4);
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.card-footer {
  padding-top: var(--space-4);
  border-top: 1px solid var(--color-border);
}

.author {
  font-size: var(--text-sm);
  color: var(--color-text-muted);
}
</style>
