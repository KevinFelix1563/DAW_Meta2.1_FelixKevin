<template>
  <main class="container my-5">
    <div class="row g-2">
      <div class="col-md-6">
        <TarjetaConImagen titulo="Carta 1" :imagenSrc="urlImagen1" />
      </div>
      <div class="col-md-6">
        <TarjetaConImagen titulo="Carta 2" :imagenSrc="urlImagen2" />
      </div>
    </div>

    <TablaDeDatos />

    <div class="row mt-4 mb-5">
      <div class="col-12 text-center">
        <button type="button" class="btn btn-success px-5 py-2 fw-bold" @click="rotarImagenes">
          Cambiar imágenes
        </button>
      </div>

      <div class="col-12 text-center mt-3">
        <RouterLink to="/perros" class="btn btn-info px-5 py-2 fw-bold text-white">
          Ir a ver Perritos
        </RouterLink>
      </div>
    </div>
  </main>
</template>

<script setup>
import { ref } from 'vue'
import { RouterLink } from 'vue-router'
import TarjetaConImagen from '../components/TarjetaConImagen.vue'
import TablaDeDatos from '../components/TablaDeDatos.vue'

// Imagenes iniciales por defecto
const urlImagen1 = ref('https://picsum.photos/500/200')
const urlImagen2 = ref('https://picsum.photos/500/200?random=1')

// Nueva funcion asíncrona usando fetch
const rotarImagenes = async () => {
  try {
    // Petición al endpoint de la API
    const response = await fetch('https://picsum.photos/v2/list?page=1&limit=50')
    const data = await response.json()

    // Obtener dos indices aleatorios diferentes
    let index1 = Math.floor(Math.random() * data.length)
    let index2
    do {
      index2 = Math.floor(Math.random() * data.length)
    } while (index1 === index2)

    // Actualizar las variables reactivas construyendo la nueva URL con el ID
    urlImagen1.value = `https://picsum.photos/id/${data[index1].id}/500/200`
    urlImagen2.value = `https://picsum.photos/id/${data[index2].id}/500/200`
  } catch (error) {
    console.error('Hubo un error al obtener las imágenes de la API: ', error)
  }
}
</script>
