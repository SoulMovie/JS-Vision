<script setup lang="ts">
import HelloWorld from './components/HelloWorld.vue'
import TheWelcome from './components/TheWelcome.vue'
</script>

<template>
  <main class="shop">
    <h1>Vue shop</h1>
    <article class="product-card">
      <img src="./assets/1.jpg" class="product-image" alt="Навушники">
      <h2>Бездротові навушники</h2>
      <p class="description">Bluetooth 5.3, до 40 годин роботи</p>
      <p class="price">2499 грн.</p>
      <div class="quantity">
        <span>Кількість:</span>
        <button type="button" @click = 'decrease'>-</button>
        <span class="number">{{ quantity }}</span>
        <button type="button" @click = 'increase'>+</button>
      </div>
      <p class="total">Загальна вартість: 2499 грн.</p>
      <button type="button" class="reset">Скинути кількість</button>
    </article>
  </main>

</template>

<style scoped>

</style>
