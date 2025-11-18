<template>
  <section class="hero" id="home">
    <!-- Screen 1: Company Description -->
    <div
      class="hero-screen screen-1"
      :class="{
        active: currentScreen === 1,
        transitioning: isTransitioning,
      }"
      v-show="currentScreen === 1"
    >
      <div class="hero-container">
        <div class="hero-content">
          <div class="hero-badge">
            <span class="sparkle">Delivery Excellence</span>
          </div>
          <h1 class="hero-title">
            Swift & Secure
            <span class="highlight-bold">Delivery Solutions</span>
            <span class="subtitle">Across Nigeria</span>
          </h1>

          <p class="hero-description">
            From door-to-door deliveries to business logistics, we create
            personalized delivery solutions that fit your needs and timeline.
            Experience seamless shipping across Nigeria with real-time tracking
            and dedicated support.
          </p>

          <div class="hero-stats">
            <div class="stats-item">
              <div class="stats-avatar-group">
                <div class="avatar">👤</div>
                <div class="avatar">👤</div>
                <div class="avatar">👤</div>
              </div>
              <span class="stats-text"
                >Trusted by businesses across Nigeria</span
              >
            </div>
          </div>
          <!-- 
          <button class="cta-button primary-cta" @click="triggerTransition">
            Get Started
          </button> -->
        </div>

        <div class="hero-image">
          <img
            src="/src/assets/screen1.png"
            alt="CoahLite Delivery"
            class="hero-visual"
          />
        </div>
      </div>
    </div>

    <!-- Screen 2: App Download -->
    <div
      class="hero-screen screen-2"
      :class="{
        active: currentScreen === 2,
        transitioning: isTransitioning,
      }"
      v-show="currentScreen === 2"
    >
      <div class="hero-container">
        <div class="hero-content">
          <div class="hero-badge app-badge">
            <span class="sparkle">CoahLite helps to</span>
          </div>
          <h1 class="hero-title app-title">
            Get Your Package
            <span class="highlight-bold">Moving</span>
          </h1>

          <p class="hero-description app-description">
            With lightning-fast delivery, real-time tracking, an app, tools &
            support, to book, track & deliver. CoahLite is the smartest way.
          </p>

          <!-- App Download Section -->
          <div class="app-download-section">
            <div class="download-buttons">
              <a
                href="https://play.google.com/store/apps/details?id=com.coahlite.user&pcampaignid=web_share"
                target="_blank"
                class="download-btn google-play"
              >
                <div class="btn-content">
                  <img
                    src="/src/assets/googleplay.png"
                    alt="Google Play"
                    class="btn-icon"
                  />
                  <div class="btn-text">
                    <span class="btn-label">Get it on</span>
                    <span class="btn-store">Google Play</span>
                  </div>
                </div>
              </a>
              <a
                href="https://apps.apple.com/gb/app/coah-lite-user/id6746933990"
                target="_blank"
                class="download-btn app-store"
              >
                <div class="btn-content">
                  <img
                    src="/src/assets/appstore.png"
                    alt="App Store"
                    class="btn-icon"
                  />
                  <div class="btn-text">
                    <span class="btn-label">Download on the</span>
                    <span class="btn-store">App Store</span>
                  </div>
                </div>
              </a>
            </div>
          </div>

          <!-- <button class="cta-button secondary-cta" @click="triggerTransition">
            Learn More About Our Services
          </button> -->
        </div>

        <div class="hero-image">
          <div class="app-mockup">
            <div class="phone-frame">
              <video
                src="/src/assets/phone.mp4"
                autoplay
                loop
                muted
                class="phone-content"
              ></video>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Bike Transition Animation -->
    <div class="bike-transition" :class="{ active: isTransitioning }">
      <img
        src="/src/assets/bikecoahlite.png"
        alt="CoahLite Delivery Bike"
        class="bike-image"
      />
    </div>

    <!-- Dot Controls -->
    <div class="dot-controls">
      <button
        class="dot-btn"
        :class="{ active: currentScreen === 1 }"
        @click="switchToScreen(1)"
        :disabled="isTransitioning"
        aria-label="Screen 1 - About Us"
      ></button>
      <button
        class="dot-btn"
        :class="{ active: currentScreen === 2 }"
        @click="switchToScreen(2)"
        :disabled="isTransitioning"
        aria-label="Screen 2 - Download App"
      ></button>
    </div>

    <!-- Progress Indicator -->
    <div class="progress-indicator">
      <div class="progress-bar" :style="{ width: progressWidth + '%' }"></div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const currentScreen = ref(1);
const isTransitioning = ref(false);
const progressWidth = ref(0);
const autoSwitchInterval = ref(null);
const progressInterval = ref(null);
const lastTransitionTime = ref(0);

// Auto-switch screens every 15 seconds
const AUTO_SWITCH_DURATION = 15000; // 15 seconds
const TRANSITION_DURATION = 3000; // 3 seconds for bike transition

const startAutoSwitch = () => {
  // Start progress animation
  progressWidth.value = 0;
  progressInterval.value = setInterval(() => {
    if (progressWidth.value < 100) {
      progressWidth.value += 100 / (AUTO_SWITCH_DURATION / 100);
    }
  }, 100);

  // Set auto switch timer
  autoSwitchInterval.value = setTimeout(() => {
    triggerTransition();
  }, AUTO_SWITCH_DURATION);
};

const doTransition = (toScreen) => {
  if (isTransitioning.value || currentScreen.value === toScreen) return;

  // Prevent rapid duplicate transitions
  const now = Date.now();
  if (now - lastTransitionTime.value < TRANSITION_DURATION + 500) return;
  lastTransitionTime.value = now;

  // Clear existing timers
  if (autoSwitchInterval.value) {
    clearTimeout(autoSwitchInterval.value);
    autoSwitchInterval.value = null;
  }
  if (progressInterval.value) {
    clearInterval(progressInterval.value);
    progressInterval.value = null;
  }

  // Start transition
  isTransitioning.value = true;

  // Change screen after bike has traveled most of the way (2 seconds into bike animation)
  setTimeout(() => {
    currentScreen.value = toScreen;
  }, 2000);

  // End transition after bike animation
  setTimeout(() => {
    isTransitioning.value = false;
    startAutoSwitch();
  }, TRANSITION_DURATION);
};

const triggerTransition = () => {
  const nextScreen = currentScreen.value === 1 ? 2 : 1;
  doTransition(nextScreen);
};

const switchToScreen = (screenNumber) => {
  if (isTransitioning.value || currentScreen.value === screenNumber) return;
  doTransition(screenNumber);
};

onMounted(() => {
  startAutoSwitch();
});

onUnmounted(() => {
  if (autoSwitchInterval.value) {
    clearTimeout(autoSwitchInterval.value);
  }
  if (progressInterval.value) {
    clearInterval(progressInterval.value);
  }
});
</script>

<style scoped>
/* Hero Section */
.hero {
  position: relative;
  min-height: 110vh;
  /* background: linear-gradient(135deg, #f8f9fa 0%, #ffffff 100%); */
  overflow: hidden;
  font-family: "Roobert", -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
  padding-top: 180px;
}

/* Hero Screens */
.hero-screen {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  opacity: 1;
  transform: translateX(0);
  transition: opacity 0.5s ease;
  z-index: 1;
}

.hero-screen.screen-1 {
  min-height: 120vh;
}

.hero-screen.screen-2 {
  min-height: 110vh;
}

.hero-screen.transitioning {
  opacity: 0.7;
  transition: opacity 0.5s ease;
}

.hero-container {
  max-width: 1440px;
  margin: 0 auto;
  padding: 40px 40px 80px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  width: 100%;
}

/* Hero Content */
.hero-content {
  z-index: 2;
}

.hero-badge {
  margin-bottom: 1rem;
}

.sparkle {
  font-size: 2rem;
  color: #cc0000;
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 700;
  line-height: 1.1;
  margin-bottom: 2rem;
  color: #1a1a1a;
}

.highlight {
  background: #1a1a1a;
  color: white;
  padding: 0.2rem 0.5rem;
  border-radius: 8px;
  display: inline-block;
}

.highlight-bold {
  color: #cc0000;
  font-weight: 900;
  display: block;
  font-size: 4rem;
  line-height: 0.9;
  margin-top: 0.5rem;
}

.subtitle {
  display: block;
  font-size: 1.8rem;
  font-weight: 400;
  color: #666;
  margin-top: 0.5rem;
  font-style: italic;
}

.hero-description {
  font-size: 1.1rem;
  margin-bottom: 2rem;
  color: #666;
  line-height: 1.6;
}

/* App Screen Specific Styles */
.app-badge .sparkle {
  font-size: 1rem;
  color: #666;
  font-weight: 400;
}

.app-title {
  font-size: 3rem;
  font-weight: 400;
  color: #333;
}

.app-description {
  font-size: 1.2rem;
  color: #666;
  line-height: 1.7;
  max-width: 500px;
}

/* CTA Buttons */
.cta-button {
  background: #cc0000;
  color: white;
  border: none;
  padding: 1rem 2rem;
  font-size: 1.1rem;
  font-weight: 600;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-decoration: none;
  display: inline-block;
}

.cta-button:hover {
  background: #aa0000;
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(204, 0, 0, 0.3);
}

.secondary-cta {
  background: #1a1a1a;
}

.secondary-cta:hover {
  background: #333;
}

/* App Download Section */
.app-download-section {
  margin: 2rem 0;
}

.download-buttons {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}

.download-btn {
  display: flex;
  align-items: center;
  background: #cc0000;
  color: white;
  text-decoration: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  transition: transform 0.3s ease;
  min-width: 160px;
}

.download-btn:hover {
  transform: translateY(-2px);
  background: #aa0000;
}

.btn-content {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.btn-icon {
  width: 24px;
  height: 24px;
  object-fit: contain;
}

.btn-text {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.btn-label {
  font-size: 0.75rem;
  opacity: 0.8;
}

.btn-store {
  font-size: 1rem;
  font-weight: 600;
}

/* Hero Stats */
.hero-stats {
  margin: 2rem 0;
}

.stats-item {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.stats-avatar-group {
  display: flex;
  margin-left: -0.5rem;
}

.avatar {
  width: 2.5rem;
  height: 2.5rem;
  background: #cc0000;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-left: -0.5rem;
  border: 2px solid white;
  font-size: 1rem;
  color: white;
}

.stats-text {
  font-size: 0.9rem;
  color: #666;
  font-weight: 500;
}

/* Hero Images */
.hero-image {
  display: flex;
  justify-content: center;
  position: relative;
}

.hero-visual {
  max-width: 100%;
  height: auto;
  object-fit: contain;
  border-radius: 16px;
}

.delivery-person {
  width: 400px;
  height: 400px;
  background: linear-gradient(135deg, #cc0000, #ff4444);
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.person-image {
  font-size: 8rem;
}

.ok-hand {
  position: absolute;
  bottom: 2rem;
  right: 2rem;
  font-size: 3rem;
  background: white;
  border-radius: 50%;
  width: 4rem;
  height: 4rem;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.app-mockup {
  display: flex;
  justify-content: center;
  align-items: center;
}

.phone-frame {
  width: 650px;
  height: 900px;
  border-radius: 30px;
  display: flex;
  align-items: center;
  scale: 1;
  justify-content: center;
  position: relative;
}

.phone-content {
  width: 100%;
  height: 100%;
  object-fit: contain;
  border-radius: inherit;
}

/* Bike Transition Animation */
.bike-transition {
  position: absolute;
  top: 50%;
  left: -300px;
  transform: translateY(-50%);
  z-index: 10;
  opacity: 0;
  transition: none;
  display: none;
}

.bike-transition.active {
  animation: bikeRide 3s cubic-bezier(0.4, 0, 0.2, 1) forwards;
  animation-fill-mode: forwards;
}

@keyframes bikeRide {
  0% {
    left: -300px;
    opacity: 1;
  }
  100% {
    left: calc(100% + 100px);
    opacity: 1;
  }
}

.bike-image {
  width: 250px;
  height: auto;
  filter: drop-shadow(0 4px 20px rgba(0, 0, 0, 0.2));
  transform: scaleX(-1);
}

/* Dot Controls */
.dot-controls {
  position: absolute;
  bottom: 120px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 1rem;
  z-index: 5;
}

.dot-btn {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  border: 2px solid rgba(255, 255, 255, 0.6);
  background: rgba(255, 255, 255, 0.3);
  cursor: pointer;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
}

.dot-btn:hover {
  background: rgba(255, 255, 255, 0.6);
  border-color: rgba(255, 255, 255, 0.8);
  transform: scale(1.2);
}

.dot-btn.active {
  background: #cc0000;
  border-color: #cc0000;
  transform: scale(1.1);
}

.dot-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

/* Progress Indicator */
.progress-indicator {
  position: absolute;
  bottom: 80px;
  left: 50%;
  transform: translateX(-50%);
  width: 200px;
  height: 4px;
  background: rgba(0, 0, 0, 0.1);
  border-radius: 2px;
  overflow: hidden;
  z-index: 5;
}

.progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #cc0000, #ff4444);
  border-radius: 2px;
  transition: width 0.1s ease;
}

/* Responsive Design */
@media (max-width: 1024px) {
  .hero-container {
    grid-template-columns: 1fr;
    text-align: center;
    gap: 3rem;
  }

  .hero-title {
    font-size: 2.8rem;
  }

  .highlight-bold {
    font-size: 3rem;
  }

  .download-buttons {
    flex-direction: column;
    align-items: center;
    gap: 1rem;
  }

  .delivery-person {
    width: 300px;
    height: 300px;
  }

  .phone-frame {
    width: 200px;
    height: 350px;
  }
}

@media (max-width: 768px) {
  .hero-container {
    padding: 30px 20px 80px;
    gap: 2rem;
  }

  .hero-title {
    font-size: 2.2rem;
  }

  .highlight-bold {
    font-size: 2.5rem;
  }

  .hero-description {
    font-size: 1rem;
  }

  .dot-btn {
    width: 10px;
    height: 10px;
  }

  .delivery-person {
    width: 250px;
    height: 250px;
  }

  .person-image {
    font-size: 6rem;
  }

  .phone-frame {
    width: 220px;
    height: 380px;
  }

  .bike-image {
    width: 180px;
  }
}

@media (max-width: 480px) {
  .dot-controls {
    bottom: 100px;
    gap: 0.75rem;
  }

  .progress-indicator {
    bottom: 60px;
    width: 150px;
  }

  .hero-title {
    font-size: 2rem;
  }

  .highlight-bold {
    font-size: 2.2rem;
  }

  .delivery-person {
    width: 220px;
    height: 220px;
  }

  .phone-frame {
    width: 200px;
    height: 350px;
  }
}
</style>
