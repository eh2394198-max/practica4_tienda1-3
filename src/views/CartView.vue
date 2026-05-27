<template>
  <div class="container mt-4">
    <h2>Tu Carrito de Compras</h2>
    
    <div v-if="carrito.items.length === 0" class="alert alert-info">
      Tu carrito está vacío. ¡Ve al catálogo a buscar algo!
    </div>

    <div v-else>
      <table class="table">
        <thead>
          <tr>
            <th>Producto</th>
            <th>Precio Unitario</th>
            <th>Cantidad</th>
            <th>Subtotal</th>
            <th>Acciones</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="item in carrito.items" :key="item.id">
            <td>{{ item.nombre }}</td>
            <td>${{ item.precio }}</td>
            <td>
              <button @click="carrito.cambiarCantidad(item.id, item.cantidad - 1)" class="btn btn-sm btn-secondary">-</button>
              <span class="mx-2">{{ item.cantidad }}</span>
              <button @click="carrito.cambiarCantidad(item.id, item.cantidad + 1)" class="btn btn-sm btn-secondary">+</button>
            </td>
            <td>${{ item.precio * item.cantidad }}</td>
            <td>
              <button @click="carrito.quitar(item.id)" class="btn btn-sm btn-danger">×</button>
            </td>
          </tr>
        </tbody>
      </table>

      <div class="d-flex justify-content-between align-items-center mt-4">
        <h3>Total: ${{ carrito.totalPrecio }}</h3>
        <div>
          <button @click="vaciarCarrito" class="btn btn-outline-danger me-2">Vaciar carrito</button>
          <button @click="finalizarCompra" class="btn btn-success">Finalizar compra</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { useCarritoStore } from '@/stores/carrito'
import axios from 'axios'
import { useRouter } from 'vue-router'

const carrito = useCarritoStore()
const router = useRouter()

const vaciarCarrito = () => {
  if (confirm('¿Estás seguro de que deseas vaciar el carrito?')) {
    carrito.vaciar()
  }
}

const finalizarCompra = async () => {
  try {
    await axios.post('http://localhost:8000/api/pedidos', {
      items: carrito.items
    })
    
    carrito.vaciar()
    router.push('/pedido-exitoso')
    
  } catch (error) {
    console.error('Error al procesar el pedido:', error)
    alert('Ocurrió un problema al enviar tu pedido. Revisa la consola.')
  }
}
</script>