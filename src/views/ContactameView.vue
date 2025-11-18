<script setup>
import { useCounterStore } from '@/stores/counter'

const counterStore = useCounterStore()
</script>

<template>
  <div class="contactame">
    <h1>Esta es la view que me pintó</h1>
    <p>Contador: {{ counterStore.count }}</p>
    <p>Doble del contador: {{ counterStore.doubleCount }}</p>
    <button @click="counterStore.increment">Incrementar</button>
  </div>
</template>

<style>
@media (min-width: 1024px) {
  .about {
    min-height: 100vh;
    display: flex;
    align-items: center;
  }
}
</style>
