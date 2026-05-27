<template>
  <div id="app">
    <nav class="navbar">
      <div class="nav-brand">📱 Tienda SPA</div>
      <div class="nav-links">
        <router-link to="/">Inicio</router-link>
        <router-link to="/catalogo">Catálogo</router-link>
        <router-link to="/admin">Admin</router-link>
      </div>
      <div class="nav-cart">
        <CartIcon /> 
      </div>
    </nav>

    <main class="main-content">
      <router-view />
    </main>
  </div>
</template>

<script setup>
import CartIcon from '@/components/CartIcon.vue'
</script>

<style>
/* Estilos globales para la barra de navegación */
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #f8f9fa;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #ffffff;
  padding: 15px 30px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  margin-bottom: 30px;
}

.nav-brand {
  font-size: 1.5rem;
  font-weight: bold;
  color: #333;
}

.nav-links {
  display: flex;
  gap: 20px;
}

.navbar a {
  text-decoration: none;
  color: #555;
  font-weight: 500;
  transition: color 0.3s ease;
}

.navbar a:hover, .navbar a.router-link-active {
  color: #42b983; /* Color verde estilo Vue */
}

.nav-cart {
  display: flex;
  align-items: center;
}

.main-content {
  max-width: 1000px;
  margin: 0 auto;
  padding: 0 20px;
}
</style>