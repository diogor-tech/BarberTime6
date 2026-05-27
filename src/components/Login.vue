<template>
  <div class="overlay">
    <div class="login-box">
      <button class="close-btn" @click="close">✕</button>

      <h2>Iniciar Sesión</h2>

      <input type="email" placeholder="Correo electrónico">

      <input type="password" placeholder="Contraseña">

      <button class="login-btn">
        Ingresar
      </button>

      <p class="register-text">
        ¿No tienes cuenta?
        <a href="#">Registrarse</a>
      </p>
    </div>
  </div>
</template>

<script setup>
const emit = defineEmits(['close'])
const close = () => emit('close')
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: sans-serif;
}

body {
  min-height: 100vh;
  background: #1a1a1a;
  color: white;
}


.main-content {
  padding: 60px;
}


.overlay {
  position: fixed;
  inset: 0;

  background: rgba(0, 0, 0, 0.7);

  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
}


.login-box {
  position: relative;
  z-index: 10000;

  width: 380px;

  background: #141414;

  padding: 40px;

  border-radius: 20px;

  display: flex;
  flex-direction: column;
  gap: 18px;

  box-shadow: 0 0 25px rgba(0,0,0,0.5);
}


.close-btn {
  position: absolute;

  top: 15px;
  right: 15px;

  background: transparent;
  border: none;

  color: white;

  font-size: 1.3rem;

  cursor: pointer;

  transition: 0.3s;
}

.close-btn:hover {
  color: #f5c76b;
  transform: scale(1.1);
}


.login-box h2 {
  text-align: center;
  margin-bottom: 10px;

  color: #f5c76b;
}


.login-box input {
  padding: 14px;

  border: none;
  border-radius: 12px;

  background: #000000;

  color: rgb(255, 255, 255);

  font-size: 1rem;
}

.login-box input:focus {
  outline: 2px solid #f5c76b;
}


.login-btn {
  padding: 14px;

  border: none;
  border-radius: 12px;

  background: #f5c76b;

  color: black;

  font-weight: bold;

  cursor: pointer;

  transition: 0.3s;
}

.login-btn:hover {
  transform: scale(1.03);
}


.register-text {
  text-align: center;
  color: #d1d5db;

  font-size: 0.95rem;
}

.register-text a {
  color: #f5c76b;

  text-decoration: none;
  font-weight: bold;
}

.register-text a:hover {
  text-decoration: underline;
}
</style>