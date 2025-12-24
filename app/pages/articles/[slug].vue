<template>
  <div class="article-detail" v-if="article">
    <header class="article-header">
      <div class="container">
        <div class="article-meta">
          <span class="category badge badge-accent" v-if="article.category">{{ article.category }}</span>
          <span class="date">{{ formatDate(article.publishDate) }}</span>
          <span class="reading-time" v-if="article.readingTime">{{ article.readingTime }}</span>
        </div>
        <h1>{{ article.title }}</h1>
        <p class="excerpt" v-if="article.excerpt">{{ article.excerpt }}</p>
        <div class="author-info" v-if="article.author">
          <div class="author-avatar">{{ article.author.charAt(0) }}</div>
          <div class="author-details">
            <span class="author-name">{{ article.author }}</span>
            <span class="publish-date">Published {{ formatDate(article.publishDate) }}</span>
          </div>
        </div>
      </div>
    </header>

    <div class="featured-image" v-if="article.featuredImage">
      <div class="container">
        <img :src="article.featuredImage" :alt="article.title" />
      </div>
    </div>

    <main class="container article-content">
      <article class="prose">
        <ContentRenderer :value="article" />
      </article>

      <div class="article-tags" v-if="article.tags?.length">
        <h4>Tags</h4>
        <div class="tags-list">
          <span class="badge badge-primary" v-for="tag in article.tags" :key="tag">{{ tag }}</span>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
const route = useRoute()

const { data: article } = await useAsyncData(`article-${route.params.slug}`, () =>
  queryContent('articles', route.params.slug).findOne()
)

useSeoMeta({
  title: () => article.value?.title ? `${article.value.title} - GameQuest` : 'Article - GameQuest',
  description: () => article.value?.description || article.value?.excerpt || 'Read this article on GameQuest',
  ogTitle: () => article.value?.title,
  ogDescription: () => article.value?.excerpt,
  ogImage: () => article.value?.featuredImage
})

const formatDate = (dateString) => {
  if (!dateString) return ''
  return new Date(dateString).toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
}
</script>

<style scoped>
.article-header {
  padding: var(--space-16) 0 var(--space-8);
  background: var(--color-surface);
}

.article-meta {
  display: flex;
  align-items: center;
  gap: var(--space-4);
  margin-bottom: var(--space-6);
  font-size: var(--text-sm);
  color: var(--color-text-muted);
}

.article-header h1 {
  font-size: var(--text-4xl);
  max-width: 800px;
  margin-bottom: var(--space-4);
}

.excerpt {
  font-size: var(--text-xl);
  color: var(--color-text-secondary);
  max-width: 700px;
  margin-bottom: var(--space-8);
}

.author-info {
  display: flex;
  align-items: center;
  gap: var(--space-4);
}

.author-avatar {
  width: 48px;
  height: 48px;
  border-radius: var(--radius-full);
  background: var(--gradient-primary);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: var(--text-lg);
  color: white;
}

.author-details {
  display: flex;
  flex-direction: column;
}

.author-name {
  font-weight: 600;
  color: var(--color-text-primary);
}

.publish-date {
  font-size: var(--text-sm);
  color: var(--color-text-muted);
}

.featured-image {
  padding: var(--space-8) 0;
}

.featured-image img {
  width: 100%;
  max-height: 500px;
  object-fit: cover;
  border-radius: var(--radius-xl);
}

.article-content {
  padding: var(--space-12) var(--space-4);
}

.article-content .prose {
  max-width: 700px;
  margin: 0 auto var(--space-12);
}

.article-tags {
  max-width: 700px;
  margin: 0 auto;
  padding-top: var(--space-8);
  border-top: 1px solid var(--color-border);
}

.article-tags h4 {
  margin-bottom: var(--space-4);
  font-size: var(--text-base);
}

.tags-list {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-2);
}

@media (max-width: 768px) {
  .article-header h1 {
    font-size: var(--text-3xl);
  }
  
  .excerpt {
    font-size: var(--text-lg);
  }
}
</style>
