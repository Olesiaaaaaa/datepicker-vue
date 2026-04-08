<script setup>
import { ref } from 'vue'

const selectedDate = ref(null)

const handleDateSelect = (event) => {
  selectedDate.value = event.target.value
  console.log(' Выбрана дата:', selectedDate.value)
}

const clearDate = () => {
  selectedDate.value = null
}
</script>

<template>
  <div class="datepicker">
    <label for="date-input" class="datepicker-label">
      Выберите дату:
    </label>

    <div class="datepicker-input-wrapper">
      <input
        type="date"
        id="date-input"
        :value="selectedDate"
        @change="handleDateSelect"
        class="date-input"
      />

      <button
        v-if="selectedDate"
        @click="clearDate"
        class="clear-btn"
        type="button"
        aria-label="Очистить дату"
      >
        
      </button>
    </div>

    <transition name="fade">
      <div v-if="selectedDate" class="selected-date">
         Выбрано: <strong>{{ selectedDate }}</strong>
      </div>
    </transition>
  </div>
</template>

<style scoped>
.datepicker {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
  padding: var(--spacing-md);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-bg);
  box-shadow: var(--shadow-sm);
}

.datepicker-label {
  font-weight: 500;
  color: var(--color-text);
  font-size: 0.95rem;
}

.datepicker-input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.date-input {
  width: 100%;
  padding: var(--spacing-sm) var(--spacing-md);
  padding-right: 32px;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  font-size: 1rem;
  font-family: inherit;
  color: var(--color-text);
  background: var(--color-bg);
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.date-input:focus {
  outline: none;
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(66, 184, 131, 0.15);
}

.clear-btn {
  position: absolute;
  right: 8px;
  top: 50%;
  transform: translateY(-50%);
  width: 24px;
  height: 24px;
  border: none;
  border-radius: 50%;
  background: var(--color-border);
  color: var(--color-text);
  font-size: 14px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s ease, color 0.2s ease;
}

.clear-btn:hover {
  background: #ff6b6b;
  color: white;
}

.selected-date {
  color: var(--color-primary);
  font-size: 0.95rem;
  padding-top: var(--spacing-xs);
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-4px);
}
</style>
