<script setup>
import { ref } from 'vue'

import Servicios from './Servicios.vue'
import Informacion from './Informacion.vue'
import Galeria from './Galeria.vue'

const pestaña = ref('servicios')
</script>

<template>
  <div class="tabs-container">

    <div class="tabs">
      <button @click="pestaña = 'servicios'">
        Servicios
      </button>

      <button @click="pestaña = 'info'">
        Información
      </button>

      <button @click="pestaña = 'galeria'">
        Terminal
      </button>
    </div>

    <Servicios v-if="pestaña === 'servicios'" />

    <Informacion v-if="pestaña === 'info'" />

    <Galeria v-if="pestaña === 'galeria'" />

  </div>
</template>

<style scoped>
.tabs-container {
  padding: 40px;
}

.tabs {
  display: flex;
  gap: 15px;
  margin-bottom: 25px;
}

.tabs button {
  padding: 12px 18px;

  border: none;

  border-radius: 12px;

  background: #1e293b;

  color: white;

  cursor: pointer;
}
</style>