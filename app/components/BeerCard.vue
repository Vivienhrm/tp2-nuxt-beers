<script setup>
const props = defineProps({
  beer: Object,
  basePath: String
})

const isFavorite = ref(false)

const checkFavorite = () => {
  // Code généré par une IA
  const favorites = JSON.parse(localStorage.getItem('beer-favorites') || '[]')
  isFavorite.value = favorites.some(f => f.id === props.beer.id)
}

const toggleFavorite = (e) => {
  // Code généré par une IA
  e.preventDefault()
  e.stopPropagation()
  
  const favorites = JSON.parse(localStorage.getItem('beer-favorites') || '[]')
  if (isFavorite.value) {
    const index = favorites.findIndex(f => f.id === props.beer.id)
    if (index > -1) favorites.splice(index, 1)
    isFavorite.value = false
  } else {
    favorites.push(props.beer)
    isFavorite.value = true
  }
  localStorage.setItem('beer-favorites', JSON.stringify(favorites))
}

onMounted(() => {
  // Code généré par une IA
  checkFavorite()
})
</script>

<template>
  <div class="card beer-card">
    <div class="beer-image">
      <img :src="beer.image" :alt="beer.name" loading="lazy" />
      <button @click="toggleFavorite" class="fav-btn" :class="{ active: isFavorite }">
        {{ isFavorite ? '❤️' : '🤍' }}
      </button>
    </div>
    <div class="beer-info">
      <h3>{{ beer.name }}</h3>
      <p class="price">{{ beer.price }}</p>
      <div class="rating">⭐️ {{ beer.rating?.average?.toFixed(1) || 'N/A' }} ({{ beer.rating?.reviews || 0 }})</div>
      <NuxtLink :to="{ path: `${basePath}/${beer.id}`, query: { type: $route.query.type || 'ale' } }" class="btn btn-outline full-width">Détails</NuxtLink>
    </div>
  </div>
</template>

<style scoped>
.beer-card {
  display: flex;
  flex-direction: column;
  height: 100%;
}

.beer-image {
  position: relative;
  height: 200px;
  overflow: hidden;
  border-radius: 8px;
  background: white;
  display: flex;
  justify-content: center;
  align-items: center;
}

.beer-image img {
  max-height: 90%;
  object-fit: contain;
}

.fav-btn {
  position: absolute;
  top: 10px;
  right: 10px;
  background: rgba(0, 0, 0, 0.5);
  border: none;
  border-radius: 50%;
  width: 35px;
  height: 35px;
  cursor: pointer;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 1.2rem;
  transition: all 0.3s ease;
}

.fav-btn:hover {
  background: rgba(0, 0, 0, 0.8);
  transform: scale(1.1);
}

.fav-btn.active {
  background: var(--primary);
}

.beer-info {
  margin-top: 1rem;
  flex-grow: 1;
  display: flex;
  flex-direction: column;
}

.beer-info h3 {
  font-size: 1.1rem;
  line-height: 1.4;
  margin: 0.5rem 0;
  height: 3.2rem;
  overflow: hidden;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  -webkit-box-orient: vertical;
}

.price {
  font-weight: bold;
  font-size: 1.2rem;
  color: var(--primary);
}

.rating {
  font-size: 0.9rem;
  color: var(--text-muted);
  margin-bottom: 1rem;
}

.full-width {
  width: 100%;
  display: block;
  text-align: center;
  margin: 1rem auto 0;
  box-sizing: border-box;
}
</style>
