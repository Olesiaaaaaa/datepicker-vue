<script setup>
import Counter from './components/Counter.vue'
import DatePicker from './components/DatePicker.vue'
</script>

<template>
  <div class="datepicker-container">
    <h1> Мой Vue Datepicker</h1>
    <p class="subtitle">Простой выбор даты на Vue 3</p>
    
    <DatePicker />
    
    <hr class="divider" />
    
    <h2 class="section-title"> Счётчики</h2>
    
    <div class="counters-grid">
      <Counter title="Счётчик 1" color="#42b883" />
      <Counter title="Счётчик 2" color="#35495e" />
      <Counter title="Счётчик 3" color="#8b5cf6" />
    </div>
  </div>
</template>

<style scoped>
.datepicker-container {
  max-width: 900px;
  margin: var(--spacing-xl) auto;
  padding: var(--spacing-md);
}

h1 {
  text-align: center;
  color: var(--color-primary);
  margin-bottom: var(--spacing-xs);
}

.subtitle {
  text-align: center;
  color: var(--color-text-light);
  margin-bottom: var(--spacing-lg);
  font-size: 1.05rem;
}

.divider {
  margin: var(--spacing-lg) 0;
  border: none;
  border-top: 1px solid var(--color-border);
}

.section-title {
  text-align: center;
  color: var(--color-text);
  margin-bottom: var(--spacing-md);
  font-size: 1.2rem;
}

.counters-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: var(--spacing-md);
}
</style>
