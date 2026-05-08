<template>

  <section class="banner">

    <div class="overlay">

      <h1>
        Bienvenido a ViaBus
      </h1>

      <p>
        La nueva experiencia digital para la
        Terminal de Melo, Cerro Largo.
      </p>

      <button>
        Ver viajes
      </button>

    </div>

  </section>

</template>

<style scoped>
.banner {
  height: 400px;

  background-image:
    url('../assets/terminal2.jpg');

  background-size: cover;
  background-position: center;

  position: relative;
}

.overlay {
  width: 100%;
  height: 100%;

  background:
    rgba(0,0,0,0.5);

  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;

  text-align: center;
}

.overlay h1 {
  font-size: 60px;

  margin-bottom: 20px;
}

.overlay p {
  font-size: 22px;

  color: #cbd5e1;

  max-width: 700px;
}

.overlay button {
  margin-top: 30px;

  padding: 15px 25px;

  border: none;

  border-radius: 14px;

  background: #2563eb;

  color: white;

  font-size: 18px;

  cursor: pointer;
}
</style>
