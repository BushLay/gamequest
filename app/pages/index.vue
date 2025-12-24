<template>
  <div class="home-page">
    <!-- Hero Section -->
    <section class="hero">
      <div class="hero-background"></div>
      <div class="container hero-content">
        <h1 class="hero-title slide-up">
          Your Ultimate <span class="gradient-text">Gaming</span> Destination
        </h1>
        <p class="hero-subtitle slide-up">
          Discover game guides, news, and reviews to level up your gaming experience.
        </p>
        <div class="hero-actions slide-up">
          <NuxtLink to="/games" class="btn btn-primary">Explore Games</NuxtLink>
          <NuxtLink to="/guides" class="btn btn-secondary">Browse Guides</NuxtLink>
        </div>
      </div>
    </section>

    <!-- Featured Games -->
    <section class="section">
      <div class="container">
        <div class="section-header">
          <h2>Featured Games</h2>
          <NuxtLink to="/games" class="see-all">See all games →</NuxtLink>
        </div>
        <div class="grid grid-3">
          <GameCard v-for="game in games" :key="game._path" :game="game" />
        </div>
      </div>
    </section>

    <!-- Latest Articles -->
    <section class="section section-alt">
      <div class="container">
        <div class="section-header">
          <h2>Latest Articles</h2>
          <NuxtLink to="/articles" class="see-all">See all articles →</NuxtLink>
        </div>
        <div class="grid grid-2">
          <ArticleCard v-for="article in articles" :key="article._path" :article="article" />
        </div>
      </div>
    </section>

    <!-- Popular Guides -->
    <section class="section">
      <div class="container">
        <div class="section-header">
          <h2>Popular Guides</h2>
          <NuxtLink to="/guides" class="see-all">See all guides →</NuxtLink>
        </div>
        <div class="guides-list">
          <GuideCard v-for="guide in guides" :key="guide._path" :guide="guide" />
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
useSeoMeta({
  title: 'GameQuest - Your Ultimate Gaming Destination',
  description: 'Discover game guides, news, and reviews. Your one-stop destination for gaming content.',
  ogTitle: 'GameQuest - Your Ultimate Gaming Destination',
  ogDescription: 'Discover game guides, news, and reviews. Your one-stop destination for gaming content.'
})

const { data: games } = await useAsyncData('home-games', () =>
  queryContent('games').limit(3).find()
)

const { data: articles } = await useAsyncData('home-articles', () =>
  queryContent('articles').sort({ publishDate: -1 }).limit(2).find()
)

const { data: guides } = await useAsyncData('home-guides', () =>
  queryContent('guides').limit(3).find()
)
</script>

<style scoped>
.hero {
  position: relative;
  min-height: 80vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.hero-background {
  position: absolute;
  inset: 0;
  background: var(--gradient-hero);
  z-index: -2;
}

.hero-background::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 30% 50%, rgba(139, 92, 246, 0.15) 0%, transparent 50%),
              radial-gradient(circle at 70% 80%, rgba(99, 102, 241, 0.1) 0%, transparent 50%);
  z-index: -1;
}

.hero-content {
  text-align: center;
  max-width: 800px;
}

.hero-title {
  font-size: clamp(2.5rem, 6vw, 4rem);
  font-weight: 800;
  margin-bottom: var(--space-6);
  line-height: 1.1;
}

.gradient-text {
  background: var(--gradient-primary);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-subtitle {
  font-size: var(--text-xl);
  color: var(--color-text-secondary);
  margin-bottom: var(--space-8);
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.hero-actions {
  display: flex;
  gap: var(--space-4);
  justify-content: center;
  flex-wrap: wrap;
}

.section {
  padding: var(--space-24) 0;
}

.section-alt {
  background: var(--color-surface);
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: var(--space-8);
}

.section-header h2 {
  margin-bottom: 0;
}

.see-all {
  color: var(--color-primary-light);
  font-weight: 500;
  transition: color var(--transition-base);
}

.see-all:hover {
  color: var(--color-primary);
}

.guides-list {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

@media (max-width: 640px) {
  .section-header {
    flex-direction: column;
    align-items: flex-start;
    gap: var(--space-3);
  }
}
</style>
