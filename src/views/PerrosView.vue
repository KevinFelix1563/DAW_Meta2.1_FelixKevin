<template>
  <div class="text-center mt-5">
    <v-img :src="imgUrl" height="300" class="mb-4"></v-img>
    <v-btn color="primary" @click="cambiarPerro" class="mx-2">Cambiar Perrito</v-btn>

    <RouterLink to="/">
      <v-btn color="secondary" variant="outlined" class="mx-2">Regresar al Inicio</v-btn>
    </RouterLink>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { RouterLink } from 'vue-router'

const imgUrl = ref('')

const cambiarPerro = async () => {
  const response = await fetch('https://dog.ceo/api/breeds/image/random')
  const data = await response.json()
  imgUrl.value = data.message
}

onMounted(() => {
  cambiarPerro()
})
</script>
