<template>
  <div class="card mx-auto" style="height: 400px; width: 400px; overflow: hidden;">
    <img :src="imagenSrc" class="card-img-top h-50" style="object-fit: cover;" alt="Imagen Aleatoria">
    
    <div class="card-body overflow-auto">
      <h5 class="card-title fw-bold">{{ titulo }}</h5>
      <p class="card-text">
        Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nunc facilisis quis ex
        vel accumsan. Quisque fringilla maximus maximus. Integer non pellentesque risus, sit
        amet dignissim tellus.
      </p>
    </div>
  </div>
</template>

<script setup>

defineProps({
  titulo: String,
  imagenSrc: String
})
</script>