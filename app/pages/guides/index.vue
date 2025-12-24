<template>
  <div class="guides-page">
    <div class="container">
      <header class="page-header">
        <h1>Guides</h1>
        <p>Master your favorite games with our comprehensive guides and walkthroughs.</p>
      </header>

      <!-- Game Filter -->
      <FilterBar 
        v-model="selectedGame" 
        :options="allGames"
      />

      <!-- Difficulty Filter -->
      <div class="filter-bar secondary-filter">
        <div class="filter-label">Difficulty:</div>
        <div class="filter-chips">
          <button 
            class="filter-chip" 
            :class="{ 'is-active': selectedDifficulty === 'all' }"
            @click="selectedDifficulty = 'all'"
          >
            All Levels
          </button>
          <button 
            v-for="diff in difficulties" 
            :key="diff"
            class="filter-chip"
            :class="{ 'is-active': selectedDifficulty === diff, [`difficulty-${diff.toLowerCase()}`]: true }"
            @click="selectedDifficulty = diff"
          >
            {{ diff }}
          </button>
        </div>
      </div>

      <!-- Guides List -->
      <div class="guides-by-game" v-for="(gameGuides, gameName) in groupedFilteredGuides" :key="gameName">
        <h2 class="game-title">{{ gameName }}</h2>
        <div class="guides-list">
          <GuideCard v-for="guide in gameGuides" :key="guide._path" :guide="guide" />
        </div>
      </div>

      <div v-if="Object.keys(groupedFilteredGuides).length === 0" class="empty-state">
        <p>No guides found for this filter combination.</p>
        <button class="btn btn-secondary" @click="clearFilters">Clear Filters</button>
      </div>
    </div>
  </div>
</template>

<script setup>
useSeoMeta({
  title: 'Guides - GameQuest',
  description: 'Browse comprehensive game guides, walkthroughs, and tips for your favorite games.',
  ogTitle: 'Guides - GameQuest',
  ogDescription: 'Browse comprehensive game guides, walkthroughs, and tips for your favorite games.'
})

const selectedGame = ref('all')
const selectedDifficulty = ref('all')
const difficulties = ['Beginner', 'Intermediate', 'Advanced']

const { data: guides } = await useAsyncData('guides', () =>
  queryContent('guides').find()
)

// Extract all unique games from guides
const allGames = computed(() => {
  if (!guides.value) return []
  const games = new Set()
  guides.value.forEach(guide => {
    if (guide.gameTitle) {
      games.add(guide.gameTitle)
    }
  })
  return Array.from(games).sort()
})

// Filter guides by selected game and difficulty
const filteredGuides = computed(() => {
  if (!guides.value) return []
  
  return guides.value.filter(guide => {
    const matchesGame = selectedGame.value === 'all' || guide.gameTitle === selectedGame.value
    const matchesDifficulty = selectedDifficulty.value === 'all' || guide.difficulty === selectedDifficulty.value
    return matchesGame && matchesDifficulty
  })
})

// Group filtered guides by game
const groupedFilteredGuides = computed(() => {
  const groups = {}
  filteredGuides.value.forEach(guide => {
    const gameName = guide.gameTitle || 'General'
    if (!groups[gameName]) {
      groups[gameName] = []
    }
    groups[gameName].push(guide)
  })
  return groups
})

const clearFilters = () => {
  selectedGame.value = 'all'
  selectedDifficulty.value = 'all'
}
</script>

<style scoped>
.guides-page {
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

.secondary-filter {
  display: flex;
  align-items: center;
  gap: var(--space-4);
  margin-bottom: var(--space-8);
  flex-wrap: wrap;
}

.filter-label {
  font-weight: 600;
  color: var(--color-text-secondary);
  font-size: var(--text-sm);
}

.filter-chips {
  display: flex;
  gap: var(--space-2);
  flex-wrap: wrap;
}

.filter-chip {
  padding: var(--space-2) var(--space-4);
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-full);
  color: var(--color-text-secondary);
  font-size: var(--text-sm);
  font-weight: 500;
  cursor: pointer;
  transition: all var(--transition-base);
}

.filter-chip:hover {
  background: var(--color-surface-elevated);
  border-color: var(--color-primary);
  color: var(--color-text-primary);
}

.filter-chip.is-active {
  background: var(--gradient-primary);
  border-color: transparent;
  color: white;
}

.filter-chip.difficulty-beginner.is-active {
  background: var(--color-secondary);
}

.filter-chip.difficulty-intermediate.is-active {
  background: var(--color-accent);
}

.filter-chip.difficulty-advanced.is-active {
  background: var(--color-danger);
}

.guides-by-game {
  margin-bottom: var(--space-12);
}

.game-title {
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

.empty-state {
  text-align: center;
  padding: var(--space-16);
  color: var(--color-text-muted);
}

.empty-state p {
  margin-bottom: var(--space-4);
}
</style>
