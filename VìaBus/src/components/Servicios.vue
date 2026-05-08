<template>
  <div class="servicios">

    <h1>Servicios de la terminal</h1>

    <div class="grid">

      <div class="card">
        <h2>☕ Cafetería</h2>
        <p>Comidas y bebidas.</p>
      </div>

      <div class="card">
        <h2>🎟️ Venta de pasajes</h2>
        <p>Compra digital y presencial.</p>
      </div>

      <div class="card">
        <h2>🛄 Equipaje</h2>
        <p>Encomiendas y equipajes.</p>
      </div>

      <div class="card">
        <h2>🚻 Baños</h2>
        <p>Servicios higiénicos.</p>
      </div>

    </div>

  </div>
</template>

<style scoped>
.servicios {
  color: white;
}

.grid {
  margin-top: 20px;

  display: grid;

  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));

  gap: 20px;
}

.card {
  background: #111827;

  padding: 25px;

  border-radius: 20px;
}

.card p {
  margin-top: 10px;

  color: #cbd5e1;
}
</style>