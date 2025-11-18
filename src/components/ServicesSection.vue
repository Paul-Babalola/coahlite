<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const hoveredCard = ref(null);
const scrollContainer = ref(null);
const currentSlide = ref(0);
const isAutoScrolling = ref(true);
const autoScrollInterval = ref(null);

// Duplicate services for infinite scroll
const services = ref([
  {
    id: "sme",
    badge: "SME",
    title: "SME Solutions: Streamlined Business Delivery",
    description:
      "At CoahLite, we empower small and medium-sized businesses to deliver excellence—fast, reliable, and seamless. From pickup to doorstep, we handle every mile with precision. Simple sign-up, lightning-fast deliveries. Just results",
    class: "sme",
  },
  {
    id: "individuals",
    badge: "Personal",
    title: "Personal Delivery: Fast & Affordable",
    description:
      "Need to send something across town or across borders? CoahLite makes personal deliveries easy, affordable, and fast. From surprise gifts to essential packages, we pick up and drop off with care and speed. Book with no stress and no delays",
    class: "individuals",
  },
  {
    id: "corporate",
    badge: "Corporate",
    title: "Corporate Excellence: Enterprise Logistics",
    description:
      "Your business deserves a logistics partner that works as hard as you do. CoahLite helps corporates streamline deliveries with tailored dispatch solutions, real-time tracking, and reliable support. From daily pickups to bulk shipments, we deliver with excellence. Custom solutions. Fast turnarounds. Zero excuses.",
    class: "corporate",
  },
  {
    id: "global",
    badge: "Global",
    title: "Global Reach: International Shipping Solutions",
    description:
      "We empower businesses of all sizes to expand beyond borders with our reliable global shipping services. From international air cargo to seamless customs clearance. Coahlite connects you to the world swiftly and securely.",
    class: "global-shipping",
  },
  {
    id: "innovation",
    badge: "Innovation",
    title: "CoahLite Innovation: Future of African Delivery",
    description:
      "At CoahLite, innovation never stops. Our Innovation Center is dedicated to continuous learning, tech development, and smarter logistics solutions. We're not just moving packages, we are moving the future of African delivery",
    class: "innovation-center",
  },
  {
    id: "local",
    badge: "Local",
    title: "Local Delivery: Same-Day Solutions",
    description:
      "From standard to express, CoahLite offers a full suite of local delivery options designed for speed, flexibility, and convenience. Same-day or bespoke dispatch.",
    class: "local-delivery",
  },
]);

const duplicatedServices = ref([]);

const setupInfiniteScroll = () => {
  // Create duplicated array for seamless infinite scroll
  duplicatedServices.value = [
    ...services.value,
    ...services.value,
    ...services.value,
  ];
};

const startAutoScroll = () => {
  autoScrollInterval.value = setInterval(() => {
    if (isAutoScrolling.value && scrollContainer.value) {
      nextSlide();
    }
  }, 4000);
};

const stopAutoScroll = () => {
  if (autoScrollInterval.value) {
    clearInterval(autoScrollInterval.value);
    autoScrollInterval.value = null;
  }
};

const nextSlide = () => {
  if (!scrollContainer.value) return;

  const cardWidth = scrollContainer.value.children[0]?.offsetWidth || 0;
  const gap = 20;
  const slideDistance = cardWidth + gap;

  currentSlide.value++;
  scrollContainer.value.scrollTo({
    left: currentSlide.value * slideDistance,
    behavior: "smooth",
  });

  // Reset to beginning when reaching the end of first duplicate
  if (currentSlide.value >= services.value.length) {
    setTimeout(() => {
      currentSlide.value = 0;
      scrollContainer.value.scrollTo({
        left: 0,
        behavior: "auto",
      });
    }, 500);
  }
};

const prevSlide = () => {
  if (!scrollContainer.value) return;

  const cardWidth = scrollContainer.value.children[0]?.offsetWidth || 0;
  const gap = 20;
  const slideDistance = cardWidth + gap;

  if (currentSlide.value > 0) {
    currentSlide.value--;
    scrollContainer.value.scrollTo({
      left: currentSlide.value * slideDistance,
      behavior: "smooth",
    });
  } else {
    // Jump to end of second set for seamless infinite scroll
    currentSlide.value = services.value.length - 1;
    scrollContainer.value.scrollTo({
      left: currentSlide.value * slideDistance,
      behavior: "auto",
    });
  }
};

const handleMouseEnter = () => {
  isAutoScrolling.value = false;
  stopAutoScroll();
};

const handleMouseLeave = () => {
  isAutoScrolling.value = true;
  startAutoScroll();
};

onMounted(() => {
  setupInfiniteScroll();
  startAutoScroll();
});

onUnmounted(() => {
  stopAutoScroll();
});
</script>

<template>
  <section class="services" id="services">
    <div class="services-container">
      <h2 class="section-title">Our Services</h2>

      <div
        class="services-slider"
        @mouseenter="handleMouseEnter"
        @mouseleave="handleMouseLeave"
      >
        <!-- Navigation Buttons -->
        <button
          class="nav-btn prev-btn"
          @click="prevSlide"
          aria-label="Previous services"
        >
          <svg
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
          >
            <polyline points="15,18 9,12 15,6"></polyline>
          </svg>
        </button>

        <button
          class="nav-btn next-btn"
          @click="nextSlide"
          aria-label="Next services"
        >
          <svg
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
          >
            <polyline points="9,18 15,12 9,6"></polyline>
          </svg>
        </button>

        <!-- Services Grid -->
        <div class="services-scroll-container" ref="scrollContainer">
          <div class="services-grid">
            <div
              v-for="(service, index) in duplicatedServices"
              :key="`${service.id}-${index}`"
              class="service-card"
              :class="service.class"
              @mouseenter="hoveredCard = `${service.id}-${index}`"
              @mouseleave="hoveredCard = null"
            >
              <div class="card-background"></div>
              <div class="card-content">
                <div class="service-badge">{{ service.badge }}</div>
                <h3 class="service-title">{{ service.title }}</h3>
                <div
                  class="service-overlay"
                  :class="{ visible: hoveredCard === `${service.id}-${index}` }"
                >
                  <p class="service-description">{{ service.description }}</p>
                  <!-- <button class="read-more-btn">
                    <span class="btn-icon">+</span>
                    <span class="btn-text">
                      <span class="btn-line-1">Read more</span>
                      <span class="btn-line-2">about this service</span>
                    </span>
                  </button> -->
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* Services Section */
.services {
  padding: 80px 0;
  background: #f8f9fa;
  font-family: "Roobert", -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
}

.services-container {
  max-width: 1440px;
  margin: 0 auto;
  padding: 0 40px;
}

.section-title {
  font-size: clamp(2rem, 4vw, 2.5rem);
  font-weight: 700;
  text-align: center;
  margin-bottom: 4rem;
  color: #1a1a1a;
}

.services-slider {
  position: relative;
  overflow: hidden;
  border-radius: 16px;
}

/* Navigation Buttons */
.nav-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  z-index: 10;
  background: rgba(255, 255, 255, 0.9);
  border: none;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(10px);
  touch-action: manipulation;
}

.nav-btn:hover {
  background: rgba(255, 255, 255, 1);
  transform: translateY(-50%) scale(1.1);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.15);
}

.nav-btn svg {
  width: 20px;
  height: 20px;
  color: #333;
}

.prev-btn {
  left: 20px;
}

.next-btn {
  right: 20px;
}

.services-scroll-container {
  overflow: hidden;
  scroll-behavior: smooth;
}

.services-grid {
  display: flex;
  gap: 20px;
  transition: transform 0.5s ease;
}

.service-card {
  position: relative;
  flex-shrink: 0;
  width: calc(25% - 15px);
  min-height: 480px;
  border-radius: 16px;
  overflow: hidden;
  cursor: pointer;
  transition: all 0.4s ease;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
}

.service-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.2);
}

.card-background {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

/* Background Images for Each Card */
.service-card.sme .card-background {
  background-image: url("/src/assets/sme.jpg"),
    linear-gradient(135deg, rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.7));
  background-blend-mode: overlay;
}

.service-card.individuals .card-background {
  background-image: url("/src/assets/door.jpg"),
    linear-gradient(135deg, rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.7));
  background-blend-mode: overlay;
  background-position: right;
}

.service-card.corporate .card-background {
  background-image: url("/src/assets/corporate.png"),
    linear-gradient(135deg, rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.7));
  background-blend-mode: overlay;
}

.service-card.global-shipping .card-background {
  background-image: url("/src/assets/global.jpg"),
    linear-gradient(135deg, rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.7));
  background-blend-mode: overlay;
}

.service-card.innovation-center .card-background {
  background-image: url("/src/assets/innovate.jpg"),
    linear-gradient(135deg, rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.7));
  background-blend-mode: overlay;
}

.service-card.local-delivery .card-background {
  background-image: url("/src/assets/local.jpg"),
    linear-gradient(135deg, rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.7));
  background-blend-mode: overlay;
}

.card-content {
  position: relative;
  height: 100%;
  padding: 2.5rem 2rem;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  background: linear-gradient(180deg, transparent 0%, rgba(0, 0, 0, 0.8) 100%);
  color: white;
  z-index: 1;
}

.service-badge {
  background: rgba(255, 255, 255, 0.2);
  color: white;
  padding: 0.4rem 0.8rem;
  border-radius: 4px;
  font-size: 0.7rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  align-self: flex-start;
  margin-bottom: 1.5rem;
  backdrop-filter: blur(10px);
}

.service-title {
  font-size: clamp(1.2rem, 2.5vw, 1.4rem);
  font-weight: 700;
  margin-bottom: 1rem;
  color: white;
  line-height: 1.3;
}

.service-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    135deg,
    rgba(204, 0, 0, 0.7),
    rgba(204, 0, 0, 0.8)
  );
  padding: 2rem 1.5rem;
  display: flex;
  flex-direction: column;
  justify-content: center;
  opacity: 0;
  transform: translateY(10px);
  transition: all 0.4s ease;
  backdrop-filter: blur(10px);
  border-radius: 16px;
}

.service-overlay.visible {
  opacity: 1;
  transform: translateY(0);
}

.service-description {
  color: rgba(255, 255, 255, 0.9);
  font-size: 0.9rem;
  line-height: 1.6;
  margin-bottom: 2rem;
}

.read-more-btn {
  display: inline-flex;
  align-items: center;
  gap: 1rem;
  background: none;
  border: none;
  color: white;
  font-size: 0.8rem;
  cursor: pointer;
  padding: 0;
  transition: all 0.3s ease;
  display: none;
}

.read-more-btn:hover {
  transform: translateX(5px);
}

.btn-icon {
  width: 35px;
  height: 35px;
  background: rgba(128, 90, 213, 0.8);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
  font-weight: 300;
  flex-shrink: 0;
}

.btn-text {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  text-align: left;
}

.btn-line-1 {
  font-weight: 600;
  margin-bottom: 0.1rem;
}

.btn-line-2 {
  font-size: 0.7rem;
  opacity: 0.8;
  font-weight: 400;
}

/* Responsive Design */
@media (max-width: 1200px) {
  .service-card {
    width: calc(33.333% - 14px);
    min-height: 450px;
  }
  
  .services-grid {
    gap: 18px;
  }
}

@media (max-width: 900px) {
  .service-card {
    width: calc(50% - 12px);
    min-height: 420px;
  }
  
  .services-grid {
    gap: 16px;
  }
}

@media (max-width: 768px) {
  .services {
    padding: 60px 0;
  }

  .services-container {
    padding: 0 20px;
  }

  .service-card {
    width: calc(60% - 10px);
    min-height: 400px;
  }

  .nav-btn {
    width: 44px;
    height: 44px;
  }

  .nav-btn svg {
    width: 20px;
    height: 20px;
  }

  .prev-btn {
    left: 10px;
  }

  .next-btn {
    right: 10px;
  }
}

@media (max-width: 480px) {
  .service-card {
    width: 85%;
    min-height: 350px;
    margin: 0 auto;
  }

  .services-grid {
    gap: 15px;
    justify-content: center;
  }

  .card-content,
  .service-overlay {
    padding: 1.5rem;
  }

  .service-description {
    font-size: 0.85rem;
  }
}
</style>
