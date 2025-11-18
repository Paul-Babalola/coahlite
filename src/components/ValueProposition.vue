<template>
  <section class="value-proposition" id="about">
    <div class="container">
      <h2 class="section-title">About Us</h2>

      <!-- Main About Content -->
      <div class="about-content">
        <div class="about-text">
          <p class="about-intro">
            At CoahLite, we are building Africa's leading logistics
            ecosystem—powered by speed, innovation, and trust. From same-day
            deliveries within cities to global air cargo shipments, we exist to
            move what matters, fast and securely.
          </p>

          <p class="about-description">
            Whether you're a small business, a large enterprise, or an
            individual, we simplify the entire delivery experience, from pickup
            to real-time tracking to doorstep drop-off. With a growing network
            of carrier partners and smart technology, CoahLite connects Africa
            to the world and brings the world closer to Africa.
          </p>
        </div>

        <div class="about-visual">
          <div class="name-story-card">
            <div class="story-icon">
              <svg
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z" />
                <circle cx="12" cy="10" r="3" />
              </svg>
            </div>
            <h3 class="story-title">Our Name Story</h3>
            <p class="story-description">
              Rooted in our name—<strong
                >"C (city) O (on) A (a) H (hill) cannot be hidden"</strong
              >—we believe in visibility, excellence, and purpose-driven
              service.
            </p>
          </div>
        </div>
      </div>

      <!-- Value Proposition Cards -->
      <div class="values-section">
        <h3 class="values-title">Our Promise</h3>
        <div class="value-grid">
          <div class="value-card">
            <div class="value-icon">
              <svg
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <polygon points="13,2 3,14 12,14 11,22 21,10 12,10 13,2" />
              </svg>
            </div>
            <h3 class="value-title">Swift</h3>
            <p class="value-description">
              Lightning-fast deliveries that meet the pace of modern business
              and personal needs across Africa.
            </p>
          </div>
          <div class="value-card">
            <div class="value-icon">
              <svg
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <rect width="18" height="11" x="3" y="11" rx="2" ry="2" />
                <path d="M7 11V7a5 5 0 0 1 10 0v4" />
              </svg>
            </div>
            <h3 class="value-title">Secure</h3>
            <p class="value-description">
              Advanced security measures and trusted handling ensure your
              packages arrive safely, every time.
            </p>
          </div>
          <div class="value-card">
            <div class="value-icon">
              <svg
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path
                  d="M12 2v20M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"
                />
              </svg>
            </div>
            <h3 class="value-title">Seamless</h3>
            <p class="value-description">
              Effortless booking, real-time tracking, and smooth delivery
              experiences from start to finish.
            </p>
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

/* About Us Section */
.value-proposition {
  padding: 20px 0;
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

/* Main About Content */
.about-content {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 4rem;
  margin-bottom: 5rem;
  align-items: start;
}

.about-text {
  font-size: clamp(1rem, 2vw, 1.1rem);
  line-height: 1.8;
}

.about-intro {
  font-size: clamp(1.1rem, 2.5vw, 1.25rem);
  font-weight: 500;
  color: #1a1a1a;
  margin-bottom: 2rem;
  line-height: 1.7;
}

.about-description {
  color: #555;
  margin-bottom: 1.5rem;
}

/* Name Story Card */
.name-story-card {
  background: linear-gradient(135deg, #cc0000 0%, #ff4444 100%);
  color: white;
  padding: 2.5rem 2rem;
  border-radius: 16px;
  text-align: center;
  box-shadow: 0 8px 32px rgba(204, 0, 0, 0.2);
}

.story-icon {
  margin-bottom: 1.5rem;
}

.story-icon svg {
  width: 2.5rem;
  height: 2.5rem;
  stroke: white;
}

.story-title {
  font-size: 1.25rem;
  font-weight: 600;
  margin-bottom: 1rem;
  color: white;
}

.story-description {
  font-size: 0.95rem;
  line-height: 1.6;
  color: rgba(255, 255, 255, 0.9);
}

/* Values Section */
.values-section {
  margin-top: 3rem;
}

.values-title {
  font-size: clamp(1.5rem, 3.5vw, 2rem);
  font-weight: 600;
  text-align: center;
  margin-bottom: 3rem;
  color: #1a1a1a;
  position: relative;
}

.values-title::after {
  content: "";
  position: absolute;
  bottom: -0.5rem;
  left: 50%;
  transform: translateX(-50%);
  width: 3rem;
  height: 3px;
  background: #cc0000;
  border-radius: 2px;
}

.value-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.value-card {
  text-align: center;
  padding: 2.5rem 2rem;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.8);
  border: 1px solid rgba(0, 0, 0, 0.05);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
}

.value-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.15);
}

.value-icon {
  margin-bottom: 1.5rem;
  color: #cc0000;
}

.value-icon svg {
  width: 2.5rem;
  height: 2.5rem;
  stroke: #cc0000;
}

.value-title {
  font-size: 1.5rem;
  font-weight: 600;
  margin-bottom: 1rem;
  color: #1a1a1a;
}

.value-description {
  color: #666;
  line-height: 1.6;
  font-size: 0.95rem;
}

/* Responsive Design */
@media (max-width: 900px) {
  .about-content {
    grid-template-columns: 1fr;
    gap: 3rem;
  }
}

@media (max-width: 1024px) {
  .value-grid {
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 1.75rem;
  }
}

@media (max-width: 768px) {
  .value-proposition {
    padding: 60px 0;
  }

  .container {
    padding: 0 20px;
  }

  .section-title {
    font-size: 2rem;
  }

  .about-content {
    margin-bottom: 3rem;
  }

  .about-intro {
    font-size: 1.1rem;
  }

  .about-text {
    font-size: 1rem;
  }

  .name-story-card {
    padding: 2rem 1.5rem;
  }

  .values-title {
    font-size: 1.75rem;
  }

  .value-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .value-card {
    padding: 2rem 1.5rem;
  }
}

@media (max-width: 480px) {
  .section-title {
    font-size: 1.75rem;
    margin-bottom: 3rem;
  }

  .about-intro {
    font-size: 1rem;
  }

  .values-title {
    font-size: 1.5rem;
  }
}
</style>
