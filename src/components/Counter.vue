<script setup>
import { ref } from 'vue'
const props = defineProps({ title: String, color: String })
const count = ref(0)
</script>

<template>
  <div class="counter">
    <h3 :style="{ color: color }">{{ title }}</h3>
    <div class="counter-display" :style="{ color: color }">{{ count }}</div>
    <div class="counter-buttons">
      <button @click="count--" class="btn">−</button>
      <button @click="count=0" class="btn btn-reset">Сброс</button>
      <button @click="count++" class="btn">+</button>
    </div>
  </div>
</template>

<style scoped>
.counter { text-align:center; padding:var(--spacing-md); border:1px solid var(--color-border); border-radius:var(--radius-md); background:var(--color-bg); }
.counter-display { font-size:2.5rem; font-weight:700; margin:var(--spacing-sm) 0; }
.counter-buttons { display:flex; gap:var(--spacing-sm); justify-content:center; }
.btn { padding:6px 14px; border:1px solid var(--color-border); border-radius:var(--radius-sm); background:var(--color-bg); cursor:pointer; }
.btn:hover { background:var(--color-primary); color:#fff; border-color:var(--color-primary); }
.btn-reset { background:var(--color-text-light); color:#fff; border-color:var(--color-text-light); }
</style>
