<template>
  <div class="category-card" :style="{ backgroundColor: color }">
    <img :src="image" alt="Category" class="category-image" />
    <h3>{{ title }}</h3>
    <p>{{ items }} items</p>
  </div>
</template>

<script setup lang="ts">
defineProps({
  title: String,
  image: String,
  items: Number,
  color: String
})
</script>

<style>
.category-card {
  width: 90px;
  height: 130px;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  cursor: pointer;
}
.category-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
}
.category-image {
  width: 60px;
  height: 60px;
  object-fit: contain;
  margin-bottom: 8px;
}
h3 {
  margin: 0;
  font-size: 12px;
  color: #333;
}
p {
  font-size: 10px;
  color: #777;
}
</style>
