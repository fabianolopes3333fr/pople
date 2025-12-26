<template>
  <div class="sidebar-widget">
    <h3>{{ title }}</h3>
    <slot></slot>
  </div>
</template>

<script setup>
defineProps({
  title: {
    type: String,
    required: true
  }
})
</script>

<style scoped>
.sidebar-widget {
  background-color: var(--bg-light);
  padding: 25px;
  border-radius: 10px;
}

.sidebar-widget h3 {
  font-size: 1.1rem;
  color: var(--secondary-color);
  margin-bottom: 20px;
  padding-bottom: 10px;
  border-bottom: 2px solid var(--primary-color);
}
</style>
