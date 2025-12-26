<template>
  <div class="related-article">
    <img :src="image" :alt="title" class="related-thumbnail" loading="lazy">
    <div class="related-content">
      <h4><a :href="href">{{ title }}</a></h4>
      <div class="related-date">{{ date }}</div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  title: {
    type: String,
    required: true
  },
  image: {
    type: String,
    required: true
  },
  date: {
    type: String,
    required: true
  },
  href: {
    type: String,
    default: '#'
  }
})
</script>

<style scoped>
.related-article {
  display: flex;
  gap: 15px;
  padding-bottom: 15px;
  margin-bottom: 15px;
  border-bottom: 1px solid var(--border-color);
}

.related-article:last-child {
  padding-bottom: 0;
  margin-bottom: 0;
  border-bottom: none;
}

.related-thumbnail {
  width: 80px;
  height: 80px;
  object-fit: cover;
  border-radius: 8px;
  flex-shrink: 0;
}

.related-content {
  flex: 1;
}

.related-content h4 {
  font-size: 0.95rem;
  line-height: 1.4;
  margin-bottom: 8px;
}

.related-content a {
  color: var(--text-dark);
  transition: color 0.3s ease;
}

.related-content a:hover {
  color: var(--primary-color);
}

.related-date {
  font-size: 0.8rem;
  color: var(--text-light);
}
</style>
