<template>
  <header class="header">
    <div class="header-content">
      <!-- Logo -->
      <a href="/" class="logo">
        <svg class="logo-icon" viewBox="0 0 80 32" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path fill="#20B1EA" fill-rule="evenodd" d="M74.1138 19.7927H79.5993C78.9095 28.1443 67.359 28.2109 66.3494 21.5882V25.9005H58.3848V21.5415C57.6902 25.8035 55.2516 26.3913 54.1828 26.3883C53.2862 26.3851 51.0886 25.6482 50.2765 23.4015L50.3544 25.8475C50.3708 27.3661 51.3408 28.3272 52.3712 28.4655V31.997L43.0779 32L43.0773 28.4655C43.8578 28.4438 45.1087 27.6781 45.122 25.9737V19.5737C44.8368 21.1827 43.6448 26.386 37.9291 26.386C32.265 26.386 30.9839 20.8912 30.7411 20.0854C29.6831 26.0724 25.7021 26.4023 23.9539 26.3803C20.8139 26.3402 18.9348 24.18 18.8881 24.1324C16.9992 22.2143 16.6357 19.309 16.7118 16.1764C16.7118 15.5461 16.8734 14.3205 16.9299 13.7187C14.8982 15.9015 13.0149 15.6297 10.7798 15.7126L8.90161 15.7094V19.2882C8.89983 20.7282 9.42872 21.5896 11.0362 21.6012V25.9062H0V21.6914C1.6075 21.6795 2.15751 20.7404 2.15572 19.3004V6.53707C2.15602 6.23247 2.08106 4.2585 0.00654421 4.24303V0H11.9158C14.1602 0 15.7564 0.68387 16.8305 1.52986C18.8173 3.09452 19.2135 5.7836 19.3747 7.77482C22.4092 5.13572 29.5983 4.54674 30.8018 12.4459C32.1011 6.42731 36.5366 5.97159 37.5754 5.96743C39.4396 5.96059 42.6239 7.08708 43.6573 10.1319V6.37793H50.1813V8.79334C50.6617 6.97048 52.2713 5.97962 53.9032 5.9701C55.4768 5.96059 58.6998 7.70819 59.527 14.3613V5.50219C59.5196 4.22488 58.7388 3.56541 57.4611 3.57195L57.457 0.0389678H65.0489V14.3672C65.7411 8.01963 69.283 5.98944 72.2647 5.98914C75.2923 5.98855 77.4385 7.67725 78.5383 9.83684C79.9465 12.6003 79.8459 15.5214 79.7611 17.4138L70.5237 17.4162C70.491 17.7788 70.5252 18.3883 70.5534 18.9491C70.6317 20.5206 71.1484 21.9427 72.379 21.9362C73.3808 21.9415 73.9091 20.9897 74.1138 19.7927Z"/>
        </svg>
      </a>

      <!-- Navigation -->
      <nav class="nav" :class="{ 'nav--open': isMenuOpen }">
        <ul class="nav-list">
          <li v-for="item in navItems" :key="item.text">
            <a :href="item.href" class="nav-link">{{ item.text }}</a>
          </li>
        </ul>
      </nav>

      <!-- Actions -->
      <div class="header-actions">
        <button class="header-btn" aria-label="Search">
          <i class="fas fa-search"></i>
        </button>
        <a href="#" class="subscribe-btn">Health</a>
        <button 
          class="mobile-menu-btn"
          @click="$emit('toggle-menu')"
          aria-label="Menu"
        >
          <i class="fas fa-bars"></i>
        </button>
      </div>
    </div>
  </header>
</template>

<script setup>
defineProps({
  isMenuOpen: {
    type: Boolean,
    default: false
  }
})

defineEmits(['toggle-menu'])

const navItems = [
  { text: 'Entertainment', href: '#' },
  { text: 'Crime', href: '#' },
  { text: 'Human Interest', href: '#' },
  { text: 'Lifestyle', href: '#' },
  { text: 'Royals', href: '#' },
  { text: 'StyleWatch', href: '#' },
  { text: 'Cyber Monday', href: '#' }
]
</script>

<style scoped>
.header {
  background-color: white;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
  position: sticky;
  top: 0;
  z-index: 1000;
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 15px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
}

.logo-icon {
  width: 80px;
  height: 32px;
}

.nav {
  display: flex;
  align-items: center;
}

.nav-list {
  display: flex;
  gap: 30px;
  list-style: none;
}

.nav-link {
  color: var(--text-dark);
  font-weight: 500;
  transition: color 0.3s;
}

.nav-link:hover {
  color: var(--primary-color);
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 15px;
}

.header-btn {
  background: none;
  border: none;
  cursor: pointer;
  color: var(--text-dark);
  font-size: 18px;
  padding: 8px;
  transition: color 0.3s;
}

.header-btn:hover {
  color: var(--primary-color);
}

.subscribe-btn {
  background-color: var(--primary-color);
  color: white;
  padding: 8px 20px;
  border-radius: 20px;
  font-weight: 600;
  font-size: 14px;
  text-decoration: none;
  transition: background-color 0.3s;
}

.subscribe-btn:hover {
  background-color: var(--secondary-color);
}

.mobile-menu-btn {
  display: none;
  background: none;
  border: none;
  font-size: 24px;
  cursor: pointer;
  color: var(--text-dark);
}

/* Responsive */
@media (max-width: 968px) {
  .nav {
    display: none;
  }
  
  .nav--open {
    display: block;
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    background: white;
    box-shadow: 0 5px 10px rgba(0, 0, 0, 0.1);
    padding: 20px;
  }
  
  .nav--open .nav-list {
    flex-direction: column;
    gap: 15px;
  }
  
  .mobile-menu-btn {
    display: block;
  }
  
  .header-content {
    padding: 12px 20px;
  }
}

@media (max-width: 480px) {
  .subscribe-btn {
    display: none;
  }
}
</style>
