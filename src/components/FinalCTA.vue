<template>
  <section class="final-cta" id="contact">
    <div class="container">
      <h2 class="cta-headline">Ready to Experience Truly Reliable Logistics?</h2>
      <button class="cta-button primary-cta large-cta">Start Shipping with Coahlite Today</button>
      <p class="secondary-link">
        Need Custom Enterprise Solutions? 
        <a href="#" class="contact-link">Contact Our Sales Team</a>
      </p>
    </div>
  </section>
</template>

<style scoped>
.container {
  max-width: 1440px;
  margin: 0 auto;
  padding: 0 40px;
}

/* Final CTA Section */
.final-cta {
  padding: 80px 0;
  background: #1a1a1a;
  text-align: center;
  color: white;
}

.cta-headline {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 2rem;
}

.cta-button {
  background: #CC0000;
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

.primary-cta {
  background: #CC0000;
}

.large-cta {
  font-size: 1.3rem;
  padding: 1.25rem 2.5rem;
}

.secondary-link {
  margin-top: 1.5rem;
  color: #ccc;
}

.contact-link {
  color: #CC0000;
  text-decoration: none;
}

.contact-link:hover {
  text-decoration: underline;
}

/* Responsive Design */
@media (max-width: 768px) {
  .cta-headline {
    font-size: 2rem;
  }
  
  .large-cta {
    font-size: 1.1rem;
    padding: 1rem 2rem;
  }
}
</style>