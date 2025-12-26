<template>
  <div class="comments-section" :id="id">
    <h3 class="comments-title">Comments ({{ comments.length }})</h3>
    
    <div class="comment-form">
      <h4>Leave a Comment</h4>
      <form @submit.prevent="submitComment">
        <input 
          type="text" 
          v-model="newComment.name"
          placeholder="Your name"
          required
          class="comment-input"
        >
        <textarea 
          v-model="newComment.text"
          placeholder="Write your comment..."
          required
          rows="4"
          class="comment-textarea"
        ></textarea>
        <button type="submit" class="comment-submit">Post Comment</button>
      </form>
    </div>
    
    <div class="comments-list">
      <div 
        v-for="comment in comments" 
        :key="comment.id"
        class="comment-item"
      >
        <div class="comment-avatar">
          <i class="fas fa-user"></i>
        </div>
        <div class="comment-body">
          <div class="comment-header">
            <span class="comment-author">{{ comment.name }}</span>
            <span class="comment-date">{{ comment.date }}</span>
          </div>
          <p class="comment-text">{{ comment.text }}</p>
          <div class="comment-actions">
            <button class="comment-action" @click="likeComment(comment.id)">
              <i class="far fa-thumbs-up"></i> {{ comment.likes }}
            </button>
            <button class="comment-action">
              <i class="far fa-comment"></i> Reply
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

defineProps({
  id: {
    type: String,
    default: 'comments'
  }
})

const comments = ref([
  {
    id: 1,
    name: 'Robert M.',
    date: 'December 24, 2025',
    text: 'This information was incredibly helpful. I\'ve been dealing with these symptoms for months and didn\'t know what to do. Thank you for sharing this.',
    likes: 24
  },
  {
    id: 2,
    name: 'William T.',
    date: 'December 23, 2025',
    text: 'Finally, some real information about prostate health that makes sense. I\'m definitely going to look into this more.',
    likes: 18
  },
  {
    id: 3,
    name: 'George H.',
    date: 'December 22, 2025',
    text: 'I\'ve tried so many things over the years. Hope this approach works better than the others.',
    likes: 12
  },
  {
    id: 4,
    name: 'David L.',
    date: 'December 21, 2025',
    text: 'The stages explanation really helped me understand where I might be. Going to my doctor next week to discuss options.',
    likes: 31
  },
  {
    id: 5,
    name: 'Michael R.',
    date: 'December 20, 2025',
    text: 'At 67, I thought I just had to accept these problems. This article gave me hope that there might be solutions.',
    likes: 27
  }
])

const newComment = reactive({
  name: '',
  text: ''
})

const submitComment = () => {
  if (newComment.name && newComment.text) {
    comments.value.unshift({
      id: Date.now(),
      name: newComment.name,
      date: new Date().toLocaleDateString('en-US', { 
        year: 'numeric', 
        month: 'long', 
        day: 'numeric' 
      }),
      text: newComment.text,
      likes: 0
    })
    newComment.name = ''
    newComment.text = ''
  }
}

const likeComment = (id) => {
  const comment = comments.value.find(c => c.id === id)
  if (comment) {
    comment.likes++
  }
}
</script>

<style scoped>
.comments-section {
  margin-top: 50px;
  padding: 30px;
  background-color: var(--bg-light);
  border-radius: 10px;
}

.comments-title {
  font-size: 1.5rem;
  color: var(--secondary-color);
  margin-bottom: 30px;
  padding-bottom: 15px;
  border-bottom: 2px solid var(--primary-color);
}

.comment-form {
  background-color: #fff;
  padding: 25px;
  border-radius: 10px;
  margin-bottom: 30px;
}

.comment-form h4 {
  margin-bottom: 20px;
  color: var(--secondary-color);
}

.comment-input,
.comment-textarea {
  width: 100%;
  padding: 12px 15px;
  border: 1px solid var(--border-color);
  border-radius: 5px;
  font-size: 1rem;
  font-family: inherit;
  margin-bottom: 15px;
  transition: border-color 0.3s ease;
}

.comment-input:focus,
.comment-textarea:focus {
  outline: none;
  border-color: var(--primary-color);
}

.comment-textarea {
  resize: vertical;
  min-height: 100px;
}

.comment-submit {
  background-color: var(--primary-color);
  color: #fff;
  border: none;
  padding: 12px 30px;
  border-radius: 5px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.comment-submit:hover {
  background-color: var(--secondary-color);
}

.comments-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.comment-item {
  display: flex;
  gap: 15px;
  background-color: #fff;
  padding: 20px;
  border-radius: 10px;
}

.comment-avatar {
  width: 50px;
  height: 50px;
  background-color: var(--primary-color);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.comment-avatar i {
  color: #fff;
  font-size: 1.2rem;
}

.comment-body {
  flex: 1;
}

.comment-header {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 10px;
}

.comment-author {
  font-weight: 600;
  color: var(--secondary-color);
}

.comment-date {
  font-size: 0.85rem;
  color: var(--text-light);
}

.comment-text {
  color: var(--text-dark);
  line-height: 1.6;
  margin-bottom: 15px;
}

.comment-actions {
  display: flex;
  gap: 20px;
}

.comment-action {
  background: none;
  border: none;
  color: var(--text-light);
  font-size: 0.9rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 5px;
  transition: color 0.3s ease;
}

.comment-action:hover {
  color: var(--primary-color);
}

@media (max-width: 640px) {
  .comments-section {
    padding: 20px;
  }
  
  .comment-item {
    flex-direction: column;
  }
  
  .comment-avatar {
    width: 40px;
    height: 40px;
  }
  
  .comment-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 5px;
  }
}
</style>
