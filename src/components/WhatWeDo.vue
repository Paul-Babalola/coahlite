<template>
  <section class="what-we-do" id="what-we-do">
    <div class="container">
      <h2 class="section-title">What We Do</h2>

      <!-- Combined Section with Art and Accordion -->
      <div class="main-content">
        <!-- CoahLiteArt Section -->
        <div class="coahliteart-section">
          <div class="art-image" ref="artSquare"></div>
        </div>

        <!-- Accordion Section -->
        <div class="accordion-container">
          <div
            v-for="(item, index) in accordionItems"
            :key="index"
            class="accordion-item"
            :class="{ active: activeIndex === index }"
            @click="toggleAccordion(index)"
          >
            <div class="accordion-header">
              <h3 class="accordion-title">{{ item.title }}</h3>
              <div class="accordion-icon">
                <svg
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  :class="{ rotated: activeIndex === index }"
                >
                  <polyline points="6,9 12,15 18,9"></polyline>
                </svg>
              </div>
            </div>
            <div
              class="accordion-content"
              :class="{ expanded: activeIndex === index }"
            >
              <p>{{ item.content }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from "vue";

const activeIndex = ref(0);
const artSquare = ref(null);

const accordionItems = ref([
  {
    title: "Door-to-Door Delivery Services",
    content:
      "We provide door-to-door delivery services within Lagos and across Africa, ensuring goods are picked up and delivered on time with real-time tracking and customer support.",
  },
  {
    title: "Solving Everyday Delivery Challenges",
    content:
      "Our service is designed to solve the everyday challenges customers face when sending or receiving items. We work with trained riders, efficient route planning, and a digital platform that allows customers to book, track, and manage deliveries easily.",
  },
  {
    title: "Comprehensive Delivery Solutions",
    content:
      "Whether it's documents, parcels, e-commerce orders, personal items, or business logistics, CoahLite offers a smooth and dependable delivery experience.",
  },
  {
    title: "Technology-Driven Logistics",
    content:
      "We aim to make delivery simple, safe, and stress-free by combining human support with technology-driven logistics solutions.",
  },
]);

const toggleAccordion = (index) => {
  activeIndex.value = activeIndex.value === index ? -1 : index;
};

const observeArtSquare = () => {
  if (!artSquare.value) return;

  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add("animate-in");
          observer.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.2 }
  );

  observer.observe(artSquare.value);
};

onMounted(() => {
  observeArtSquare();
});
</script>

<style scoped>
.container {
  max-width: 1440px;
  margin: 0 auto;
  padding: 0 40px;
}

.what-we-do {
  padding: 80px 0 40px 0;
  background: white;
  font-family: "Roobert", -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
}

.section-title {
  font-size: clamp(2rem, 4vw, 2.5rem);
  font-weight: 700;
  text-align: center;
  margin-bottom: 4rem;
  color: #1a1a1a;
}

/* Main Content Layout */
.main-content {
  display: grid;
  grid-template-columns: minmax(300px, 400px) 1fr;
  gap: 4rem;
  align-items: start;
}

.accordion-container {
  width: 100%;
}

.accordion-item {
  border: 1px solid rgba(0, 0, 0, 0.1);
  border-radius: 12px;
  margin-bottom: 1rem;
  overflow: hidden;
  transition: all 0.3s ease;
  cursor: pointer;
}

.accordion-item:hover {
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.accordion-item.active {
  border-color: #cc0000;
  box-shadow: 0 4px 20px rgba(204, 0, 0, 0.1);
}

.accordion-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 2rem;
  background: rgba(248, 249, 250, 0.5);
  transition: all 0.3s ease;
  min-height: 44px;
}

.accordion-item.active .accordion-header {
  background: rgba(204, 0, 0, 0.05);
}

.accordion-title {
  font-size: 1.1rem;
  font-weight: 600;
  color: #1a1a1a;
  margin: 0;
}

.accordion-icon {
  color: #cc0000;
  transition: transform 0.3s ease;
}

.accordion-icon svg {
  width: 20px;
  height: 20px;
  transition: transform 0.3s ease;
}

.accordion-icon svg.rotated {
  transform: rotate(180deg);
}

.accordion-content {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.3s ease;
}

.accordion-content.expanded {
  max-height: 200px;
}

.accordion-content p {
  padding: 0 2rem 2rem 2rem;
  margin: 0;
  color: #555;
  line-height: 1.6;
  font-size: 0.95rem;
}

/* CoahLiteArt Section */
.coahliteart-section {
  display: flex;
  justify-content: flex-start;
}

.art-image {
  width: min(400px, 90vw);
  height: min(400px, 90vw);
  background-image: url("/src/assets/coahliteart.png");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  border-radius: 16px;
  transition: all 0.3s ease;
  transform: translateX(-50px);
  opacity: 0;
  animation-fill-mode: forwards;
}

.art-image.animate-in {
  animation: slideInFromLeft 1.2s cubic-bezier(0.4, 0, 0.2, 1) forwards;
}

/* .art-image:hover {
  transform: translateY(-8px) scale(1.02);
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.25);
} */

@keyframes slideInFromLeft {
  0% {
    transform: translateX(-100px);
    opacity: 0;
  }
  100% {
    transform: translateX(0);
    opacity: 1;
  }
}

/* Responsive Design */
@media (max-width: 1200px) {
  .main-content {
    grid-template-columns: minmax(280px, 350px) 1fr;
    gap: 3rem;
  }
  
  .art-image {
    width: min(350px, 85vw);
    height: min(350px, 85vw);
  }
}

@media (max-width: 1024px) {
  .main-content {
    grid-template-columns: 1fr;
    gap: 3rem;
  }

  .coahliteart-section {
    justify-content: center;
  }
  
  .art-image {
    width: min(380px, 90vw);
    height: min(380px, 90vw);
  }
}

@media (max-width: 768px) {
  .what-we-do {
    padding: 60px 0;
  }

  .container {
    padding: 0 20px;
  }

  .section-title {
    font-size: 2rem;
    margin-bottom: 3rem;
  }

  .main-content {
    gap: 2rem;
  }

  .accordion-header {
    padding: 1.25rem 1.5rem;
  }

  .accordion-title {
    font-size: 1rem;
  }

  .accordion-content p {
    padding: 0 1.5rem 1.5rem 1.5rem;
    font-size: 0.9rem;
  }

  .art-image {
    width: 320px;
    height: 320px;
  }
}

@media (max-width: 480px) {
  .section-title {
    font-size: 1.75rem;
    margin-bottom: 2rem;
  }

  .art-image {
    width: 280px;
    height: 280px;
  }
}
</style>
