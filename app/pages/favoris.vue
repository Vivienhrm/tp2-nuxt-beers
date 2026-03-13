<script setup>
const favorites = ref([])

const loadFavorites = () => {
  const data = localStorage.getItem('beer-favorites')
  if (data) {
    favorites.value = JSON.parse(data)
  }
}

const refreshFavorites = () => {
  loadFavorites()
}

onMounted(() => {
  loadFavorites()
  // Synchronise si l'utilisateur change les favoris dans un autre onglet
  window.addEventListener('storage', loadFavorites)
})

onUnmounted(() => {
  window.removeEventListener('storage', loadFavorites)
})
</script>

<template>
  <div>
    <div class="page-header">
      <h1>Mes Bières Favorites ❤️</h1>
      <p v-if="favorites.length">Vous avez {{ favorites.length }} bières en favoris.</p>
    </div>

    <div v-if="favorites.length === 0" class="empty-state">
      <div class="icon">📭</div>
      <h3>Aucun favori pour le moment</h3>
      <p>Explorez notre catalogue et ajoutez des bières à vos favoris !</p>
      <NuxtLink to="/" class="btn btn-primary mt-2">Découvrir les bières</NuxtLink>
    </div>

    <div v-else>
      <div class="grid">
        <!-- On utilise bieres-serveur par défaut pour les détails dans les favoris -->
        <BeerCard 
          v-for="beer in favorites" 
          :key="beer.id" 
          :beer="beer" 
          basePath="/bieres-serveur"
          @click="refreshFavorites"
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
.page-header {
  margin-bottom: 2rem;
}

.empty-state {
  text-align: center;
  padding: 5rem 0;
}

.empty-state .icon {
  font-size: 5rem;
  margin-bottom: 1rem;
}

.empty-state h3 {
  margin-bottom: 1rem;
}

.empty-state p {
  color: var(--text-muted);
}

.mt-2 {
  margin-top: 2rem;
}
</style>
