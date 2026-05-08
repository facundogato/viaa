<script setup>
import { ref } from 'vue'

const origen = ref('')
const destino = ref('')
const fecha = ref('')

function buscar() {
  const data = {
    origen: origen.value,
    destino: destino.value,
    fecha: fecha.value
  }

  sessionStorage.setItem('busqueda', JSON.stringify(data))

  alert('Viaje buscado correctamente 🔥')
}
</script>

<template>
  <div class="card">
    <h1>Buscar viaje</h1>

    <div class="inputs">
      <input v-model="origen" placeholder="Origen">
      <input v-model="destino" placeholder="Destino">
      <input type="date" v-model="fecha">
    </div>

    <button @click="buscar">Buscar pasajes</button>
  </div>
</template>
<style scoped>
.card {
  background: #111827;
  max-width: 700px;
  margin: auto;
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0 0 30px rgba(0,0,0,0.4);
}

h1 {
  margin-bottom: 30px;
  font-size: 36px;
}

.inputs {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

input {
  padding: 16px;
  border-radius: 12px;
  border: 1px solid #334155;
  background: #1e293b;
  color: white;
  font-size: 16px;
}

button {
  margin-top: 25px;
  width: 100%;
  padding: 16px;
  border: none;
  border-radius: 12px;
  background: #2563eb;
  color: white;
  font-size: 16px;
  cursor: pointer;
  transition: 0.2s;
}

button:hover {
  background: #1d4ed8;
  transform: scale(1.02);
}
</style>