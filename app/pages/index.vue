<script setup>
const getTitle = () => {
  return "Bienvenue sur Beer Explorer"
}
</script>

<template>
  <div class="hero">
    <h1>{{ getTitle() }}</h1>
    <p>Découvrez les meilleures bières IPA et Stout du monde.</p>
    
    <div class="selection-grid">
      <NuxtLink to="/bieres-serveur?type=ale" class="card selection-card">
        <div class="icon">🍺</div>
        <h3>Ale (IPA)</h3>
        <p>Les classiques amères et fruitées.</p>
      </NuxtLink>
      
      <NuxtLink to="/bieres-serveur?type=stouts" class="card selection-card">
        <div class="icon">🍻</div>
        <h3>Stouts</h3>
        <p>Noires, puissantes et savoureuses.</p>
      </NuxtLink>
    </div>
  </div>
</template>

<style scoped>
.hero {
  text-align: center;
  padding: 4rem 0;
}

.selection-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin-top: 3rem;
}

.selection-card {
  text-decoration: none;
  cursor: pointer;
}

.icon {
  font-size: 4rem;
  margin-bottom: 1rem;
}

.selection-card h3 {
  margin-bottom: 1rem;
}

.selection-card p {
  color: var(--text-muted);
}
</style>
