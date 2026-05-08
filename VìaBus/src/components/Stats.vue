<template>

  <section class="stats">

    <div class="card">
      <h1>+120</h1>
      <p>Viajes diarios</p>
    </div>

    <div class="card">
      <h1>5</h1>
      <p>Empresas activas</p>
    </div>

    <div class="card">
      <h1>+3000</h1>
      <p>Pasajeros mensuales</p>
    </div>

  </section>

</template>

<style scoped>
.stats {
  display: grid;

  grid-template-columns:
    repeat(auto-fit, minmax(220px, 1fr));

  gap: 20px;
}

.card {
  background:
    rgba(255,255,255,0.05);

  backdrop-filter: blur(10px);

  border:
    1px solid rgba(255,255,255,0.1);

  padding: 40px;

  border-radius: 25px;

  text-align: center;
}

.card h1 {
  font-size: 50px;

  color: #60a5fa;
}

.card p {
  margin-top: 10px;

  color: #cbd5e1;
}
</style>
