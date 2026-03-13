<script setup>
const route = useRoute()
const id = route.params.id
const type = route.query.type || 'ale'

const { data: beer, pending, error } = await useFetch(`https://api.sampleapis.com/beers/${type}/${id}`)

const goBack = () => {
  // Code généré par une IA
  useRouter().back()
}
</script>

<template>
  <div class="beer-detail">
    <button @click="goBack" class="btn btn-outline mb-2">← Retour</button>
    
    <div v-if="pending" class="loading">Chargement...</div>
    <div v-else-if="error || !beer" class="error">Bière non trouvée.</div>
    <div v-else class="card detail-card">
      <div class="detail-grid">
        <div class="image-section">
          <img :src="beer.image" :alt="beer.name" />
        </div>
        <div class="info-section">
          <h1>{{ beer.name }}</h1>
          <p class="price-large">{{ beer.price }}</p>
          <div class="rating-badge">
            ⭐️ {{ beer.rating?.average?.toFixed(1) || 'N/A' }} 
            <span>({{ beer.rating?.reviews || 0 }} avis)</span>
          </div>
          <div class="meta">
            <p><strong>Type:</strong> {{ type.toUpperCase() }}</p>
          </div>
          <p class="description">
            Cette bière exceptionnelle fait partie de notre sélection de {{ type }}. 
            Profitez de ses saveurs uniques et de sa qualité artisanale.
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.beer-detail {
  padding: 2rem 0;
}

.mb-2 {
  margin-bottom: 2rem;
}

.detail-card {
  padding: 3rem;
}

.detail-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
}

@media (max-width: 768px) {
  .detail-grid {
    grid-template-columns: 1fr;
  }
}

.image-section {
  background: white;
  border-radius: 12px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 2rem;
  height: 400px;
}

.image-section img {
  max-height: 100%;
  object-fit: contain;
}

.price-large {
  font-size: 2.5rem;
  color: var(--primary);
  font-weight: bold;
  margin: 1rem 0;
}

.rating-badge {
  font-size: 1.2rem;
  margin-bottom: 2rem;
}

.rating-badge span {
  color: var(--text-muted);
  font-size: 1rem;
}

.meta {
  margin-bottom: 2rem;
  padding: 1rem;
  background: var(--glass);
  border-radius: 8px;
}

.description {
  color: var(--text-muted);
  font-size: 1.1rem;
  line-height: 1.8;
}
</style>
