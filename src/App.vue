<script setup>
import DatePicker from './components/DatePicker.vue'
</script>

<template>
  <div class="datepicker-container">
    <h1> Мой Vue Datepicker</h1>
    <p class="subtitle">Простой выбор даты на Vue 3</p>

    <DatePicker />
  </div>
</template>

<style scoped>
.datepicker-container {
  max-width: 480px;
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
</style>
