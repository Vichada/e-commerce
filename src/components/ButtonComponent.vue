<template>
  <button :style="{ backgroundColor: color }" class="button" @click="shopnow">
    {{ label }}
  </button>
</template>

<script setup lang="ts">
defineProps({
  label: String,
  color: String
})

const shopnow = () => {
  alert("Let's shop now!")
}
</script>

<style>
.button {
  color: white;
  padding: 10px 18px;
  border: none;
  border-radius: 8px;
}
.button:hover {
  opacity: 0.9;
}
</style>
