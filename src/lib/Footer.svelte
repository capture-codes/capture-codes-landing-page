<script>
  import logo from "./assets/logos/capture-codes-full-line-logo.svg";
</script>

<footer>
  <div class="footer-container">
    <div class="footer-grid">
      <div class="footer-brand">
        <a href="/" class="footer-logo-link" aria-label="Capture Codes home">
          <img class="footer-logo" src={logo} alt="Capture Codes" />
        </a>
        <p class="footer-tagline">
          Easily share photos & videos <br />without contact details
        </p>
      </div>

      <div class="footer-col footer-contact">
        <div class="footer-contact-card">
          <h4 class="footer-col-title">Get in touch</h4>
          <p class="footer-contact-label">
            Questions or want early access? Drop us an email.
          </p>
          <a class="footer-contact-email" href="mailto:hello@capture.codes">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="currentColor"
              aria-hidden="true"
            >
              <path
                d="M20 4H4c-1.1 0-1.99.9-1.99 2L2 18c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4-8 5-8-5V6l8 5 8-5v2z"
              />
            </svg>
            hello@capture.codes
          </a>
        </div>
      </div>

      <nav class="footer-col footer-col--right" aria-label="Explore">
        <h4 class="footer-col-title">Explore</h4>
        <ul class="footer-links">
          <li><a href="/">Home</a></li>
          <li><a href="/demo/">Demo</a></li>
          <li><a href="/faq/">FAQ</a></li>
          <li><a href="/#contact">Contact</a></li>
          <li><a href="/privacy-policy/">Privacy Policy</a></li>
          <li><a href="/terms-of-website/">Terms of Website</a></li>
        </ul>
      </nav>
    </div>

    <div class="footer-bottom">
      <p class="footer-copyright">
        &copy; {new Date().getFullYear()} Capture Codes. All rights reserved.
      </p>
    </div>
  </div>
</footer>

<style>
  footer {
    background: #282b4a;
    color: #fff;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
      "Helvetica Neue", Arial, sans-serif;
    padding: 4rem 1.5rem 2rem;
  }

  .footer-container {
    max-width: 1120px;
    margin: 0 auto;
  }

  .footer-grid {
    display: grid;
    grid-template-columns: 1.6fr 1.4fr 1fr;
    gap: 3rem;
    padding-bottom: 2.5rem;
  }

  .footer-brand {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .footer-logo-link {
    display: inline-block;
    width: fit-content;
  }

  .footer-logo {
    width: 200px;
    max-width: 100%;
    height: auto;
  }

  .footer-tagline {
    font-size: 0.95rem;
    color: rgba(255, 255, 255, 0.65);
    margin: 0;
    max-width: 24rem;
    line-height: 1.6;
  }

  .footer-col {
    display: flex;
    flex-direction: column;
    gap: 0.9rem;
  }

  .footer-col--right {
    text-align: right;
  }

  .footer-col-title {
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: rgba(255, 255, 255, 0.45);
    margin: 0;
  }

  .footer-links {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    flex-direction: column;
    gap: 0.6rem;
  }

  .footer-links a {
    color: rgba(255, 255, 255, 0.78);
    text-decoration: none;
    font-size: 0.95rem;
    transition: color 0.2s;
  }

  .footer-links a:hover {
    color: #f5c542;
  }

  .footer-contact {
    gap: 0.6rem;
  }

  .footer-contact .footer-col-title {
    text-align: center;
  }

  .footer-contact-card {
    box-sizing: border-box;
    display: flex;
    flex-direction: column;
    gap: 0.7rem;
    background: rgba(255, 255, 255, 0.08);
    padding: 1.25rem;
    border: 1px solid rgba(255, 255, 255, 0.18);
    border-radius: 16px;
    backdrop-filter: blur(14px) saturate(140%);
    -webkit-backdrop-filter: blur(14px) saturate(140%);
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.25);
    color: #fff;
    margin: 1rem;
  }

  .footer-contact-label {
    font-size: 0.9rem;
    color: rgba(255, 255, 255, 0.65);
    margin: 0;
    text-align: center;
    line-height: 1.5;
  }

  .footer-contact-email {
    box-sizing: border-box;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    margin-top: 0.25rem;
    padding: 0.7rem 1.25rem;
    border-radius: 8px;
    background: #f5c542;
    color: #331153;
    font-size: 0.9rem;
    font-weight: 700;
    line-height: 1.2;
    text-decoration: none;
    overflow-wrap: anywhere;
    transition:
      background 0.2s,
      transform 0.1s;
  }

  .footer-contact-email svg {
    flex: 0 0 auto;
    width: 18px;
    height: 18px;
  }

  .footer-contact-email:hover {
    background: #ffd763;
    transform: translateY(-1px);
  }

  .footer-contact-email:active {
    transform: translateY(0);
  }

  .footer-bottom {
    border-top: 1px solid rgba(255, 255, 255, 0.12);
    padding-top: 1.5rem;
  }

  .footer-copyright {
    font-size: 0.85rem;
    color: rgba(255, 255, 255, 0.5);
    margin: 0;
  }

  @media (max-width: 900px) {
    .footer-grid {
      grid-template-columns: 1fr 1fr;
      gap: 1.5rem;
    }

    .footer-brand {
      grid-column: 1 / -1;
      gap: 0.5rem;
    }

    .footer-logo {
      width: 130px;
    }

    .footer-tagline {
      font-size: 0.8rem;
      max-width: none;
    }

    .footer-col {
      gap: 0.6rem;
    }

    .footer-links {
      gap: 0.4rem;
    }

    .footer-links a {
      font-size: 0.85rem;
    }

    .footer-contact-card {
      margin: 0.5rem;
      padding: 1rem;
      gap: 0.5rem;
    }

    .footer-contact-label {
      font-size: 0.8rem;
    }

    .footer-contact-email {
      width: 100%;
      padding: 0.6rem 1rem;
      font-size: 0.85rem;
    }
  }

  @media (max-width: 560px) {
    .footer-grid {
      grid-template-columns: 1fr;
      gap: 2rem;
    }

    .footer-brand {
      align-items: center;
      text-align: center;
    }

    .footer-col--right {
      text-align: center;
    }

    .footer-contact {
      align-items: center;
      text-align: center;
    }

    .footer-contact-card {
      width: auto;
      align-self: stretch;
    }
  }
</style>
