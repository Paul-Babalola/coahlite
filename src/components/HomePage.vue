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
}
</style>