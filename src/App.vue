<script setup>
import { ref } from 'vue'
import { RouterLink, RouterView } from 'vue-router'
import HelloWorld from './components/HelloWorld.vue'
import AppHeader from './components/AppHeader.vue'
import TarjetaConImagen from './components/TarjetaConImagen.vue'
import TablaDeDatos from './components/TablaDeDatos.vue'
import AppFooter from './components/AppFooter.vue'

const urlImagen1 = ref('https://picsum.photos/500/200')
const urlImagen2 = ref('https://picsum.photos/500/200?t=123456789')

const rotarImagenes = () => {
  const time = new Date().getTime()
  urlImagen1.value = `https://picsum.photos/500/200?t=${time}`
  urlImagen2.value = `https://picsum.photos/500/200?t=${time + 1}`
} 
</script>

<template>
  <AppHeader />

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
    </div>
    
  </main>

  <AppFooter />
</template>


