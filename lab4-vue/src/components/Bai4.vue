<script setup>
// Mảng dữ liệu bài viết
const items = [
  { 
    title: '8 loại rau củ quả giàu canxi', 
    content: 'Canxi là khoáng chất cần thiết cho cơ thể, giúp xương chắc khỏe...', 
    image: 'https://images.unsplash.com/photo-1540420773420-3366772f4999?w=400' 
  },
  { 
    title: 'Các loại gia vị tốt cho sức khỏe', 
    content: 'Một số loại gia vị tự nhiên giúp tăng cường hệ miễn dịch...', 
    image: 'https://images.unsplash.com/photo-1596040033229-a9821ebd058d?w=400' 
  },
{ 
    title: '9 loại đậu bổ dưỡng nên dùng', 
    content: 'Đậu lăng, đậu nành, đậu phộng rất giàu protein thực vật...', 
    // Sửa link ảnh này:
    image: 'https://images.unsplash.com/photo-1515543904379-3d757afe72e3?auto=format&fit=crop&w=400&q=80'
  }
];
</script>

<template>
  <div class="mt-5">
    <h2 class="text-center text-info mb-4">Kiến thức sức khỏe cộng đồng (Bài 4)</h2>
    
    <div class="row">
      <div class="col-md-4" v-for="(item, index) in items" :key="index">
        <div class="card h-100 shadow-sm">
          <img :src="item.image" class="card-img-top" style="height: 200px; object-fit: cover;">
          <div class="card-body">
            <h5 class="card-title fw-bold">{{ item.title }}</h5>
            <p class="card-text small text-muted">{{ item.content }}</p>
            <button class="btn btn-info btn-sm text-white">Xem chi tiết</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>