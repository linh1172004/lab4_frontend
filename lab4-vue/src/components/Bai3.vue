<script setup>
import { ref } from 'vue';

// Biến phản ứng (Reactive)
const greeting = ref('Xin chào bạn!');
const buttonTitle = 'Nhấn để thay đổi lời chào';

// Hàm xử lý sự kiện click
const changeGreeting = () => {
  if (greeting.value === 'Xin chào bạn!') {
    greeting.value = 'Hello World!';
  } else {
    greeting.value = 'Xin chào bạn!';
  }
}
</script>

<template>
  <div class="card shadow-sm mt-4">
    <div class="card-header bg-primary text-white fw-bold">Bài 3: Thay đổi lời chào</div>
    <div class="card-body text-center">
      <h3 class="text-danger mb-3">{{ greeting }}</h3>
      
      <button class="btn btn-success" :title="buttonTitle" @click="changeGreeting">
        Bấm vào đây
      </button>
    </div>
  </div>
</template>