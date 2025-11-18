<script setup>
import NavBar from "./NavBar.vue";
import HeroSection from "./HeroSection.vue";
import WhatWeDo from "./WhatWeDo.vue";
import ValueProposition from "./ValueProposition.vue";
import VisionMission from "./VisionMission.vue";
import ServicesSection from "./ServicesSection.vue";
import AppFooter from "./AppFooter.vue";
</script>

<template>
  <div class="coahlite-landing">
    <NavBar />
    <HeroSection />
    <WhatWeDo />
    <ValueProposition />
    <VisionMission />
    <ServicesSection />
    <AppFooter />
  </div>
</template>

<style scoped>
.coahlite-landing {
  font-family: "Inter", "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  line-height: 1.6;
  color: #333;
  min-height: 100vh;
  overflow-x: hidden;
}

/* Desktop and Large Screens */
@media (min-width: 1441px) {
  .coahlite-landing {
    padding-top: 0;
  }
}

/* Desktop */
@media (min-width: 1025px) and (max-width: 1440px) {
  .coahlite-landing {
    padding-top: 0;
  }
}

/* Tablet Landscape / Small Desktop */
@media (min-width: 769px) and (max-width: 1024px) {
  .coahlite-landing {
    padding-top: 5rem;
  }
}

/* Tablet Portrait / Large Mobile */
@media (min-width: 481px) and (max-width: 768px) {
  .coahlite-landing {
    padding-top: 2rem;
  }
}

/* Mobile Devices */
@media (max-width: 480px) {
  .coahlite-landing {
    padding-top: 3rem;
  }
}

/* Very Small Devices */
@media (max-width: 360px) {
  .coahlite-landing {
    padding-top: 2rem;
  }
}

/* Landscape orientation adjustments for mobile */
@media (max-width: 768px) and (orientation: landscape) {
  .coahlite-landing {
    padding-top: 4rem;
  }
}

/* High DPI display adjustments */
@media (-webkit-min-device-pixel-ratio: 2), (min-resolution: 192dpi) {
  .coahlite-landing {
    /* Ensure crisp rendering on high-DPI displays */
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
  }
}

/* Accessibility: Reduced motion preferences */
@media (prefers-reduced-motion: reduce) {
  .coahlite-landing * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}

/* Dark mode support */
@media (prefers-color-scheme: dark) {
  .coahlite-landing {
    color: #f5f5f5;
  }
}

/* Print styles */
@media print {
  .coahlite-landing {
    padding-top: 0;
    color: black;
    background: white;
  }
}
</style>
