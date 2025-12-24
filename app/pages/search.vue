<template>
  <div class="search-page">
    <div class="container">
      <header class="search-header">
        <h1>Search Results</h1>
        <div class="search-form">
          <input
            v-model="searchQuery"
            type="text"
            placeholder="Search games, articles, guides..."
            class="search-input-large"
            @keyup.enter="updateSearch"
          />
          <button class="btn btn-primary" @click="updateSearch">Search</button>
        </div>
        <p class="results-count" v-if="searchQuery">
          Found <strong>{{ totalResults }}</strong> results for "<em>{{ searchQuery }}</em>"
        </p>
      </header>

      <div class="search-results" v-if="searchQuery">
        <!-- Games Results -->
        <section class="result-section" v-if="gameResults?.length">
          <h2>🎮 Games ({{ gameResults.length }})</h2>
          <div class="grid grid-3">
            <GameCard v-for="game in gameResults" :key="game._path" :game="game" />
          </div>
        </section>

        <!-- Articles Results -->
        <section class="result-section" v-if="articleResults?.length">
          <h2>📰 Articles ({{ articleResults.length }})</h2>
          <div class="grid grid-2">
            <ArticleCard v-for="article in articleResults" :key="article._path" :article="article" />
          </div>
        </section>

        <!-- Guides Results -->
        <section class="result-section" v-if="guideResults?.length">
          <h2>📚 Guides ({{ guideResults.length }})</h2>
          <div class="guides-list">
            <GuideCard v-for="guide in guideResults" :key="guide._path" :guide="guide" />
          </div>
        </section>

        <!-- No Results -->
        <div class="no-results" v-if="totalResults === 0 && searchQuery">
          <div class="no-results-icon">🔍</div>
          <h3>No results found</h3>
          <p>Try different keywords or browse our content:</p>
          <div class="browse-links">
            <NuxtLink to="/games" class="btn btn-secondary">Browse Games</NuxtLink>
            <NuxtLink to="/articles" class="btn btn-secondary">Browse Articles</NuxtLink>
            <NuxtLink to="/guides" class="btn btn-secondary">Browse Guides</NuxtLink>
          </div>
        </div>
      </div>

      <!-- Initial State -->
      <div class="search-initial" v-else>
        <div class="search-initial-icon">🔍</div>
        <h3>Start Your Search</h3>
        <p>Enter keywords to search across games, articles, and guides.</p>
      </div>
    </div>
  </div>
</template>

<script setup>
const route = useRoute()
const router = useRouter()

const searchQuery = ref(route.query.q || '')

useSeoMeta({
  title: () => searchQuery.value ? `Search: ${searchQuery.value} - GameQuest` : 'Search - GameQuest',
  description: 'Search for games, articles, and guides on GameQuest'
})

// Search for games
const { data: gameResults } = await useAsyncData(
  `search-games-${searchQuery.value}`,
  () => {
    if (!searchQuery.value) return []
    return queryContent('games')
      .where({
        $or: [
          { title: { $icontains: searchQuery.value } },
          { description: { $icontains: searchQuery.value } },
          { developer: { $icontains: searchQuery.value } },
          { genres: { $contains: searchQuery.value } }
        ]
      })
      .find()
  },
  { watch: [searchQuery] }
)

// Search for articles
const { data: articleResults } = await useAsyncData(
  `search-articles-${searchQuery.value}`,
  () => {
    if (!searchQuery.value) return []
    return queryContent('articles')
      .where({
        $or: [
          { title: { $icontains: searchQuery.value } },
          { description: { $icontains: searchQuery.value } },
          { excerpt: { $icontains: searchQuery.value } },
          { tags: { $contains: searchQuery.value } }
        ]
      })
      .find()
  },
  { watch: [searchQuery] }
)

// Search for guides
const { data: guideResults } = await useAsyncData(
  `search-guides-${searchQuery.value}`,
  () => {
    if (!searchQuery.value) return []
    return queryContent('guides')
      .where({
        $or: [
          { title: { $icontains: searchQuery.value } },
          { description: { $icontains: searchQuery.value } },
          { gameTitle: { $icontains: searchQuery.value } },
          { tags: { $contains: searchQuery.value } }
        ]
      })
      .find()
  },
  { watch: [searchQuery] }
)

const totalResults = computed(() => {
  return (gameResults.value?.length || 0) + 
         (articleResults.value?.length || 0) + 
         (guideResults.value?.length || 0)
})

const updateSearch = () => {
  if (searchQuery.value.trim()) {
    router.push(`/search?q=${encodeURIComponent(searchQuery.value.trim())}`)
  }
}

// Watch for route query changes
watch(() => route.query.q, (newQuery) => {
  if (newQuery) {
    searchQuery.value = newQuery
  }
})
</script>

<style scoped>
.search-page {
  padding: var(--space-12) 0;
  min-height: 70vh;
}

.search-header {
  margin-bottom: var(--space-12);
}

.search-header h1 {
  font-size: var(--text-4xl);
  margin-bottom: var(--space-6);
}

.search-form {
  display: flex;
  gap: var(--space-4);
  margin-bottom: var(--space-4);
}

.search-input-large {
  flex: 1;
  max-width: 600px;
  padding: var(--space-4) var(--space-6);
  background: var(--color-surface);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-xl);
  color: var(--color-text-primary);
  font-size: var(--text-lg);
  outline: none;
  transition: all var(--transition-base);
}

.search-input-large::placeholder {
  color: var(--color-text-muted);
}

.search-input-large:focus {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 4px rgba(139, 92, 246, 0.15);
}

.results-count {
  color: var(--color-text-secondary);
  font-size: var(--text-lg);
}

.results-count strong {
  color: var(--color-primary-light);
}

.results-count em {
  color: var(--color-text-primary);
  font-style: normal;
}

.result-section {
  margin-bottom: var(--space-12);
}

.result-section h2 {
  font-size: var(--text-2xl);
  margin-bottom: var(--space-6);
  padding-bottom: var(--space-3);
  border-bottom: 2px solid var(--color-primary);
  display: inline-block;
}

.guides-list {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

.no-results, .search-initial {
  text-align: center;
  padding: var(--space-16);
}

.no-results-icon, .search-initial-icon {
  font-size: 4rem;
  margin-bottom: var(--space-4);
  opacity: 0.5;
}

.no-results h3, .search-initial h3 {
  font-size: var(--text-2xl);
  margin-bottom: var(--space-2);
}

.no-results p, .search-initial p {
  color: var(--color-text-muted);
  margin-bottom: var(--space-6);
}

.browse-links {
  display: flex;
  gap: var(--space-4);
  justify-content: center;
  flex-wrap: wrap;
}

@media (max-width: 640px) {
  .search-form {
    flex-direction: column;
  }
  
  .search-input-large {
    max-width: none;
  }
}
</style>
