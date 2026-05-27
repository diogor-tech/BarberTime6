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
    <div class="brand" @click.prevent="router.push('/')">
      <div class="brand-icon">
        <img :src="logo" alt="Logo BarberTime" />
      </div>
      <h2>Barber<span>Time</span>
      </h2>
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
      <h3>PREMIUM</h3>
      <p>Obtén reservas prioritarias y promociones exclusivas.</p>
      <button>Actualizar</button>
    </div>
  </aside>
</template>

<style scoped>

@font-face {
    font-family: 'FuenteBarbera';
    src: url('../fonts/BARBERA.otf') format('opentype'); 
    font-weight: normal;
    font-style: normal;
}

@font-face {
    font-family: 'FuenteBarber';
    src: url('../fonts/BarberStreet.ttf') format('opentype'); 
    font-weight: normal;
    font-style: normal;
}

.sidebar {
  width: 280px;
  min-height: 100vh;
  background:#000000e3;
  padding: 35px 25px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  position: fixed;
  left: 0;
  top: 0;
  border-right: 5px solid rgba(229, 255, 0, 0.041);
}

.brand {
  display: flex;
  align-items: center;
  gap: 14px;
  cursor: pointer;
}

.brand-icon img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.brand h2 {
  font-size: 1.5rem;
  color: #ffffff;
  -webkit-background-clip: text;                          
  background-clip: text;                                                
}

.brand h2 span {
  color: #BF924B;
  font-weight: bold;
}

.menu {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-top: 50px;
}

.menu a {
  font-family: 'FuenteBarbera', sans-serif;
  font-size: 1.4rem;
  text-decoration: none;
  color: #9ca3af;
  padding: 15px;
  border-radius: 14px;
  transition: 0.3s;
  font-weight: 500;
}

.menu a:hover,
.menu .active {
  background: linear-gradient(to right,#32371f, #000000e3);
  color: white;
}

.premium-box {
  background: linear-gradient(135deg, #bf924b, #ffc465);
  padding: 25px;
  border-radius: 24px;
}

.premium-box h3 {
  color: #000000e3;
  font-family: 'FuenteBarber', sans-serif;
  font-weight: normal;
  margin-bottom: 10px;
  letter-spacing: 1px;
  font-size: 1.5rem;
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
