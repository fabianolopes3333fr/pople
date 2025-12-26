<template>
  <div class="testimonial-card">
    <div class="testimonial-content">
      "{{ quote }}"<br><br>
      — {{ name }}, {{ age }} – {{ location }}
    </div>
    <div class="testimonial-image-wrapper">
      <img :src="image" :alt="`${name} testimonial`" width="200" height="200" loading="lazy">
    </div>
  </div>
</template>

<script setup>
defineProps({
  quote: {
    type: String,
    required: true
  },
  name: {
    type: String,
    required: true
  },
  age: {
    type: String,
    required: true
  },
  location: {
    type: String,
    required: true
  },
  image: {
    type: String,
    required: true
  }
})
</script>

<style scoped>
.testimonial-card {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  padding: 15px 0;
}

.testimonial-content {
  flex: 1;
  font-size: 1rem;
  line-height: 1.6;
  font-style: italic;
}

.testimonial-image-wrapper {
  flex-shrink: 0;
}

.testimonial-image-wrapper img {
  width: 200px;
  height: 200px;
  object-fit: cover;
  border-radius: 8px;
}

@media (max-width: 640px) {
  .testimonial-card {
    flex-direction: column;
    text-align: center;
  }
  
  .testimonial-image-wrapper img {
    width: 150px;
    height: 150px;
  }
}
</style>
