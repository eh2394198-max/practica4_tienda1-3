<template>
  <router-link to="/carrito" style="text-decoration: none; color: inherit;">
    <span class="cart-icon" style="font-size: 1.5rem; position: relative;">
      🛒
      <span 
        v-if="carrito.totalItems > 0" 
        class="badge" 
        style="background: red; color: white; border-radius: 50%; padding: 0.2em 0.6em; font-size: 0.8rem; position: absolute; top: -10px; right: -15px;"
      >
        {{ carrito.totalItems }}
      </span>
    </span>
  </router-link>
</template>

<script setup>
import { useCarritoStore } from '@/stores/carrito'

// Instanciamos el store para poder usar carrito.totalItems en el template
const carrito = useCarritoStore()
</script>