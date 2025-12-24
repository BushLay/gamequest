<template>
  <NuxtLink :to="`/games/${game._path?.split('/').pop()}`" class="game-card">
    <div class="card-image">
      <img :src="game.cover || '/images/placeholder-game.jpg'" :alt="game.title" />
      <div class="card-overlay">
        <span class="rating" v-if="game.rating">
          ⭐ {{ game.rating }}
        </span>
      </div>
    </div>
    <div class="card-content">
      <h3 class="card-title">{{ game.title }}</h3>
      <p class="card-description">{{ game.description }}</p>
      <div class="card-meta">
        <span class="developer">{{ game.developer }}</span>
        <div class="genres" v-if="game.genres">
          <span class="badge badge-primary" v-for="genre in game.genres?.slice(0, 2)" :key="genre">
            {{ genre }}
          </span>
        </div>
      </div>
    </div>
  </NuxtLink>
</template>

<script setup>
defineProps({
  game: {
    type: Object,
    required: true
  }
})
</script>

<style scoped>
.game-card {
  display: block;
  background: var(--color-surface);
  border-radius: var(--radius-xl);
  overflow: hidden;
  border: 1px solid var(--color-border);
  transition: all var(--transition-base);
  text-decoration: none;
}

.game-card:hover {
  transform: translateY(-8px);
  box-shadow: var(--shadow-xl), var(--shadow-glow);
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

.game-card:hover .card-image img {
  transform: scale(1.05);
}

.card-overlay {
  position: absolute;
  top: var(--space-3);
  right: var(--space-3);
}

.rating {
  background: rgba(0, 0, 0, 0.7);
  backdrop-filter: blur(8px);
  padding: var(--space-1) var(--space-3);
  border-radius: var(--radius-full);
  font-size: var(--text-sm);
  font-weight: 600;
  color: var(--color-accent);
}

.card-content {
  padding: var(--space-6);
}

.card-title {
  font-size: var(--text-xl);
  font-weight: 700;
  margin-bottom: var(--space-2);
  color: var(--color-text-primary);
}

.card-description {
  font-size: var(--text-sm);
  color: var(--color-text-muted);
  margin-bottom: var(--space-4);
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.card-meta {
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
}

.developer {
  font-size: var(--text-sm);
  color: var(--color-text-secondary);
}

.genres {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-2);
}
</style>
