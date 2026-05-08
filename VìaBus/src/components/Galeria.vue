<script setup>
import terminal1 from '../assets/terminal1.jpg'
import terminal2 from '../assets/terminal2.jpg'
import terminal3 from '../assets/terminal3.jpg'
import terminal4 from '../assets/terminal4.jpg'
</script>

<template>
  <div class="galeria">

    <h1>Terminal de Melo</h1>

    <div class="imagenes">

      <img :src="terminal1" />

      <img :src="terminal2" />

      <img :src="terminal3" />

    </div>

  </div>
</template>

<style scoped>
.galeria {
  color: white;

  padding: 40px;
}

.imagenes {
  margin-top: 20px;

  display: grid;

  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));

  gap: 20px;
}

img {
  width: 100%;

  height: 250px;

  object-fit: cover;

  border-radius: 20px;
}
</style>
