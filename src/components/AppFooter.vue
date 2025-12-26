<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-content">
        <div class="footer-section">
          <h4>About Us</h4>
          <ul>
            <li><a href="#">About HealthCarePM</a></li>
            <li><a href="#">Editorial Policy</a></li>
            <li><a href="#">Privacy Policy</a></li>
            <li><a href="#">Terms of Service</a></li>
            <li><a href="#">Advertise</a></li>
            <li><a href="#">Careers</a></li>
          </ul>
        </div>
        
        <div class="footer-section">
          <h4>Health Topics</h4>
          <ul>
            <li><a href="#">Men's Health</a></li>
            <li><a href="#">Prostate Health</a></li>
            <li><a href="#">Urinary Health</a></li>
            <li><a href="#">Nutrition</a></li>
            <li><a href="#">Supplements</a></li>
            <li><a href="#">Wellness</a></li>
          </ul>
        </div>
        
        <div class="footer-section">
          <h4>Connect With Us</h4>
          <div class="social-links">
            <a href="#" class="social-link" aria-label="Facebook">
              <i class="fab fa-facebook-f"></i>
            </a>
            <a href="#" class="social-link" aria-label="Twitter">
              <i class="fab fa-twitter"></i>
            </a>
            <a href="#" class="social-link" aria-label="Instagram">
              <i class="fab fa-instagram"></i>
            </a>
            <a href="#" class="social-link" aria-label="YouTube">
              <i class="fab fa-youtube"></i>
            </a>
            <a href="#" class="social-link" aria-label="Pinterest">
              <i class="fab fa-pinterest"></i>
            </a>
          </div>
        </div>

        <div class="footer-section">
          <h4>Newsletter</h4>
          <p>Get the latest health tips delivered to your inbox.</p>
          <form class="newsletter-form" @submit.prevent="handleSubscribe">
            <input type="email" v-model="email" placeholder="Enter your email">
            <button type="submit">Subscribe</button>
          </form>
        </div>
      </div>
      
      <div class="footer-bottom">
        <p>&copy; {{ currentYear }} HealthCarePM. All rights reserved.</p>
        <p class="disclaimer">
          The information provided on this website is for educational purposes only and is not intended 
          as medical advice. Always consult with a qualified healthcare provider.
        </p>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref, computed } from 'vue'

const email = ref('')
const currentYear = computed(() => new Date().getFullYear())

const handleSubscribe = () => {
  if (email.value) {
    alert('Thank you for subscribing!')
    email.value = ''
  }
}
</script>

<style scoped>
.footer {
  background-color: var(--secondary-color);
  color: white;
  margin-top: 60px;
  padding: 50px 0 20px;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 40px;
  margin-bottom: 30px;
}

.footer-section h4 {
  margin-bottom: 20px;
  font-size: 18px;
  color: white;
}

.footer-section ul {
  list-style: none;
}

.footer-section li {
  margin-bottom: 10px;
}

.footer-section a {
  color: rgba(255, 255, 255, 0.8);
  transition: color 0.3s;
}

.footer-section a:hover {
  color: white;
}

.footer-section p {
  color: rgba(255, 255, 255, 0.8);
  font-size: 14px;
  margin-bottom: 15px;
}

.social-links {
  display: flex;
  gap: 15px;
  margin-top: 15px;
}

.social-link {
  width: 40px;
  height: 40px;
  background-color: rgba(255, 255, 255, 0.1);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  transition: background-color 0.3s;
}

.social-link:hover {
  background-color: var(--accent-color);
}

.newsletter-form {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.newsletter-form input {
  padding: 12px;
  border: none;
  border-radius: 5px;
  font-size: 14px;
}

.newsletter-form button {
  padding: 12px;
  background-color: var(--accent-color);
  color: white;
  border: none;
  border-radius: 5px;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.3s;
}

.newsletter-form button:hover {
  background-color: #e55a2b;
}

.footer-bottom {
  text-align: center;
  padding-top: 30px;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  color: rgba(255, 255, 255, 0.7);
}

.footer-bottom p {
  margin-bottom: 10px;
  font-size: 14px;
}

.disclaimer {
  font-size: 12px;
  max-width: 800px;
  margin: 0 auto;
  line-height: 1.5;
}

@media (max-width: 968px) {
  .footer-content {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .footer-content {
    grid-template-columns: 1fr;
    gap: 30px;
  }
  
  .footer {
    padding: 40px 0 20px;
    margin-top: 40px;
  }
}
</style>
