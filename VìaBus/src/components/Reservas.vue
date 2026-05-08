<script setup>
import { ref, onMounted } from 'vue'

const reservas = ref([])

onMounted(() => {
  reservas.value = JSON.parse(localStorage.getItem('reservas')) || []
})

function cancelar(i) {
  reservas.value.splice(i, 1)

  localStorage.setItem(
    'reservas',
    JSON.stringify(reservas.value)
  )
}
</script>
<template>
  <div>
    <h1 class="titulo">Mis reservas</h1>

    <div class="card" v-for="(r, i) in reservas" :key="i">
      <div>
        <h2>{{ r.origen }} → {{ r.destino }}</h2>
        <p>📅 {{ r.fecha }}</p>
        <p>💺 {{ r.asientos.join(', ') }}</p>
      </div>

      <button @click="cancelar(i)">
        Cancelar
      </button>
    </div>
  </div>
</template>
<style scoped>
.titulo {
  margin-bottom: 25px;
}

.card {
  background: #111827;
  border-radius: 18px;
  padding: 25px;
  margin-bottom: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.card h2 {
  margin-bottom: 10px;
}

.card p {
  color: #cbd5e1;
}

.card button {
  padding: 12px 18px;
  border: none;
  border-radius: 10px;
  background: #dc2626;
  color: white;
  cursor: pointer;
}
</style>
