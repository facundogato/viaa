<script setup>
import { ref } from 'vue'

const email = ref('')
const password = ref('')

function login() {
  const usuarios = [
    {
      email: 'admin@viabus.com',
      password: '1234',
      nombre: 'Administrador'
    }
  ]

  const existe = usuarios.find(
    u => u.email === email.value && u.password === password.value
  )

  if (!existe) {
    alert('Datos incorrectos')
    return
  }

  localStorage.setItem('usuario', JSON.stringify(existe))

  alert(`Bienvenido ${existe.nombre} 🔥`)
}
</script>
<template>
  <div class="login-box">
    <div class="login-card">
      <h1>🚌 ViaBus</h1>
      <p>Terminal de Melo - Cerro Largo</p>

      <input
        v-model="email"
        type="email"
        placeholder="Correo"
      >

      <input
        v-model="password"
        type="password"
        placeholder="Contraseña"
      >

      <button @click="login">
        Ingresar
      </button>
    </div>
  </div>
</template>
<style scoped>
.login-box {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.login-card {
  width: 400px;
  background: #111827;
  padding: 40px;
  border-radius: 22px;
  box-shadow: 0 0 40px rgba(0,0,0,0.5);
}

.login-card h1 {
  font-size: 40px;
  margin-bottom: 10px;
}

.login-card p {
  color: #94a3b8;
  margin-bottom: 30px;
}

.login-card input {
  width: 100%;
  margin-bottom: 15px;
  padding: 16px;
  border-radius: 12px;
  border: 1px solid #334155;
  background: #1e293b;
  color: white;
}

.login-card button {
  width: 100%;
  padding: 15px;
  border: none;
  border-radius: 12px;
  background: #2563eb;
  color: white;
  font-size: 16px;
  cursor: pointer;
}
</style>
