<script setup>
import Sidebar from '@/components/Sidebar.vue'
import { UserIcon } from '@heroicons/vue/24/outline'
</script>

<template>
  <div class="page-shell">
    <Sidebar />
  </div>
  <head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <title>BarberTime - Agenda</title>

  <link rel="stylesheet" href="agenda.css" />
</head>

<body>
  
  <main class="agenda-page">

    <header class="agenda-header">
      <div>
        <h1>Tu Agenda</h1>
        <p>Gestiona y revisa tus reservas fácilmente.</p>
      </div>

      <button class="explore-btn">
        Explorar barberías
      </button>
    </header>

    <section class="agenda-banner">
      <div class="banner-content">
        <h2>Mantén tu estilo siempre fresco ✂️</h2>

        <p>
          Agenda cortes, guarda tus barberías favoritas y recibe
          recordatorios automáticos de tus próximas reservas.
        </p>
      </div>
    </section>

    <section class="empty-state">

      <div class="empty-icon">
        📅
      </div>

      <h2>No has agendado con ninguna barbería</h2>

      <p>
        Cuando reserves una cita, aparecerá aquí junto con la fecha,
        hora y detalles de la barbería.
      </p>

      <button class="reserve-btn">
        Reservar ahora
      </button>

    </section>

    <section class="info-cards">

      <div class="info-card">
        <h3>Reservas rápidas</h3>

        <p>
          Agenda citas en segundos desde cualquier barbería disponible.
        </p>
      </div>

      <div class="info-card">
        <h3>Recordatorios</h3>

        <p>
          Recibe notificaciones antes de cada corte para no olvidarte.
        </p>
      </div>

      <div class="info-card">
        <h3>Historial</h3>

        <p>
          Consulta todas tus citas y servicios anteriores fácilmente.
        </p>
      </div>

    </section>

  </main>

</body>
</template>

<style>
@media (min-width: 1024px) {
  .about {
    min-height: 100vh;
    display: flex;
    align-items: center;
  }
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #0d0d0d;
  color: white;
  font-family: Arial, sans-serif;
}

.agenda-page {
  margin-left: 280px;
  min-height: 100vh;
  padding: 40px;
}

.agenda-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 35px;
}

.agenda-header h1 {
  font-size: 2.4rem;
  margin-bottom: 8px;

  background: linear-gradient(to right, #ffffff, #f1c96b);
  background-clip: text;

  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.agenda-header p {
  color: #9ca3af;
  font-size: 1rem;
}

.explore-btn {
  background: linear-gradient(135deg, #c7984f, #f0c46d);

  border: none;
  padding: 14px 22px;
  border-radius: 14px;

  font-weight: bold;
  cursor: pointer;

  transition: 0.3s;
}

.explore-btn:hover {
  transform: translateY(-2px);
}

.agenda-banner {
  background:
    linear-gradient(
      135deg,
      rgba(196, 196, 196, 0.18),
      rgba(0, 0, 0, 0.7)
    );

  border: 1px solid rgba(255,255,255,0.06);

  padding: 35px;
  border-radius: 28px;

  margin-bottom: 40px;
}

.banner-content h2 {
  font-size: 1.8rem;
  margin-bottom: 12px;
}

.banner-content p {
  color: #c9c9c9;
  max-width: 700px;
  line-height: 1.7;
}

.empty-state {
  background: #141414;

  border: 1px solid rgba(255,255,255,0.05);

  border-radius: 30px;

  padding: 60px 30px;

  text-align: center;

  margin-bottom: 40px;
}

.empty-icon {
  font-size: 4rem;
  margin-bottom: 20px;
}

.empty-state h2 {
  font-size: 1.9rem;
  margin-bottom: 15px;
}

.empty-state p {
  color: #9ca3af;

  max-width: 600px;

  margin: auto;

  line-height: 1.7;

  margin-bottom: 30px;
}

.reserve-btn {
  background: linear-gradient(135deg, #bf924b, #ffc465);

  border: none;

  color: black;

  padding: 15px 28px;

  border-radius: 14px;

  font-weight: bold;

  cursor: pointer;

  transition: 0.3s;
}

.reserve-btn:hover {
  transform: scale(1.03);
}

.info-cards {
  display: grid;

  grid-template-columns: repeat(3, 1fr);

  gap: 25px;
}

.info-card {
  background: #141414;

  border-radius: 24px;

  padding: 25px;

  border: 1px solid rgba(255,255,255,0.05);

  transition: 0.3s;
}

.info-card:hover {
  transform: translateY(-4px);
}

.info-card h3 {
  margin-bottom: 12px;
  color: #f0c46d;
}

.info-card p {
  color: #b3b3b3;
  line-height: 1.6;
}

@media (max-width: 1100px) {

  .info-cards {
    grid-template-columns: 1fr;
  }

  .agenda-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 20px;
  }

  .agenda-page {
    margin-left: 0;
    padding: 25px;
  }
}

</style>