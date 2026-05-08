<template>
  <div class="panel">
    <h1>Panel Terminal Melo</h1>

    <table>
      <thead>
        <tr>
          <th>Hora</th>
          <th>Destino</th>
          <th>Empresa</th>
          <th>Andén</th>
          <th>Estado</th>
        </tr>
      </thead>

      <tbody>
        <tr>
          <td>08:30</td>
          <td>Montevideo</td>
          <td>COT</td>
          <td>4</td>
          <td>En hora</td>
        </tr>

        <tr>
          <td>10:15</td>
          <td>Rivera</td>
          <td>Nuñez</td>
          <td>2</td>
          <td>Abordando</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.panel {
  padding: 40px;

  color: white;
}

table {
  width: 100%;

  margin-top: 20px;

  border-collapse: collapse;

  background: #111827;

  border-radius: 20px;

  overflow: hidden;
}

th,
td {
  padding: 20px;

  text-align: left;
}

th {
  background: #1e293b;
}
</style>
