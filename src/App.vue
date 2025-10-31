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
  { title: 'Hamburger', image: '/images/Hamburger.png', items: 14, color: '#F2FCE4' },
  { title: 'Peach', image: '/images/Peach.png', items: 17, color: '#FFF3E0' },
  { title: 'Organic Kiwi', image: '/images/Organic_Kiwi.png', items: 21, color: '#ECFFEC' },
  { title: 'Red Apple', image: '/images/Red_Apple.png', items: 68, color: '#FEEFEA' },
  { title: 'Snack', image: '/images/Snack.png', items: 34, color: '#FFF3EB' },
  { title: 'Black Plum', image: '/images/Black_Plum.png', items: 25, color: '#FFF3FF' },
  { title: 'Vegetables', image: '/images/Cabbage.png', items: 65, color: '#F2FCE4' },
  { title: 'Headphone', image: '/images/Headphone.png', items: 33, color: '#FFFCEB' },
  { title: 'Cake & Milk', image: '/images/Cake&Milk.png', items: 54, color: '#F2FCE4' },
  { title: 'Orange', image: '/images/Orange.png', items: 63, color: '#FFF3FF' },
]

const promotions = [
  {
    title: 'Everyday Fresh & Clean with Our Products',
    image: 'images/Onion.jpg',
    color: '#F0E8D5',
  },
  {
    title: 'Make your Breakfast Healthy and Easy',
    image: 'images/Juice.png',
    color: '#F3E8E8',
  },
  {
    title: 'The best Organic Products Online',
    image: 'images/Vegetables.jpg',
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
