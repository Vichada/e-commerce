<template>
  <div class="container">
    <!-- Category Section -->
    <section class="categories">
      <CategoryComponent
        v-for="(cat, index) in categories"
        :key="index"
        :title="cat.title"
        :image="cat.image"
        :items="cat.items"
        :color="cat.color"
      />
    </section>

    <!-- Promotion Section -->
    <section class="promotions">
      <PromotionComponent
        v-for="(promo, index) in promotions"
        :key="index"
        :title="promo.title"
        :image="promo.image"
        :color="promo.color"
      />
    </section>
  </div>
</template>

<script setup lang="ts">
import CategoryComponent from '@/components/CategoryComponent.vue'
import PromotionComponent from '@/components/PromotionComponent.vue'

const categories = [
  { title: 'Hamburger', image: '/src/assets/Hamburger.png', items: 14, color: '#F2FCE4' },
  { title: 'Peach', image: '/src/assets/peach.png', items: 17, color: '#FFF3E0' },
  { title: 'Organic Kiwi', image: '/src/assets/Organic_kiwi.png', items: 21, color: '#ECFFEC' },
  { title: 'Red Apple', image: '/src/assets/Red_apple.png', items: 68, color: '#FEEFEA' },
  { title: 'Snack', image: '/src/assets/snack.png', items: 34, color: '#FFF3EB' },
  { title: 'Black Plum', image: '/src/assets/Black_plum.png', items: 25, color: '#FFF3FF' },
  { title: 'Vegetables', image: '/src/assets/cabbage.png', items: 65, color: '#F2FCE4' },
  { title: 'Headphone', image: '/src/assets/headphone.png', items: 33, color: '#FFFCEB' },
  { title: 'Cake & Milk', image: '/src/assets/cake&milk.png', items: 54, color: '#F2FCE4' },
  { title: 'Orange', image: '/src/assets/orange.png', items: 63, color: '#FFF3FF' },
]

const promotions = [
  {
    title: 'Everyday Fresh & Clean with Our Products',
    image: '/src/assets/onion.jpg',
    color: '#F0E8D5',
  },
  {
    title: 'Make your Breakfast Healthy and Easy',
    image: '/src/assets/juice.png',
    color: '#F3E8E8',
  },
  {
    title: 'The best Organic Products Online',
    image: '/src/assets/vegetables.jpg',
    color: '#E7EAF3',
  },
]
</script>

<style>
.container {
  font-family: 'nestmart', sans-serif;
  padding: 40px;
  display: flex;
  flex-direction: column;
  gap: 60px;
}
.categories {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 16px;
}
.promotions {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 16px;
}
</style>
