<template>
  <div class="games-page">
    <div class="container">
      <header class="page-header">
        <h1>Games</h1>
        <p>Explore our collection of game profiles and discover your next adventure.</p>
      </header>

      <!-- Genre Filter -->
      <FilterBar 
        v-model="selectedGenre" 
        :options="allGenres"
      />

      <!-- Games Grid -->
      <div class="grid grid-3">
        <GameCard v-for="game in filteredGames" :key="game._path" :game="game" />
      </div>

      <div v-if="!filteredGames?.length" class="empty-state">
        <p>No games found for this filter. Try another category!</p>
        <button class="btn btn-secondary" @click="selectedGenre = 'all'">Clear Filter</button>
      </div>
    </div>
  </div>
</template>

<script setup>
useSeoMeta({
  title: 'Games - GameQuest',
  description: 'Browse our collection of game profiles with reviews, ratings, and detailed information.',
  ogTitle: 'Games - GameQuest',
  ogDescription: 'Browse our collection of game profiles with reviews, ratings, and detailed information.'
})

const selectedGenre = ref('all')

const { data: games } = await useAsyncData('games', () =>
  queryContent('games').sort({ rating: -1 }).find()
)

// Extract all unique genres from games
const allGenres = computed(() => {
  if (!games.value) return []
  const genres = new Set()
  games.value.forEach(game => {
    if (game.genres) {
      game.genres.forEach(g => genres.add(g))
    }
  })
  return Array.from(genres).sort()
})

// Filter games by selected genre
const filteredGames = computed(() => {
  if (!games.value) return []
  if (selectedGenre.value === 'all') return games.value
  return games.value.filter(game => 
    game.genres?.includes(selectedGenre.value)
  )
})
</script>

<style scoped>
.games-page {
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
