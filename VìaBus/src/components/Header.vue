<script setup>
import { ref } from 'vue'

import { useRouter } from 'vue-router'

const router = useRouter()

const menuAbierto = ref(false)

function navegar(ruta) {
  router.push(ruta)

  menuAbierto.value = false
}
</script>

<template>

  <header class="header">

    <button
      class="menu-btn"
      @click="menuAbierto = !menuAbierto"
    >
      ☰
    </button>

    <div class="logo">
      <img
        src="../assets/logo.png"
        alt="logo"
      >
    </div>

    <div class="auth">

      <button @click="router.push('/auth')">
        Login
      </button>

      <button @click="router.push('/auth')">
        Registro
      </button>

    </div>

  </header>

  <transition name="slide">

    <aside
      v-if="menuAbierto"
      class="sidebar"
    >

      <h2>🚌 ViaBus</h2>

      <button @click="navegar('/')">
        Inicio
      </button>

      <button @click="navegar('/')">
        Viajes
      </button>

      <button @click="navegar('/')">
        Servicios
      </button>

      <button @click="navegar('/')">
        Terminal
      </button>

      <button @click="navegar('/auth')">
        Cuenta
      </button>

    </aside>

  </transition>

</template>

<style scoped>
.header {
  background: rgba(15, 23, 42, 0.95);

  backdrop-filter: blur(10px);

  padding: 15px 30px;

  display: flex;
  justify-content: space-between;
  align-items: center;

  position: sticky;
  top: 0;

  z-index: 999;
}

.menu-btn {
  background: transparent;

  border: none;

  color: white;

  font-size: 28px;

  cursor: pointer;
}

.logo img {
  width: 70px;
}

.auth {
  display: flex;
  gap: 10px;
}

.auth button {
  padding: 10px 16px;

  border: none;

  border-radius: 10px;

  background: #2563eb;

  color: white;

  cursor: pointer;
}

.sidebar {
  position: fixed;

  top: 0;
  left: 0;

  width: 280px;
  height: 100vh;

  background: #111827;

  padding: 40px 25px;

  z-index: 1000;

  box-shadow: 10px 0 40px rgba(0,0,0,0.4);
}

.sidebar h2 {
  color: white;

  margin-bottom: 30px;
}

.sidebar button {
  width: 100%;

  padding: 15px;

  margin-bottom: 15px;

  border: none;

  border-radius: 12px;

  background: #1e293b;

  color: white;

  text-align: left;

  cursor: pointer;

  transition: 0.3s;
}

.sidebar button:hover {
  background: #2563eb;
}

.slide-enter-active,
.slide-leave-active {
  transition: 0.3s;
}

.slide-enter-from,
.slide-leave-to {
  transform: translateX(-100%);
}
</style>