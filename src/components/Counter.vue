<script setup>
import { ref } from 'vue'

const props = defineProps({
  title: { type: String, default: 'Счётчик' },
  color: { type: String, default: '#42b883' }
})

const count = ref(0)

const increment = () => count.value++
const decrement = () => count.value--
const reset = () => count.value = 0
</script>

<template>
  <div class="counter">
    <h3 class="counter-title" :style="{ color: props.color }">{{ props.title }}</h3>
    <div class="counter-display" :style="{ color: props.color }">{{ count }}</div>
    <div class="counter-buttons">
      <button @click="decrement" class="btn"></button>
      <button @click="reset" class="btn btn-reset">Сброс</button>
      <button @click="increment" class="btn">+</button>
    </div>
  </div>
</template>

<style scoped>
.counter {
  text-align: center;
  padding: var(--spacing-md);
  background: var(--color-bg);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-sm);
}

.counter-title {
  margin: 0 0 var(--spacing-sm) 0;
  font-size: 1rem;
  font-weight: 600;
}

.counter-display {
  font-size: 2.5rem;
  font-weight: 700;
  margin: var(--spacing-sm) 0;
}

.counter-buttons {
  display: flex;
  gap: var(--spacing-sm);
  justify-content: center;
}

.btn {
  padding: 6px 14px;
  font-size: 1rem;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  background: var(--color-bg);
  cursor: pointer;
  transition: all 0.2s;
}

.btn:hover {
  background: var(--color-primary);
  color: white;
  border-color: var(--color-primary);
}

.btn-reset {
  background: var(--color-text-light);
  color: white;
  border-color: var(--color-text-light);
}

.btn-reset:hover {
  background: #dc3545;
  border-color: #dc3545;
}
</style>
