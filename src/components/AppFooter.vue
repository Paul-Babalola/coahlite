<template>
  <footer class="footer" id="contact">
    <div class="container">
      <div class="footer-content">
        <!-- Get in Touch Section -->
        <div class="footer-column">
          <div class="footer-logo-section">
            <img
              src="/src/assets/logo.png"
              alt="Coahlite"
              class="footer-logo"
            />
          </div>
          <h3 class="column-title">Contact Us</h3>
          <div class="contact-form">
            <textarea
              placeholder="Your Message"
              class="message-input"
              v-model="message"
              rows="3"
            ></textarea>
            <button class="contact-btn" @click="sendContactEmail">
              Contact us
            </button>
          </div>
        </div>

        <!-- Download Section -->
        <div class="footer-column">
          <h3 class="column-title">Download Apps</h3>
          <div class="app-downloads">
            <div class="app-category">
              <h4 class="app-category-title">For Users</h4>
              <ul class="footer-links">
                <li>
                  <a
                    href="https://apps.apple.com/gb/app/coah-lite-user/id6746933990"
                    target="_blank"
                    >iOS App Store</a
                  >
                </li>
                <li>
                  <a
                    href="https://play.google.com/store/apps/details?id=com.coahlite.user&pcampaignid=web_share"
                    target="_blank"
                    >Google Play Store</a
                  >
                </li>
              </ul>
            </div>
            <div class="app-category">
              <h4 class="app-category-title">For Riders</h4>
              <ul class="footer-links">
                <li>
                  <a
                    href="https://apps.apple.com/gb/app/coah-lite-rider/id6746933909"
                    target="_blank"
                    >iOS App Store</a
                  >
                </li>
                <li>
                  <a
                    href="https://play.google.com/store/apps/details?id=com.coahlite.rider&pcampaignid=web_share"
                    target="_blank"
                    >Google Play Store</a
                  >
                </li>
              </ul>
            </div>
          </div>
        </div>

        <!-- Help Section -->
        <div class="footer-column">
          <h3 class="column-title">Help</h3>
          <ul class="footer-links">
            <li><a href="#">FAQ</a></li>
            <li><router-link to="/terms-of-service">Terms & conditions</router-link></li>
            <!-- <li><a href="#">Reporting</a></li>
            <li><a href="#">Documentation</a></li>
            <li><a href="#">Support Policy</a></li> -->
            <li><router-link to="/privacy-policy">Privacy</router-link></li>
          </ul>
        </div>

        <!-- Team Solutions Section -->
        <div class="footer-column">
          <h3 class="column-title">Social Links</h3>
          <div class="social-links">
            <a
              href="https://www.linkedin.com/company/coah-lite/"
              target="_blank"
              class="social-link"
              title="LinkedIn"
            >
              <img
                src="/src/assets/icons8-linkedin-50.png"
                alt="LinkedIn"
                class="social-icon"
              />
            </a>
            <a
              href="https://www.tiktok.com/@coahlite?_t=ZG-90tRXy7GJqC&_r=1"
              target="_blank"
              class="social-link"
              title="TikTok"
            >
              <img
                src="/src/assets/icons8-tiktok-50.png"
                alt="TikTok"
                class="social-icon"
              />
            </a>
            <a
              href="https://x.com/coahlite?s=21&t=C60MAF1sH3P-jMzAQIMsw"
              target="_blank"
              class="social-link"
              title="X (Twitter)"
            >
              <img
                src="/src/assets/icons8-x-50.png"
                alt="X (Twitter)"
                class="social-icon"
              />
            </a>
            <!-- <a href="#" target="_blank" class="social-link" title="Instagram">
              <img
                src="/src/assets/icons8-instagram-50.png"
                alt="Instagram"
                class="social-icon"
              />
            </a> -->
            <!-- <ac
              href="mailto:info@coahlite.com"
              class="social-link"
              title="Email"
            >
              <img
                src="/src/assets/icons8-mail-96.png"
                alt="Email"
                class="social-icon"
              />
            </ac> -->
          </div>
        </div>
      </div>

      <!-- Footer Image -->
      <div class="footer-image">
        <img src="/src/assets/footerimage.png" alt="Footer Background" />
      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref } from "vue";
import { useToast } from "vue-toastification";

const message = ref("");
const toast = useToast();

const sendContactEmail = () => {
  if (message.value.trim()) {
    const subject = `Contact Coahlite`;
    const body = `${message.value}

Best regards!`;

    const mailtoLink = `mailto:info@coahlite.com?subject=${encodeURIComponent(
      subject
    )}&body=${encodeURIComponent(body)}`;

    window.location.href = mailtoLink;

    // Clear form after sending
    message.value = "";

    // Show success toast
    toast.success("Email opened! Please send the email to contact us.");
  } else {
    // Show error toast
    toast.error("Please enter your message.");
  }
};
</script>

<style scoped>
.container {
  max-width: 1440px;
  margin: 0 auto;
  padding: 0 40px;
}

/* Footer */
.footer {
  background: #f8f9fa;
  color: #6c757d;
  padding: 4rem 0;
  font-family: "Roobert", -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
  position: relative;
  overflow: hidden;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 4rem;
  margin-bottom: 2rem;
  position: relative;
  z-index: 2;
}

/* Footer Image */
.footer-image {
  position: absolute;
  bottom: -230px;
  left: 0;
  width: 100%;
  z-index: 1;
  overflow: hidden;
}

.footer-image img {
  width: 100%;
  height: auto;
  display: block;
  opacity: 0.2;
}

/* Column Styling */
.footer-column {
  display: flex;
  flex-direction: column;
}

/* Footer Logo */
.footer-logo-section {
  margin-bottom: 1.5rem;
  margin-left: -0.25rem;
}

.footer-logo {
  height: 50px;
  width: auto;
}

.column-title {
  font-size: clamp(1.1rem, 2.5vw, 1.25rem);
  font-weight: 600;
  color: #495057;
  margin-bottom: 1.5rem;
  font-family: "Roobert", -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
}

.column-description {
  color: #6c757d;
  margin-bottom: 2rem;
  line-height: 1.6;
  font-size: 0.95rem;
}

/* Contact Form */
.contact-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.email-input {
  padding: 0.75rem 1rem;
  border: 1px solid #dee2e6;
  border-radius: 6px;
  font-size: 0.95rem;
  color: #495057;
  background: white;
  font-family: "Roobert", -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
}

.email-input::placeholder {
  color: #adb5bd;
}

.email-input:focus,
.message-input:focus {
  outline: none;
  border-color: #cc0000;
  box-shadow: 0 0 0 2px rgba(204, 0, 0, 0.1);
}

.message-input {
  padding: 0.75rem 1rem;
  border: 1px solid #dee2e6;
  border-radius: 6px;
  font-size: 0.95rem;
  color: #495057;
  background: white;
  font-family: "Roobert", -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
  resize: vertical;
  min-height: 80px;
}

.message-input::placeholder {
  color: #adb5bd;
}

.contact-btn {
  padding: 0.75rem 1.5rem;
  background: #cc0000;
  color: white;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: "Roobert", -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
  font-size: 0.95rem;
  min-height: 44px;
  touch-action: manipulation;
}

.contact-btn:hover {
  background: #b30000;
  transform: translateY(-1px);
}

/* Footer Links */
.footer-links {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-links li {
  margin-bottom: 0.875rem;
}

.footer-links a,
.footer-links .router-link-active,
.footer-links .router-link-exact-active {
  color: #6c757d;
  text-decoration: none;
  font-size: 0.95rem;
  transition: color 0.3s ease;
  font-family: "Roobert", -apple-system, BlinkMacSystemFont, "Segoe UI",
    sans-serif;
}

.footer-links a:hover,
.footer-links .router-link-active:hover,
.footer-links .router-link-exact-active:hover {
  color: #cc0000;
}

/* App Downloads */
.app-downloads {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.app-category-title {
  font-size: 0.875rem;
  font-weight: 600;
  color: #495057;
  margin-bottom: 0.75rem;
}

/* Social Links */
.social-links {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  margin-top: 1rem;
}

.social-link {
  width: 44px;
  height: 44px;
  background: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  transition: all 0.3s ease;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  touch-action: manipulation;
}

.social-link:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.social-icon {
  width: 20px;
  height: 20px;
  opacity: 0.7;
  transition: opacity 0.3s ease;
}

.social-link:hover .social-icon {
  opacity: 1;
}

/* Responsive Design */
@media (max-width: 1200px) {
  .footer-content {
    grid-template-columns: repeat(3, 1fr);
    gap: 3rem;
  }
}

@media (max-width: 1024px) {
  .footer-content {
    grid-template-columns: repeat(2, 1fr);
    gap: 3rem;
  }
}

@media (max-width: 768px) {
  .footer {
    padding: 3rem 0 1.5rem;
  }

  .container {
    padding: 0 20px;
  }

  .footer-content {
    grid-template-columns: 1fr;
    gap: 2.5rem;
  }

  .social-links {
    justify-content: flex-start;
  }
}
</style>
