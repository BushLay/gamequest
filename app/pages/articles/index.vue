<template>
  <div class="articles-page">
    <div class="container">
      <header class="page-header">
        <h1>Articles</h1>
        <p>Stay updated with the latest gaming news, reviews, and features.</p>
      </header>

      <!-- Category Filter -->
      <FilterBar 
        v-model="selectedCategory" 
        :options="allCategories"
      />

      <!-- Articles Grid -->
      <div class="grid grid-2">
        <ArticleCard v-for="article in filteredArticles" :key="article._path" :article="article" />
      </div>

      <div v-if="!filteredArticles?.length" class="empty-state">
        <p>No articles found for this category.</p>
        <button class="btn btn-secondary" @click="selectedCategory = 'all'">Clear Filter</button>
      </div>
    </div>
  </div>
</template>

<script setup>
useSeoMeta({
  title: 'Articles - GameQuest',
  description: 'Read the latest gaming news, reviews, and in-depth features from GameQuest.',
  ogTitle: 'Articles - GameQuest',
  ogDescription: 'Read the latest gaming news, reviews, and in-depth features from GameQuest.'
})

const selectedCategory = ref('all')

const { data: articles } = await useAsyncData('articles', () =>
  queryContent('articles').sort({ publishDate: -1 }).find()
)

// Extract all unique categories from articles
const allCategories = computed(() => {
  if (!articles.value) return []
  const categories = new Set()
  articles.value.forEach(article => {
    if (article.category) {
      categories.add(article.category)
    }
  })
  return Array.from(categories).sort()
})

// Filter articles by selected category
const filteredArticles = computed(() => {
  if (!articles.value) return []
  if (selectedCategory.value === 'all') return articles.value
  return articles.value.filter(article => 
    article.category === selectedCategory.value
  )
})
</script>

<style scoped>
.articles-page {
  padding: var(--space-12) 0;
}

.page-header {
  margin-bottom: var(--space-8);
}

.page-header h1 {
  font-size: var(--text-4xl);
  margin-bottom: var(--space-4);
}

.page-header p {
  font-size: var(--text-lg);
  color: var(--color-text-secondary);
  max-width: 600px;
}

.empty-state {
  text-align: center;
  padding: var(--space-16);
  color: var(--color-text-muted);
}

.empty-state p {
  margin-bottom: var(--space-4);
}
</style>
