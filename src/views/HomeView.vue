<script setup>
import { ref, onMounted } from 'vue'
import { useCarritoStore } from '@/stores/carrito'
import { getProductos } from '@/services/productoService'

// Inicializamos el store y la variable de productos
const carrito = useCarritoStore()
const productos = ref([])

// Traemos los productos de Laravel
const cargarProductos = async () => {
  try {
    const res = await getProductos()
    productos.value = res.data
  } catch (error) {
    console.error('Error al cargar el catálogo:', error)
  }
}

// Se ejecuta al abrir la página
onMounted(() => {
  cargarProductos()
})
</script>

<template>
  <div class="home-container">
    <header class="hero-section">
      <h1>Bienvenido a la Tienda SPA</h1>
      <p>Explora nuestros productos más recientes y añádelos a tu carrito.</p>
    </header>

    <section class="products-section">
      <h2>Últimos Productos Agregados</h2>

      <div class="products-grid">
        <div class="product-card" v-for="producto in productos" :key="producto.id">
          
          <div class="product-image">📱</div>
          
          <div class="product-details">
            <h3 class="product-title">{{ producto.nombre }}</h3>
            <p class="product-price">${{ producto.precio }}</p>
          </div>

          <div class="product-actions">
            <router-link :to="`/catalogo/${producto.id}`" class="btn-detalle">
              Ver Detalle
            </router-link>

            <button 
              @click="carrito.agregar(producto)" 
              :class="['btn-carrito', carrito.cantidadDeProducto(producto.id) > 0 ? 'btn-en-carrito' : '']"
            >
              <template v-if="carrito.cantidadDeProducto(producto.id) > 0">
                🛒 En carrito ({{ carrito.cantidadDeProducto(producto.id) }})
              </template>
              <template v-else>
                Agregar al carrito
              </template>
            </button>
          </div>
          
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
/* Contenedor principal */
.home-container {
  padding: 2rem 0;
  animation: fadeIn 0.5s ease-in-out;
}

/* Sección del título */
.hero-section {
  text-align: center;
  margin-bottom: 3rem;
}

.hero-section h1 {
  font-size: 2.5rem;
  color: #2c3e50;
  margin-bottom: 0.5rem;
}

.hero-section p {
  color: #6c757d;
  font-size: 1.1rem;
}

.products-section h2 {
  text-align: center;
  margin-bottom: 2rem;
  color: #343a40;
}

/* Cuadrícula de productos (Grid) */
.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 25px;
  padding: 0 1rem;
}

/* Diseño de la Tarjeta */
.product-card {
  background: white;
  border: 1px solid #e9ecef;
  border-radius: 12px;
  padding: 1.5rem;
  text-align: center;
  transition: transform 0.2s, box-shadow 0.2s;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.08);
}

.product-image {
  font-size: 4rem;
  margin-bottom: 1rem;
  background-color: #f8f9fa;
  border-radius: 8px;
  padding: 20px 0;
}

.product-title {
  font-size: 1.25rem;
  color: #212529;
  margin: 0 0 0.5rem 0;
}

.product-price {
  font-size: 1.5rem;
  font-weight: bold;
  color: #42b983;
  margin: 0 0 1.5rem 0;
}

/* Contenedor de los botones */
.product-actions {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

/* Botón secundario (Ver Detalle) */
.btn-detalle {
  display: inline-block;
  text-decoration: none;
  color: #495057;
  border: 1px solid #ced4da;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  font-size: 0.95rem;
  transition: background-color 0.2s, color 0.2s;
}

.btn-detalle:hover {
  background-color: #e9ecef;
  color: #212529;
}

/* Botón principal (Agregar al carrito) */
.btn-carrito {
  background-color: #0d6efd;
  color: white;
  border: none;
  padding: 0.7rem 1rem;
  border-radius: 6px;
  font-size: 1rem;
  cursor: pointer;
  font-weight: 600;
  transition: background-color 0.2s, transform 0.1s;
}

.btn-carrito:hover {
  background-color: #0b5ed7;
}

.btn-carrito:active {
  transform: scale(0.98);
}

/* Color alternativo cuando el producto ya está en el carrito */
.btn-en-carrito {
  background-color: #198754;
}

.btn-en-carrito:hover {
  background-color: #157347;
}

/* Animación de entrada suave */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>