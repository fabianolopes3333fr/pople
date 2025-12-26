<template>
  <a :href="href" class="cta-button" rel="nocaes">
    <span class="cta-text">{{ text }}</span>
    <svg class="cta-icon" viewBox="0 0 448 512" xmlns="http://www.w3.org/2000/svg">
      <path d="M424.4 214.7L72.4 6.6C43.8-10.3 0 6.1 0 47.9V464c0 37.5 40.7 60.1 72.4 41.3l352-208c31.4-18.5 31.5-64.1 0-82.6z"></path>
    </svg>
  </a>
</template>

<script setup>
defineProps({
  href: {
    type: String,
    required: true
  },
  text: {
    type: String,
    required: true
  }
})
</script>

<style scoped>
.cta-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  background-color: #ff0;
  color: #000;
  padding: 15px 30px;
  border-radius: 5px;
  font-weight: 700;
  font-size: 1.1rem;
  text-decoration: none;
  transition: all 0.3s ease;
  margin: 20px auto;
  width: fit-content;
  display: flex;
}

.cta-button:hover {
  background-color: #e6e600;
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.cta-icon {
  width: 16px;
  height: 16px;
  fill: currentColor;
}

@media (max-width: 480px) {
  .cta-button {
    padding: 12px 24px;
    font-size: 1rem;
  }
}
</style>
