<template>
  <nav class="navbar">
    <div class="nav-container">
      <div class="nav-brand">
        <router-link to="/" @click="scrollToSection('home')" class="logo-link">
          <img src="/src/assets/logo.png" alt="Coahlite" class="logo" />
        </router-link>
      </div>

      <!-- Desktop Menu -->
      <div class="nav-menu">
        <a href="#about" @click="scrollToSection('about')">About us</a>
        <a href="#services" @click="scrollToSection('services')">Our services</a>
        <a href="#what-we-do" @click="scrollToSection('what-we-do')">What we do</a>
        <a href="#contact" @click="scrollToSection('contact')">Contact us</a>
      </div>

      <!-- Hamburger Menu Button -->
      <div
        class="hamburger"
        :class="{ 'is-active': isMenuOpen }"
        @click="toggleMenu"
      >
        <span class="hamburger-line"></span>
        <span class="hamburger-line"></span>
        <span class="hamburger-line"></span>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div class="mobile-menu" :class="{ 'is-open': isMenuOpen }">
      <a href="#about" @click="handleMobileClick('about')">About us</a>
      <a href="#services" @click="handleMobileClick('services')">Our services</a>
      <a href="#what-we-do" @click="handleMobileClick('what-we-do')">What we do</a>
      <a href="#contact" @click="handleMobileClick('contact')">Contact us</a>
    </div>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted, watch, nextTick } from "vue";
import { useRouter, useRoute } from "vue-router";

const isMenuOpen = ref(false);
const router = useRouter();
const route = useRoute();

const scrollToSection = (sectionId) => {
  // If we're not on the home page, navigate to home first
  if (route.name !== 'Home') {
    router.push({ name: 'Home', hash: `#${sectionId}` });
    return;
  }

  if (sectionId === "home") {
    window.scrollTo({ top: 0, behavior: "smooth" });
  } else {
    const element = document.getElementById(sectionId);
    if (element) {
      const navbar = document.querySelector(".navbar");
      const navbarHeight = navbar ? navbar.offsetHeight : 0;
      const elementPosition = element.offsetTop - navbarHeight - 20; // 20px extra offset

      window.scrollTo({
        top: elementPosition,
        behavior: "smooth",
      });
    }
  }
};

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value;
};

const handleMobileClick = (sectionId) => {
  scrollToSection(sectionId);
  isMenuOpen.value = false;
};

const handleClickOutside = (event) => {
  if (!isMenuOpen.value) return;

  // Get the navbar element
  const navbar = event.target.closest(".navbar");

  // If click is outside the navbar, close the menu
  if (!navbar) {
    isMenuOpen.value = false;
  }
};

const handleEscapeKey = (event) => {
  if (event.key === "Escape" && isMenuOpen.value) {
    isMenuOpen.value = false;
  }
};

// Handle hash navigation when route changes
const handleHashScroll = () => {
  if (route.hash && route.name === 'Home') {
    nextTick(() => {
      const sectionId = route.hash.substring(1); // remove #
      const element = document.getElementById(sectionId);
      if (element) {
        const navbar = document.querySelector(".navbar");
        const navbarHeight = navbar ? navbar.offsetHeight : 0;
        const elementPosition = element.offsetTop - navbarHeight - 20;
        
        window.scrollTo({
          top: elementPosition,
          behavior: "smooth",
        });
      }
    });
  }
};

// Watch for route changes
watch(route, handleHashScroll, { immediate: true });

onMounted(() => {
  document.addEventListener("click", handleClickOutside);
  document.addEventListener("keydown", handleEscapeKey);
  handleHashScroll(); // Handle initial load
});

onUnmounted(() => {
  document.removeEventListener("click", handleClickOutside);
  document.removeEventListener("keydown", handleEscapeKey);
});
</script>

<style scoped>
/* Navigation */
.navbar {
  position: fixed;
  top: 10px;
  left: 50%;
  transform: translateX(-50%);
  width: calc(100% - 80px);
  max-width: 1440px;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 30px;
  z-index: 1000;
  padding: 0.5rem 0;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
}

.nav-container {
  max-width: none;
  margin: 0;
  padding: 0 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.nav-brand .logo-link {
  display: block;
  text-decoration: none;
}

.nav-brand .logo {
  height: 40px;
  width: auto;
  transition: transform 0.3s ease;
  cursor: pointer;
}

.nav-brand .logo:hover {
  transform: scale(1.02);
}

.nav-menu {
  display: flex;
  gap: 2rem;
  font-size: 14px;
  font-style: normal;
  font-family: "Roobert", -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
}

.nav-menu a {
  text-decoration: none;
  color: #333;
  font-weight: 500;
  transition: color 0.3s ease;
}

.nav-menu a:hover {
  color: #cc0000;
}

/* Hamburger Menu */
.hamburger {
  display: none;
  flex-direction: column;
  cursor: pointer;
  padding: 8px;
  gap: 4px;
  transition: all 0.3s ease;
}

.hamburger-line {
  width: 20px;
  height: 2px;
  background: #333;
  transition: all 0.3s ease;
  border-radius: 1px;
}

.hamburger.is-active .hamburger-line:nth-child(1) {
  transform: rotate(45deg) translate(5px, 5px);
}

.hamburger.is-active .hamburger-line:nth-child(2) {
  opacity: 0;
}

.hamburger.is-active .hamburger-line:nth-child(3) {
  transform: rotate(-45deg) translate(7px, -6px);
}

/* Mobile Menu */
.mobile-menu {
  display: none;
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 20px 20px 20px 20px;
  padding: 1rem 0;
  margin-top: 8px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  opacity: 0;
  transform: translateY(-10px);
  transition: all 0.3s ease;
}

.mobile-menu.is-open {
  display: block;
  opacity: 1;
  transform: translateY(0);
}

.mobile-menu a {
  display: block;
  padding: 0.75rem 1.5rem;
  text-decoration: none;
  color: #333;
  font-weight: 500;
  font-size: 14px;
  font-family: "Roobert", -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
  transition: all 0.3s ease;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.mobile-menu a:last-child {
  border-bottom: none;
}

.mobile-menu a:hover {
  color: #cc0000;
  background: rgba(204, 0, 0, 0.05);
}

/* Responsive Design */

/* Mobile XS (320-479px) - Very small phones */
@media (max-width: 479px) {
  .navbar {
    width: calc(100% - 40px);
    padding: 0.4rem 0;
  }

  .nav-container {
    padding: 0 16px;
  }

  .nav-brand .logo {
    height: 32px;
  }

  .nav-menu {
    display: none;
  }

  .hamburger {
    display: flex;
    padding: 10px;
    min-width: 44px;
    min-height: 44px;
    justify-content: center;
    align-items: center;
  }

  .mobile-menu {
    margin-top: 6px;
    border-radius: 0 0 16px 16px;
  }

  .mobile-menu a {
    padding: 1rem 1rem;
    min-height: 44px;
    display: flex;
    align-items: center;
  }
}

/* Mobile S (480-767px) - Standard phones */
@media (min-width: 480px) and (max-width: 767px) {
  .navbar {
    width: calc(100% - 60px);
    padding: 0.45rem 0;
  }

  .nav-container {
    padding: 0 20px;
  }

  .nav-brand .logo {
    height: 36px;
  }

  .nav-menu {
    display: none;
  }

  .hamburger {
    display: flex;
    padding: 10px;
    min-width: 44px;
    min-height: 44px;
    justify-content: center;
    align-items: center;
  }

  .mobile-menu a {
    padding: 0.875rem 1.25rem;
    min-height: 48px;
    display: flex;
    align-items: center;
  }
}

/* Tablet Portrait (768-1023px) - Tablets and large phones landscape */
@media (min-width: 768px) and (max-width: 1023px) {
  .navbar {
    width: calc(100% - 70px);
  }

  .nav-container {
    padding: 0 22px;
  }

  .nav-brand .logo {
    height: 42px;
  }

  .nav-menu {
    display: none; /* Keep hamburger for touch devices */
  }

  .hamburger {
    display: flex;
    padding: 10px;
    min-width: 44px;
    min-height: 44px;
    justify-content: center;
    align-items: center;
  }

  .mobile-menu a {
    padding: 1rem 1.5rem;
    min-height: 48px;
    display: flex;
    align-items: center;
    font-size: 15px;
  }
}

/* Tablet Landscape / Small Desktop (1024-1199px) */
@media (min-width: 1024px) and (max-width: 1199px) {
  .nav-brand .logo {
    height: 44px;
  }

  .nav-menu {
    display: flex;
    font-size: 13px;
    gap: 1.5rem;
  }

  .hamburger {
    display: none;
  }
}

/* Desktop (1200-1439px) */
@media (min-width: 1200px) and (max-width: 1439px) {
  .nav-brand .logo {
    height: 44px;
  }

  .nav-menu {
    display: flex;
    font-size: 14px;
    gap: 2rem;
  }

  .hamburger {
    display: none;
  }
}

/* Desktop XL (1440px+) - Large screens */
@media (min-width: 1440px) {
  .nav-container {
    padding: 0 32px;
  }

  .nav-brand .logo {
    height: 46px;
  }

  .nav-menu {
    display: flex;
    font-size: 14px;
    gap: 2.5rem;
  }

  .hamburger {
    display: none;
  }
}
</style>
