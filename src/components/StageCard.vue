<template>
  <div class="stage-card">
    <div class="stage-content">
      <span class="stage-label">STAGE {{ stage }} - {{ title }}</span><br>
      {{ description }}<br>
      {{ subtext }}
    </div>
    <div class="stage-image-wrapper">
      <img :src="image" :alt="`Stage ${stage}`" width="200" height="200" loading="lazy">
    </div>
  </div>
</template>

<script setup>
defineProps({
  stage: {
    type: String,
    required: true
  },
  title: {
    type: String,
    required: true
  },
  description: {
    type: String,
    required: true
  },
  subtext: {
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
.stage-card {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  padding: 15px 0;
}

.stage-content {
  flex: 1;
  font-size: 1rem;
  line-height: 1.6;
}

.stage-label {
  text-align: center;
  color: #0d0862;
  background-color: #ff0;
  padding: 2px 8px;
  font-weight: 600;
}

.stage-image-wrapper {
  flex-shrink: 0;
}

.stage-image-wrapper img {
  width: 200px;
  height: 200px;
  object-fit: cover;
  border-radius: 8px;
}

@media (max-width: 640px) {
  .stage-card {
    flex-direction: column;
    text-align: center;
  }
  
  .stage-image-wrapper img {
    width: 150px;
    height: 150px;
  }
}
</style>
