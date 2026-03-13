<script setup>
const route = useRoute()
const router = useRouter()

const type = computed(() => route.query.type || 'ale')
const maxPrice = computed(() => parseFloat(route.query.pricemax) || Infinity)
const page = computed(() => parseInt(route.query.page) || 1)
const perPage = 12

const allBeers = ref([])
const pending = ref(true)
const error = ref(null)

const getBeers = async () => {
  // Code généré par une IA
  pending.value = true
  try {
    allBeers.value = await $fetch(`https://api.sampleapis.com/beers/${type.value}`)
  } catch (e) {
    error.value = e
  } finally {
    pending.value = false
  }
}

const filteredBeers = computed(() => {
  return allBeers.value.filter(beer => {
    if (!beer.price) return true
    const priceValue = parseFloat(beer.price.replace(/[^\d.]/g, ''))
    return isNaN(priceValue) || priceValue <= maxPrice.value
  })
})

const paginatedBeers = computed(() => {
  const start = (page.value - 1) * perPage
  return filteredBeers.value.slice(start, start + perPage)
})

const totalPages = computed(() => Math.ceil(filteredBeers.value.length / perPage))

const updatePriceFilter = (e) => {
  // Code généré par une IA
  router.push({ query: { ...route.query, pricemax: e.target.value, page: 1 } })
}

const goToPage = (p) => {
  // Code généré par une IA
  router.push({ query: { ...route.query, page: p } })
}

onMounted(() => {
  // Code généré par une IA
  getBeers()
})

watch(() => route.query.type, getBeers)
</script>

<template>
  <div>
    <div class="page-header">
      <h1>Bières {{ type.toUpperCase() }} (Client)</h1>
      <div class="filters">
        <div class="filter-group">
          <label>Prix Max ($):</label>
          <input 
            type="number" 
            :value="route.query.pricemax" 
            @input="updatePriceFilter"
            placeholder="Ex: 15"
          />
        </div>
      </div>
    </div>

    <div v-if="pending" class="loading">Chargement (Client)...</div>
    <div v-else-if="error" class="error">Erreur lors de la récupération des données.</div>
    <div v-else>
      <div class="grid">
        <BeerCard 
          v-for="beer in paginatedBeers" 
          :key="beer.id" 
          :beer="beer" 
          basePath="/bieres-client"
        />
      </div>

      <div class="pagination" v-if="totalPages > 1">
        <button 
          v-for="p in totalPages" 
          :key="p" 
          @click="goToPage(p)"
          class="btn"
          :class="p === page ? 'btn-primary' : 'btn-outline'"
        >
          {{ p }}
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.filters {
  display: flex;
  gap: 1rem;
  align-items: center;
}

.filter-group {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.loading, .error {
  text-align: center;
  padding: 3rem;
  font-size: 1.2rem;
}

.pagination {
  display: flex;
  justify-content: center;
  gap: 0.5rem;
  margin-top: 3rem;
  padding-bottom: 3rem;
}
</style>
