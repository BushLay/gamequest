<template>
  <div class="guide-detail" v-if="guide">
    <header class="guide-header">
      <div class="container">
        <nav class="breadcrumb">
          <NuxtLink to="/guides">Guides</NuxtLink>
          <span>/</span>
          <NuxtLink v-if="guide.gameTitle" :to="`/games/${guide.game}`">{{ guide.gameTitle }}</NuxtLink>
          <span v-if="guide.gameTitle">/</span>
          <span>{{ guide.title }}</span>
        </nav>
        
        <div class="guide-meta">
          <span class="difficulty-badge" :class="`difficulty-${guide.difficulty?.toLowerCase()}`">
            {{ guide.difficulty || 'General' }}
          </span>
          <span class="category badge badge-primary" v-if="guide.category">{{ guide.category }}</span>
        </div>
        
        <h1>{{ guide.title }}</h1>
        <p class="description" v-if="guide.description">{{ guide.description }}</p>
        
        <div class="guide-info">
          <span v-if="guide.author">By {{ guide.author }}</span>
          <span v-if="guide.readingTime">📖 {{ guide.readingTime }}</span>
          <span v-if="guide.updateDate">Updated {{ formatDate(guide.updateDate) }}</span>
        </div>
      </div>
    </header>

    <main class="container guide-content">
      <aside class="toc" v-if="guide.body?.toc?.links?.length">
        <h3>Table of Contents</h3>
        <nav>
          <ul>
            <li v-for="link in guide.body.toc.links" :key="link.id">
              <a :href="`#${link.id}`">{{ link.text }}</a>
              <ul v-if="link.children?.length">
                <li v-for="child in link.children" :key="child.id">
                  <a :href="`#${child.id}`">{{ child.text }}</a>
                </li>
              </ul>
            </li>
          </ul>
        </nav>
      </aside>

      <article class="prose">
        <ContentRenderer :value="guide" />
      </article>
    </main>
  </div>
</template>

<script setup>
const route = useRoute()
const slug = computed(() => {
  const params = route.params.slug
  return Array.isArray(params) ? params.join('/') : params
})

const { data: guide } = await useAsyncData(`guide-${slug.value}`, () =>
  queryContent('guides', ...route.params.slug).findOne()
)

useSeoMeta({
  title: () => guide.value?.title ? `${guide.value.title} - GameQuest` : 'Guide - GameQuest',
  description: () => guide.value?.description || 'Read this guide on GameQuest',
  ogTitle: () => guide.value?.title,
  ogDescription: () => guide.value?.description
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
.guide-header {
  padding: var(--space-12) 0;
  background: var(--color-surface);
}

.breadcrumb {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  font-size: var(--text-sm);
  color: var(--color-text-muted);
  margin-bottom: var(--space-6);
}

.breadcrumb a {
  color: var(--color-text-muted);
  transition: color var(--transition-base);
}

.breadcrumb a:hover {
  color: var(--color-primary-light);
}

.guide-meta {
  display: flex;
  gap: var(--space-3);
  margin-bottom: var(--space-4);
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

.guide-header h1 {
  font-size: var(--text-4xl);
  margin-bottom: var(--space-4);
}

.description {
  font-size: var(--text-lg);
  color: var(--color-text-secondary);
  max-width: 700px;
  margin-bottom: var(--space-6);
}

.guide-info {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-6);
  font-size: var(--text-sm);
  color: var(--color-text-muted);
}

.guide-content {
  display: grid;
  grid-template-columns: 250px 1fr;
  gap: var(--space-12);
  padding: var(--space-12) var(--space-4);
  align-items: start;
}

.toc {
  position: sticky;
  top: 100px;
  background: var(--color-surface);
  border-radius: var(--radius-xl);
  padding: var(--space-6);
  border: 1px solid var(--color-border);
}

.toc h3 {
  font-size: var(--text-base);
  margin-bottom: var(--space-4);
}

.toc ul {
  list-style: none;
  padding: 0;
}

.toc > nav > ul > li {
  margin-bottom: var(--space-2);
}

.toc a {
  font-size: var(--text-sm);
  color: var(--color-text-muted);
  transition: color var(--transition-base);
  display: block;
  padding: var(--space-1) 0;
}

.toc a:hover {
  color: var(--color-primary-light);
}

.toc ul ul {
  padding-left: var(--space-4);
  margin-top: var(--space-1);
}

.toc ul ul a {
  font-size: var(--text-xs);
}

@media (max-width: 1024px) {
  .guide-content {
    grid-template-columns: 1fr;
  }
  
  .toc {
    position: static;
    display: none;
  }
}

@media (max-width: 768px) {
  .guide-header h1 {
    font-size: var(--text-3xl);
  }
}
</style>
