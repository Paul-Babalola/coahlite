<script setup>
import { ref } from "vue";

const flippedCards = ref([false, false, false, false]);

const flipCard = (index) => {
  flippedCards.value[index] = !flippedCards.value[index];
};
</script>

<template>
  <section id="vision-mission" class="vision-mission">
    <div class="container">
      <!-- Our Mission Section -->
      <div class="mission-section">
        <div class="section-header">
          <h2 class="section-title">Our Mission & Vision</h2>
        </div>

        <!-- Vision & Mission Section -->
        <div class="vision-mission-section">
          <div class="vm-grid">
            <div class="vm-item">
              <h3 class="vm-title">Mission</h3>
              <p class="vm-description">
                Building to be Africa's number one in tech leading deliveries
                swiftly, securely and seamlessly.
              </p>
            </div>

            <div class="vm-item">
              <h3 class="vm-title">Vision</h3>
              <p class="vm-description">
                Delivery solutions and redefining logistics and powering
                Africa's last mile.
              </p>
            </div>
          </div>
        </div>
      </div>

      <!-- Why CoahLite Section -->
      <div class="why-section">
        <div class="section-header">
          <h2 class="section-title">Why Choose CoahLite?</h2>
        </div>

        <div class="why-grid">
          <div class="flip-card" @click="flipCard(0)">
            <div class="flip-card-inner" :class="{ flipped: flippedCards[0] }">
              <div class="flip-card-front">
                <div class="why-icon">
                  <svg
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                  >
                    <rect width="14" height="20" x="5" y="2" rx="2" ry="2" />
                    <path d="M12 18h.01" />
                  </svg>
                </div>
                <h4 class="why-title">Modern Platform</h4>
                <p class="why-description">
                  Easy booking, real-time tracking, and seamless delivery
                  management
                </p>
                <span class="flip-hint">Click to learn more</span>
              </div>
              <div class="flip-card-back">
                <h4 class="back-title">Modern Platform Features</h4>
                <ul class="back-list">
                  <li>Intuitive mobile app interface</li>
                  <li>Real-time GPS tracking</li>
                  <li>Automated notifications</li>
                  <li>Digital proof of delivery</li>
                  <li>24/7 customer support</li>
                </ul>
                <span class="flip-hint">Click to hide</span>
              </div>
            </div>
          </div>

          <div class="flip-card" @click="flipCard(1)">
            <div class="flip-card-inner" :class="{ flipped: flippedCards[1] }">
              <div class="flip-card-front">
                <div class="why-icon">
                  <svg
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                  >
                    <path d="m11 17 2 2a1 1 0 1 0 3-3" />
                    <path
                      d="m14 14 2.5 2.5a1 1 0 1 0 3-3l-3.88-3.88a3 3 0 0 0-4.24 0l-.88.88a1 1 0 1 1-3-3l2.81-2.81a5.79 5.79 0 0 1 7.06-.87l.47.28a2 2 0 0 0 1.42.25L21 4"
                    />
                    <path d="m21 3 1 11h-2" />
                    <path d="M3 3 2 14l6.5 6.5a1 1 0 1 0 3-3" />
                    <path d="M3 4h8" />
                  </svg>
                </div>
                <h4 class="why-title">Trusted Network</h4>
                <p class="why-description">
                  Growing network of verified riders and reliable carrier
                  partners
                </p>
                <span class="flip-hint">Click to learn more</span>
              </div>
              <div class="flip-card-back">
                <h4 class="back-title">Our Trusted Network</h4>
                <ul class="back-list">
                  <li>Thoroughly vetted riders</li>
                  <li>Background checked partners</li>
                  <li>Insurance coverage included</li>
                  <li>Performance monitoring</li>
                  <li>Community ratings system</li>
                </ul>
                <span class="flip-hint">Click to hide</span>
              </div>
            </div>
          </div>

          <div class="flip-card" @click="flipCard(2)">
            <div class="flip-card-inner" :class="{ flipped: flippedCards[2] }">
              <div class="flip-card-front">
                <div class="why-icon">
                  <svg
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                  >
                    <path d="M12 12m-2 0a2 2 0 1 0 4 0a2 2 0 1 0 -4 0" />
                    <path d="M12 12m-6 0a6 6 0 1 0 12 0a6 6 0 1 0 -12 0" />
                    <path d="M12 12m-10 0a10 10 0 1 0 20 0a10 10 0 1 0 -20 0" />
                  </svg>
                </div>
                <h4 class="why-title">Service Excellence</h4>
                <p class="why-description">
                  Prioritizing speed, security, and customer satisfaction
                </p>
                <span class="flip-hint">Click to learn more</span>
              </div>
              <div class="flip-card-back">
                <h4 class="back-title">Excellence Standards</h4>
                <ul class="back-list">
                  <li>99% on-time delivery rate</li>
                  <li>Secure package handling</li>
                  <li>Temperature-controlled options</li>
                  <li>Fragile item specialists</li>
                  <li>Money-back guarantee</li>
                </ul>
                <span class="flip-hint">Click to hide</span>
              </div>
            </div>
          </div>

          <div class="flip-card" @click="flipCard(3)">
            <div class="flip-card-inner" :class="{ flipped: flippedCards[3] }">
              <div class="flip-card-front">
                <div class="why-icon">
                  <svg
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                  >
                    <circle cx="12" cy="12" r="10" />
                    <path d="M2 12h20" />
                    <path
                      d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"
                    />
                  </svg>
                </div>
                <h4 class="why-title">Pan-African Reach</h4>
                <p class="why-description">
                  Serving individuals, businesses, and brands across Africa
                </p>
                <span class="flip-hint">Click to learn more</span>
              </div>
              <div class="flip-card-back">
                <h4 class="back-title">African Coverage</h4>
                <ul class="back-list">
                  <li>Major cities across Nigeria</li>
                  <li>Cross-border deliveries</li>
                  <li>Rural area connections</li>
                  <li>Local business partnerships</li>
                  <li>Cultural understanding</li>
                </ul>
                <span class="flip-hint">Click to hide</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.container {
  max-width: 1440px;
  margin: 0 auto;
  padding: 0 40px;
}

.vision-mission {
  padding: 120px 0 80px;
  /* background: linear-gradient(135deg, #f8f9fa 0%, #ffffff 100%); */
  font-family: "Roobert", -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
}

/* Section Headers */
.section-header {
  text-align: center;
  margin-bottom: 2rem;
}

.section-title {
  font-size: clamp(2rem, 4vw, 2.5rem);
  font-weight: 700;
  color: #1a1a1a;
  margin-bottom: 1rem;
}

/* Mission Section */
.mission-section {
  margin-bottom: 6rem;
}

.mission-content {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 4rem;
  align-items: start;
}

.mission-text {
  font-size: 1.1rem;
  line-height: 1.8;
  color: #333;
}

.mission-intro {
  font-size: 1.25rem;
  font-weight: 500;
  color: #1a1a1a;
  margin-bottom: 2rem;
}

.mission-description {
  margin-bottom: 1.5rem;
  color: #555;
}

.mission-tagline {
  margin-top: 2.5rem;
  padding: 1.5rem;
  background: rgba(204, 0, 0, 0.05);
  border-left: 4px solid #cc0000;
  border-radius: 8px;
}

.tagline-text {
  color: #cc0000;
  font-size: 1.1rem;
  margin: 0;
}

.mission-visual {
  display: flex;
  justify-content: center;
}

.mission-card {
  background: white;
  padding: 2rem;
  border-radius: 16px;
  text-align: center;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.card-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #cc0000;
}

.card-icon svg {
  width: 3rem;
  height: 3rem;
  stroke: #cc0000;
}

.card-title {
  font-size: 1.25rem;
  font-weight: 600;
  color: #1a1a1a;
  margin-bottom: 0.75rem;
}

.card-description {
  color: #666;
  font-size: 0.95rem;
  line-height: 1.6;
}

/* Vision & Mission Section */
.vision-mission-section {
  margin-bottom: 6rem;
  padding: 1rem 0;
}

.vm-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6rem;
  max-width: 1000px;
  margin: 0 auto;
}

.vm-item {
  text-align: left;
}

.vm-title {
  font-size: clamp(1.5rem, 3vw, 2rem);
  font-weight: 700;
  color: #1a1a1a;
  margin-bottom: 1rem;
  position: relative;
}

.vm-title::after {
  content: "";
  position: absolute;
  bottom: -0.5rem;
  left: 0;
  width: 3rem;
  height: 3px;
  background: #cc0000;
  border-radius: 2px;
}

.vm-description {
  font-size: clamp(1rem, 2vw, 1.1rem);
  line-height: 1.7;
  color: #555;
  font-weight: 400;
}

/* Why Section */
.why-section {
  margin-bottom: 2rem;
}

.why-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
}

/* Flip Card Styles */
.flip-card {
  background: transparent;
  width: 100%;
  min-height: 280px;
  perspective: 1000px;
  cursor: pointer;
  touch-action: manipulation;
}

.flip-card-inner {
  position: relative;
  width: 100%;
  height: 100%;
  text-align: center;
  transition: transform 0.6s;
  transform-style: preserve-3d;
}

.flip-card-inner.flipped {
  transform: rotateY(180deg);
}

.flip-card-front,
.flip-card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 2rem;
  border-radius: 16px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  transition: box-shadow 0.3s ease;
}

.flip-card-front {
  background: rgba(255, 255, 255, 0.9);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.flip-card-back {
  background: linear-gradient(135deg, #cc0000 0%, #ff4444 100%);
  color: white;
  transform: rotateY(180deg);
}

.flip-card:hover .flip-card-front {
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.15);
}

.flip-card:hover .flip-card-back {
  box-shadow: 0 12px 40px rgba(204, 0, 0, 0.3);
}

.why-icon {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  color: #cc0000;
}

.why-icon svg {
  width: 2.5rem;
  height: 2.5rem;
  stroke: #cc0000;
}

.why-title {
  font-size: 1.25rem;
  font-weight: 600;
  color: #1a1a1a;
  margin-bottom: 0.75rem;
}

.why-description {
  color: #666;
  font-size: 0.95rem;
  line-height: 1.6;
  margin-bottom: 1rem;
}

.flip-hint {
  font-size: 0.8rem;
  color: #cc0000;
  font-weight: 500;
  margin-top: auto;
}

.flip-card-back .flip-hint {
  color: rgba(255, 255, 255, 0.8);
}

.back-title {
  font-size: 1.25rem;
  font-weight: 600;
  color: white;
  margin-bottom: 1.5rem;
}

.back-list {
  list-style: none;
  padding: 0;
  margin: 0;
  text-align: left;
  width: 100%;
}

.back-list li {
  padding: 0.5rem 0;
  padding-left: 1.5rem;
  position: relative;
  color: rgba(255, 255, 255, 0.9);
  font-size: 0.9rem;
}

.back-list li::before {
  content: "✓";
  position: absolute;
  left: 0;
  color: white;
  font-weight: bold;
}

/* Responsive Design */
@media (max-width: 1024px) {
  .mission-content {
    grid-template-columns: 1fr;
    gap: 3rem;
  }

  .vm-grid {
    grid-template-columns: 1fr;
    gap: 3rem;
  }

  .why-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .flip-card {
    min-height: 260px;
  }
}

@media (max-width: 768px) {
  .vision-mission {
    padding: 100px 0 60px;
  }

  .container {
    padding: 0 20px;
  }

  .section-title {
    font-size: 2rem;
  }

  .mission-intro {
    font-size: 1.1rem;
  }

  .mission-text {
    font-size: 1rem;
  }

  .mission-section,
  .vision-mission-section {
    margin-bottom: 4rem;
  }

  .vm-grid {
    gap: 2rem;
  }

  .vm-title {
    font-size: 1.5rem;
  }

  .vm-description {
    font-size: 1rem;
  }

  .mission-card {
    padding: 2rem 1.5rem;
  }

  .flip-card {
    min-height: 240px;
  }

  .flip-card-front,
  .flip-card-back {
    padding: 1.5rem;
  }

  .why-icon {
    font-size: 2rem;
  }
}

@media (max-width: 480px) {
  .section-header {
    margin-bottom: 3rem;
  }

  .mission-tagline {
    padding: 1.25rem;
  }

  .tagline-text {
    font-size: 1rem;
  }
}
</style>
