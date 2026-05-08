<script setup>
import { ref, onMounted } from 'vue'

import terminal1 from '../assets/terminal1.jpg'
import terminal2 from '../assets/terminal2.jpg'

const imagenes = [
  terminal1,
  terminal2
]

const actual = ref(0)

onMounted(() => {
  setInterval(() => {

    actual.value++

    if(actual.value >= imagenes.length) {
      actual.value = 0
    }

  }, 4000)
})
</script>

<template>
  <section class="hero">

    <img
      :src="imagenes[actual]"
      class="hero-img"
    >

  </section>
</template>

<style scoped>
.hero {
  width: 100%;

  height: 350px;

  overflow: hidden;
}

.hero-img {
  width: 100%;
  height: 100%;

  object-fit: cover;

  transition: 0.5s;
}
</style>