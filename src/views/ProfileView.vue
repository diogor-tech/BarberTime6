<script setup>
import Sidebar from '@/components/Sidebar.vue'
import Login from '@/components/Login.vue'
</script>

<template>
  <div class="page-shell">
    <Sidebar />
    <Login />
  </div>
</template>

<style>
@media (min-width: 1024px) {
  .about {
    min-height: 100vh;
    display: flex;
    align-items: center;
  }
}
</style>