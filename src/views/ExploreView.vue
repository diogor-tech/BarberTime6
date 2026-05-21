<template>
  <div class="page-shell">
    <aside class="sidebar">
      <div class="brand">
        <div class="brand-icon">
          <img :src="logo" alt="Logo BarberTime" />
        </div>
        <h2>BarberTime</h2>
      </div>

      <nav class="menu">
        <a href="/" @click.prevent="$router.push('/')">Inicio</a>
        <a class="active" href="/explore" @click.prevent="$router.push('/explore')">Explorar</a>
        <a href="#">Agenda</a>
        <a href="#">Favoritas</a>
        <a href="#">Perfil</a>
      </nav>

      <div class="premium-box">
        <h3>Premium</h3>
        <p>Obtén reservas prioritarias y promociones exclusivas.</p>
        <button>Actualizar</button>
      </div>
    </aside>
    </div>
</template>

  <script setup>
  import logo from "../assets/Imagenes/logo/logo.png";
  </script>

<style>
@media (min-width: 1024px) {
  .about {
    min-height: 100vh;
    display: flex;
    align-items: center;
  }
}
</style>
