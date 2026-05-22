<script setup>
import { useRouter, useRoute } from 'vue-router'

const router = useRouter()
const route = useRoute()

const logo = new URL('../assets/Imagenes/logo/logo.png', import.meta.url).href

const links = [
  { label: 'Inicio', to: '/' },
  { label: 'Explorar', to: '/explore' },
  { label: 'Agenda', to: '/agenda' },
  { label: 'Favoritas', to: '/favorites' },
  { label: 'Perfil', to: '/profile' },
]

const navigate = (link) => {
  if (link.to !== '#') {
    router.push(link.to)
  }
}
</script>

<template>
  <aside class="sidebar">
    <div class="brand">
      <div class="brand-icon">
        <img :src="logo" alt="Logo BarberTime" />
      </div>
      <h2>BarberTime</h2>
    </div>

    <nav class="menu">
      <a
        v-for="link in links"
        :key="link.label"
        :href="link.to"
        :class="{ active: route.path === link.to }"
        @click.prevent="navigate(link)"
      >
        {{ link.label }}
      </a>
    </nav>

    <div class="premium-box">
      <h3>Premium</h3>
      <p>Obtén reservas prioritarias y promociones exclusivas.</p>
      <button>Actualizar</button>
    </div>
  </aside>
</template>

<style scoped>
.sidebar {
  width: 280px;
  min-height: 100vh;
  background: #272211;
  padding: 35px 25px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  position: fixed;
  left: 0;
  top: 0;
  border-right: 1px solid rgba(255, 255, 255, 0.05);
}

.brand {
  display: flex;
  align-items: center;
  gap: 14px;
}

.brand-icon img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.brand h2 {
  font-size: 1.5rem;
}

.menu {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-top: 50px;
}

.menu a {
  text-decoration: none;
  color: #9ca3af;
  padding: 15px;
  border-radius: 14px;
  transition: 0.3s;
  font-weight: 500;
}

.menu a:hover,
.menu .active {
  background: #1f2937;
  color: white;
}

.premium-box {
  background: linear-gradient(135deg, #bf924b, #ffc465);
  padding: 25px;
  border-radius: 24px;
}

.premium-box h3 {
  margin-bottom: 10px;
  font-size: 1.3rem;
}

.premium-box p {
  font-size: 0.95rem;
  line-height: 1.5;
  margin-bottom: 20px;
}

.premium-box button {
  width: 100%;
  padding: 14px;
  border: none;
  border-radius: 14px;
  background: black;
  color: white;
  cursor: pointer;
  font-weight: 600;
}
</style>
