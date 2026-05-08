<script setup>
import { ref, onMounted } from 'vue'

const asientos = ref([])
const ocupados = ref([])

onMounted(() => {
  ocupados.value = JSON.parse(localStorage.getItem("asientos_ocupados")) || []

  for (let i = 1; i <= 40; i++) {
    asientos.value.push({
      num: i,
      ocupado: ocupados.value.includes(i),
      seleccionado: false
    })
  }
})

function toggle(asiento) {
  if (!asiento.ocupado) {
    asiento.seleccionado = !asiento.seleccionado
  }
}

function confirmar() {
  const seleccionados = asientos.value
    .filter(a => a.seleccionado)
    .map(a => a.num)

  if (seleccionados.length === 0) {
    alert('Elegí asientos 😐')
    return
  }

  ocupados.value = [...ocupados.value, ...seleccionados]

  localStorage.setItem(
    'asientos_ocupados',
    JSON.stringify(ocupados.value)
  )

  alert('Reserva realizada 🔥')
}
</script>
<template>
  <div class="contenedor">
    <h1>Elegí tus asientos</h1>

    <div class="grid">
      <button
        v-for="a in asientos"
        :key="a.num"
        :disabled="a.ocupado"
        :class="{
          ocupado: a.ocupado,
          seleccionado: a.seleccionado
        }"
        @click="toggle(a)"
      >
        {{ a.num }}
      </button>
    </div>

    <button class="confirmar" @click="confirmar">
      Confirmar reserva
    </button>
  </div>
</template>
<style scoped>
.contenedor {
  background: #111827;
  padding: 40px;
  border-radius: 20px;
  max-width: 800px;
  margin: auto;
}

h1 {
  margin-bottom: 30px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  gap: 12px;
}

.grid button {
  height: 55px;
  border: none;
  border-radius: 12px;
  background: #1e293b;
  color: white;
  font-weight: bold;
  cursor: pointer;
  transition: 0.2s;
}

.grid button:hover {
  transform: scale(1.05);
}

.ocupado {
  background: #dc2626 !important;
  cursor: not-allowed !important;
}

.seleccionado {
  background: #16a34a !important;
}

.confirmar {
  margin-top: 30px;
  width: 100%;
  padding: 16px;
  border: none;
  border-radius: 12px;
  background: #2563eb;
  color: white;
  font-size: 16px;
  cursor: pointer;
}
</style>