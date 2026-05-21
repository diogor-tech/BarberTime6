<script setup>
const logo = new URL('../assets/Imagenes/logo/logo.png', import.meta.url).href
const perfil1 = new URL('../assets/Imagenes/fotodeperfil/PERFIL1.png', import.meta.url).href
const img1 = new URL('../assets/Imagenes/barberias/urbanos.jpg', import.meta.url).href
const img2 = new URL('../assets/Imagenes/barberias/alta.JPG.webp', import.meta.url).href
const img3 = new URL('../assets/Imagenes/barberias/gaga.webp', import.meta.url).href
const heroImage = 'https://images.unsplash.com/photo-1517832606299-7ae9b720a186?q=80&w=1200&auto=format&fit=crop'
</script>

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
        <a class="active" href="/home" @click.prevent="$router.push('/home')">Inicio</a>
        <a href="/about" @click.prevent="$router.push('/about')">Explorar</a>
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

    <main class="main-content">
      <header class="topbar">
        <div>
          <h1>Encuentra tu barbería ideal</h1>
          <p>Reserva cortes y servicios en toda la ciudad</p>
        </div>

        <div class="user-box">
          <input type="text" placeholder="Buscar barbería..." />
          <div class="avatar" :style="{ backgroundImage: `url(${perfil1})` }"></div>
        </div>
      </header>

      <section class="hero-banner">
        <div class="hero-info">
          <span class="badge">Top Barberías 2026</span>

          <h2>
            Reserva tu próximo
            <span>corte premium</span>
          </h2>

          <p>
            Descubre barberías modernas con disponibilidad inmediata,
            estilos urbanos y atención profesional.
          </p>

          <button>Reservar Ahora</button>
        </div>

        <div class="hero-image" :style="{ backgroundImage: `url(${heroImage})` }"></div>
      </section>

      <section class="categories">
        <button class="active">Todos</button>
        <button>Fade</button>
        <button>Barba</button>
        <button>Premium</button>
        <button>Express</button>
        <button>VIP</button>
      </section>

      <section class="cards-grid">
        <div class="card">
          <div class="card-image" :style="{ backgroundImage: `url(${img1})` }">
            <div class="rating">⭐ 4.9</div>
          </div>

          <div class="card-body">
            <div class="card-header">
              <div>
                <h3>District Barber</h3>
                <p>Centro · Montevideo</p>
              </div>
              <span class="price">$450</span>
            </div>

            <div class="tags">
              <span>Fade</span>
              <span>Barba</span>
              <span>VIP</span>
            </div>

            <div class="card-footer">
              <div class="status open"></div>
              <small>Disponible ahora</small>
              <button>Agendar</button>
            </div>
          </div>
        </div>

        <div class="card">
          <div class="card-image" :style="{ backgroundImage: `url(${img2})` }">
            <div class="rating">⭐ 5.0</div>
          </div>

          <div class="card-body">
            <div class="card-header">
              <div>
                <h3>Royal Cuts</h3>
                <p>Pocitos · Montevideo</p>
              </div>
              <span class="price">$620</span>
            </div>

            <div class="tags">
              <span>Premium</span>
              <span>Skin Fade</span>
              <span>Barba</span>
            </div>

            <div class="card-footer">
              <div class="status open"></div>
              <small>Disponible ahora</small>
              <button>Agendar</button>
            </div>
          </div>
        </div>

        <div class="card">
          <div class="card-image" :style="{ backgroundImage: `url(${img3})` }">
            <div class="rating">⭐ 4.8</div>
          </div>

          <div class="card-body">
            <div class="card-header">
              <div>
                <h3>Black House</h3>
                <p>Cordón · Montevideo</p>
              </div>
              <span class="price">$520</span>
            </div>

            <div class="tags">
              <span>Diseño</span>
              <span>Fade</span>
              <span>Express</span>
            </div>

            <div class="card-footer">
              <div class="status closed"></div>
              <small>Cierra a las 21:00</small>
              <button>Agendar</button>
            </div>
          </div>
        </div>
      </section>
    </main>
  </div>
</template>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

html, body {
  min-height:100%;
}

body{
  font-family:'Inter',sans-serif;
  background:#0d1117;
  color:white;
  display:flex;
  min-height:100vh;
}

.page-shell {
  display:flex;
  width:100%;
}

.sidebar{
  width:280px;
  min-height:100vh;
  background:#272211;
  padding:35px 25px;
  display:flex;
  flex-direction:column;
  justify-content:space-between;
  position:fixed;
  left:0;
  top:0;
  border-right:1px solid rgba(255,255,255,0.05);
}

.brand{
  display:flex;
  align-items:center;
  gap:14px;
}

.brand-icon img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.brand h2{
  font-size:1.5rem;
}

.menu{
  display:flex;
  flex-direction:column;
  gap:15px;
  margin-top:50px;
}

.menu a{
  text-decoration:none;
  color:#9ca3af;
  padding:15px;
  border-radius:14px;
  transition:0.3s;
  font-weight:500;
}

.menu a:hover,
.menu .active{
  background:#1f2937;
  color:white;
}

.premium-box{
  background:linear-gradient(135deg,#BF924B,#ffc465);
  padding:25px;
  border-radius:24px;
}

.premium-box h3{
  margin-bottom:10px;
  font-size:1.3rem;
}

.premium-box p{
  font-size:0.95rem;
  line-height:1.5;
  margin-bottom:20px;
}

.premium-box button{
  width:100%;
  padding:14px;
  border:none;
  border-radius:14px;
  background:black;
  color:white;
  cursor:pointer;
  font-weight:600;
}

.main-content{
  margin-left:280px;
  width:calc(100% - 280px);
  padding:35px;
}

.topbar{
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:35px;
}

.topbar h1{
  font-size:2.2rem;
  margin-bottom:8px;
}

.topbar p{
  color:#9ca3af;
}

.user-box{
  display:flex;
  align-items:center;
  gap:20px;
}

.user-box input{
  background:#1f2937;
  border:none;
  padding:15px 20px;
  border-radius:14px;
  color:white;
  width:280px;
  outline:none;
}

.avatar{
  width:50px;
  height:50px;
  border-radius:50%;
  background-size:cover;
  background-position:center;
}

.hero-banner{
  background:#272211;
  border-radius:32px;
  padding:50px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  overflow:hidden;
  margin-bottom:35px;
  position:relative;
}

.hero-banner::before{
  content:'';
  position:absolute;
  width:500px;
  height:500px;
  background:rgba(245,158,11,0.12);
  border-radius:50%;
  top:-200px;
  right:-150px;
}

.hero-info{
  max-width:550px;
  z-index:2;
}

.badge{
  background:rgba(245,158,11,0.15);
  color:#BF924B;
  padding:10px 18px;
  border-radius:50px;
  display:inline-block;
  margin-bottom:25px;
  font-size:0.9rem;
}

.hero-info h2{
  font-size:4rem;
  line-height:1.1;
  margin-bottom:20px;
}

.hero-info h2 span{
  color:#BF924B;
}

.hero-info p{
  color:#9ca3af;
  line-height:1.7;
  margin-bottom:35px;
}

.hero-info button{
  border:none;
  background:linear-gradient(135deg,#BF924B,#ffb743);
  color:black;
  padding:18px 28px;
  border-radius:16px;
  font-weight:700;
  cursor:pointer;
  font-size:1rem;
}

.hero-image{
  width:400px;
  height:450px;
  border-radius:28px;
  background-size:cover;
  background-position:center;
  z-index:2;
}

.categories{
  display:flex;
  gap:15px;
  margin-bottom:35px;
  flex-wrap:wrap;
}

.categories button{
  border:none;
  background:#1f2937;
  color:#9ca3af;
  padding:14px 22px;
  border-radius:14px;
  cursor:pointer;
  transition:0.3s;
}

.categories button:hover,
.categories .active{
  background:#BF924B;
  color:black;
}

.cards-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(320px,1fr));
  gap:30px;
}

.card{
  background:#272211;
  border-radius:28px;
  overflow:hidden;
  transition:0.4s;
  border:1px solid rgba(255,255,255,0.04);
}

.card:hover{
  transform:translateY(-10px);
  box-shadow:0 20px 40px rgba(0,0,0,0.35);
}

.card-image{
  height:250px;
  position:relative;
  background-size:cover;
  background-position:center;
}

.rating{
  position:absolute;
  top:18px;
  right:18px;
  background:white;
  color:black;
  padding:10px 14px;
  border-radius:12px;
  font-weight:600;
}

.card-body{
  padding:25px;
}

.card-header{
  display:flex;
  justify-content:space-between;
  align-items:flex-start;
  margin-bottom:20px;
}

.card-header h3{
  font-size:1.3rem;
  margin-bottom:6px;
}

.card-header p{
  color:#9ca3af;
}

.price{
  color:#BF924B;
  font-weight:700;
  font-size:1.1rem;
}

.tags{
  display:flex;
  gap:10px;
  flex-wrap:wrap;
  margin-bottom:25px;
}

.tags span{
  background:#37331f;
  color:#d1d5db;
  padding:10px 14px;
  border-radius:50px;
  font-size:0.85rem;
}

.card-footer{
  display:flex;
  align-items:center;
  gap:10px;
}

.status{
  width:12px;
  height:12px;
  border-radius:50%;
}

.open{
  background:#22c55e;
}

.closed{
  background:#ef4444;
}

.card-footer small{
  color:#9ca3af;
  flex:1;
}

.card-footer button{
  border:none;
  background:#BF924B;
  color:black;
  padding:12px 18px;
  border-radius:12px;
  font-weight:600;
  cursor:pointer;
}

@media(max-width:1200px){
  .hero-banner{
    flex-direction:column;
    gap:40px;
  }

  .hero-image{
    width:100%;
    max-width:500px;
  }
}

@media(max-width:900px){
  .sidebar{
    display:none;
  }

  .main-content{
    width:100%;
    margin-left:0;
  }

  .topbar{
    flex-direction:column;
    align-items:flex-start;
    gap:25px;
  }

  .user-box{
    width:100%;
  }

  .user-box input{
    width:100%;
  }

  .hero-info h2{
    font-size:2.8rem;
  }
}

@media(max-width:600px){
  .main-content{
    padding:20px;
  }

  .hero-banner{
    padding:30px;
  }

  .hero-info h2{
    font-size:2.2rem;
  }

  .hero-image{
    height:300px;
  }
}
</style>
