<script setup>
// Import các component đã làm
import Hello from './components/Hello.vue';
import Bai3 from './components/Bai3.vue';
import Bai4 from './components/Bai4.vue';
</script>

<template>
  <div class="container py-5">
    <div class="text-center mb-5">
      <img src="/vite.svg" class="logo" alt="Vite logo" width="80" />
      <h1 class="fw-bold text-primary">LAB 4 - VUE JS CƠ BẢN</h1>
    </div>

    <Hello />

    <Bai3 />

    <hr class="my-5">

    <Bai4 />
    
  </div>
</template>

<style scoped>
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
</style>