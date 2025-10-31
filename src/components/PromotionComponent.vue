<template>
  <div class="promotion-card" :style="{ backgroundColor: color }">
    <div class="promo-text">
      <h2>{{ title }}</h2>
      <ButtonComponent :label="'Shop Now →'" color="#3BB77E" />
    </div>
    <img :src="image" alt="Promotion" class="promo-image" />
  </div>
</template>

<script setup lang="ts">
import ButtonComponent from './ButtonComponent.vue'

defineProps({
  title: String,
  image: String,
  color: String
})
</script>

<style>
.promotion-card {
  display: flex;
  flex-direction: row;
  border-radius: 10px;
  padding: 20px;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
}
.promo-text {
  max-width: 70%;
  margin-top: auto;
}
h2 {
  font-size: 18px;
  color: #333;
  margin-bottom: 12px;
}
.promo-image {
  width: 40%;
  height: 120px;
  object-fit: contain;
}
</style>
