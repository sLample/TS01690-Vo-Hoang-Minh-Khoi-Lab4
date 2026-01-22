<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4">Kiến thức sức khỏe cộng đồng</h1>

    <div class="row">
      <div class="col-sm-4" v-for="(item, index) in items" :key="index">
        <div class="card h-100">
          <img :src="item.image" class="card-img-top" alt="Hình ảnh" />
          <div class="card-body">
            <h5 class="card-title fw-bold">{{ item.title }}</h5>
            <p class="card-text">{{ item.content }}</p>
            <button class="btn btn-info text-white">
              Xem chi tiết
            </button>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
import img1 from '../assets/images/orange_300x300.jpg'
import img2 from '../assets/images/sesameoil_300x300.jpg'
import img3 from '../assets/images/spinach_300x300.jpg'

const items = [
  {
    title: '8 loại rau củ quả giàu canxi',
    content: 'Canxi là khoáng chất quan trọng cho xương và răng...',
    image: img1
  },
  {
    title: 'Các loại gia vị tốt cho sức khỏe',
    content: 'Một số loại gia vị giúp tăng sức đề kháng...',
    image: img2
  },
  {
    title: '9 loại đậu bổ dưỡng nên dùng nhiều',
    content: 'Đậu lăng, đậu xanh, đậu đen rất tốt cho tim mạch...',
    image: img3
  }
]
</script>
