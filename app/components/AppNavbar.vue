<template>
  <nav class="navbar">
    <div class="logo">
      <NuxtLink to="/">🍺 Beer Explorer</NuxtLink>
    </div>
    <div class="nav-links">
      <NuxtLink to="/bieres-client">Client Side</NuxtLink>
      <NuxtLink to="/bieres-serveur">Server Side</NuxtLink>
      <NuxtLink to="/favoris">Favoris</NuxtLink>
    </div>
  </nav>
</template>

<style scoped>
.logo a {
  font-size: 1.5rem;
  font-weight: bold;
  color: var(--primary);
  text-decoration: none;
}
</style>
