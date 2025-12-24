<template>
  <div class="game-detail" v-if="game">
    <header class="game-header">
      <div class="header-background">
        <img :src="game.cover || '/images/placeholder-game.jpg'" :alt="game.title" />
        <div class="header-overlay"></div>
      </div>
      <div class="container header-content">
        <div class="game-meta">
          <span class="rating" v-if="game.rating">⭐ {{ game.rating }}/10</span>
          <span class="metascore" v-if="game.metascore">Metascore: {{ game.metascore }}</span>
        </div>
        <h1>{{ game.title }}</h1>
        <p class="description">{{ game.description }}</p>
        <div class="game-info">
          <div class="info-item" v-if="game.developer">
            <span class="label">Developer</span>
            <span class="value">{{ game.developer }}</span>
          </div>
          <div class="info-item" v-if="game.publisher">
            <span class="label">Publisher</span>
            <span class="value">{{ game.publisher }}</span>
          </div>
          <div class="info-item" v-if="game.releaseDate">
            <span class="label">Release Date</span>
            <span class="value">{{ formatDate(game.releaseDate) }}</span>
          </div>
        </div>
        <div class="tags">
          <span class="badge badge-primary" v-for="genre in game.genres" :key="genre">
            {{ genre }}
          </span>
          <span class="badge badge-success" v-for="platform in game.platforms?.slice(0, 4)" :key="platform">
            {{ platform }}
          </span>
        </div>
      </div>
    </header>

    <main class="container game-content">
      <article class="prose">
        <ContentRenderer :value="game" />
      </article>

      <!-- Related Guides -->
      <aside class="related-guides" v-if="relatedGuides?.length">
        <h2>Related Guides</h2>
        <div class="guides-list">
          <GuideCard v-for="guide in relatedGuides" :key="guide._path" :guide="guide" />
        </div>
      </aside>
    </main>
  </div>
</template>

<script setup>
const route = useRoute()

const { data: game } = await useAsyncData(`game-${route.params.slug}`, () =>
  queryContent('games', route.params.slug).findOne()
)

const { data: relatedGuides } = await useAsyncData(`guides-${route.params.slug}`, () =>
  queryContent('guides', route.params.slug).find()
)

useSeoMeta({
  title: () => game.value?.title ? `${game.value.title} - GameQuest` : 'Game - GameQuest',
  description: () => game.value?.description || 'Game details on GameQuest',
  ogTitle: () => game.value?.title,
  ogDescription: () => game.value?.description,
  ogImage: () => game.value?.cover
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
.game-header {
  position: relative;
  min-height: 60vh;
  display: flex;
  align-items: flex-end;
  padding: var(--space-12) 0;
}

.header-background {
  position: absolute;
  inset: 0;
  z-index: -1;
}

.header-background img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.header-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, var(--color-background) 0%, rgba(15, 23, 42, 0.7) 50%, rgba(15, 23, 42, 0.3) 100%);
}

.header-content h1 {
  font-size: var(--text-5xl);
  margin-bottom: var(--space-4);
}

.game-meta {
  display: flex;
  gap: var(--space-4);
  margin-bottom: var(--space-4);
}

.rating, .metascore {
  padding: var(--space-2) var(--space-4);
  background: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(8px);
  border-radius: var(--radius-lg);
  font-weight: 600;
}

.rating {
  color: var(--color-accent);
}

.metascore {
  color: var(--color-secondary);
}

.description {
  font-size: var(--text-lg);
  max-width: 700px;
  margin-bottom: var(--space-6);
}

.game-info {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-8);
  margin-bottom: var(--space-6);
}

.info-item {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.info-item .label {
  font-size: var(--text-sm);
  color: var(--color-text-muted);
}

.info-item .value {
  font-weight: 600;
  color: var(--color-text-primary);
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-2);
}

.game-content {
  padding: var(--space-16) var(--space-4);
}

.game-content .prose {
  margin: 0 auto var(--space-16);
}

.related-guides h2 {
  margin-bottom: var(--space-6);
}

.guides-list {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

@media (max-width: 768px) {
  .game-header {
    min-height: 50vh;
  }
  
  .header-content h1 {
    font-size: var(--text-3xl);
  }
}
</style>
