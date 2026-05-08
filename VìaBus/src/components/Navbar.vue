<script setup>
import { ref, onMounted } from 'vue'

const hora = ref('')

function actualizarHora() {
  hora.value = new Date().toLocaleTimeString()
}

onMounted(() => {
  actualizarHora()
  setInterval(actualizarHora, 1000)
})
</script>

<template>
  <header class="navbar">
    <div>
      <h1>🚌 ViaBus</h1>
      <p>Terminal de Melo - Cerro Largo</p>
    </div>

    <h2>{{ hora }}</h2>
  </header>
</template>

<style scoped>
.navbar {
  background: #111827;
  color: white;

  padding: 20px 40px;

  display: flex;
  justify-content: space-between;
  align-items: center;
}

p {
  color: #94a3b8;
}
</style>
