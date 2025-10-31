<template>
  <button :style="{ backgroundColor: color }" class="button">
    {{ label }}
  </button>
</template>

<script setup lang="ts">
defineProps({
  label: String,
  color: String
})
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
