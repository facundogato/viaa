<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const login = ref(true)
</script>

<template>

  <div class="auth-page">
    <button
  class="volver"
  @click="router.push('/')"
>
  ← Volver al inicio
</button>

    <div class="card">

      <div class="switch">

        <button @click="login = true">
          Login
        </button>

        <button @click="login = false">
          Registro
        </button>

      </div>

      <div v-if="login">

        <h1>Iniciar sesión</h1>

        <input type="email" placeholder="Correo">

        <input type="password" placeholder="Contraseña">

        <button class="main-btn">
          Entrar
        </button>

      </div>

      <div v-else>

        <h1>Crear cuenta</h1>

        <input type="text" placeholder="Nombre">

        <input type="email" placeholder="Correo">

        <input type="password" placeholder="Contraseña">

        <button class="main-btn">
          Registrarse
        </button>

      </div>

    </div>

  </div>

</template>

<style scoped>
.auth-page {
  min-height: 100vh;

  display: flex;
  justify-content: center;
  align-items: center;

  background: linear-gradient(
    to bottom,
    #0f172a,
    #111827
  );
}

.card {
  width: 420px;

  background: #111827;

  padding: 40px;

  border-radius: 25px;
}

.switch {
  display: flex;

  gap: 10px;

  margin-bottom: 25px;
}

.switch button {
  flex: 1;

  padding: 12px;

  border: none;

  border-radius: 10px;

  background: #1e293b;

  color: white;

  cursor: pointer;
}

h1 {
  color: white;

  margin-bottom: 25px;
}

input {
  width: 100%;

  padding: 15px;

  margin-bottom: 15px;

  border: none;

  border-radius: 10px;

  background: #1e293b;

  color: white;
}

.main-btn {
  width: 100%;

  padding: 15px;

  border: none;

  border-radius: 10px;

  background: #2563eb;

  color: white;

  cursor: pointer;
}
</style>

.volver {
  position: absolute;

  top: 30px;
  left: 30px;

  padding: 12px 18px;

  border: none;

  border-radius: 12px;

  background: #1e293b;

  color: white;

  cursor: pointer;
}
