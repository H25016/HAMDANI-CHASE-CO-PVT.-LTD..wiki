<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Hamdani Chase Co. Pvt. Ltd. — Finance, Investment & Business Growth</title>
  <meta name="description" content="Hamdani Chase Co. Pvt. Ltd. — professional finance, investment management, and business growth advisory services." />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="css/styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <a class="logo" href="#home">Hamdani Chase</a>
      <nav id="main-nav" class="nav">
        <button id="nav-toggle" class="nav-toggle" aria-expanded="false" aria-controls="nav-list">Menu</button>
        <ul id="nav-list" class="nav-list">
          <li><a href="#home">Home</a></li>
          <li><a href="#services">Services</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section id="home" class="hero">
      <div class="container hero-inner">
        <div class="hero-copy">
          <h1>Hamdani Chase Co. Pvt. Ltd.</h1>
          <p class="lead">Professional finance, investment management, and business-growth advisory to help your organization scale responsibly and sustainably.</p>
          <div class="hero-ctas">
            <a class="btn primary" href="#contact">Request a Consultation</a>
            <a class="btn ghost" href="#services">Our Services</a>
          </div>
        </div>
        <div class="hero-visual" aria-hidden="true">
          <div class="card">
            <h3>Trusted partners in growth</h3>
            <p>Tailored strategies, data-driven decisions, and hands-on execution.</p>
          </div>
        </div>
      </div>
    </section>

    <section id="services" class="section services">
      <div class="container">
        <h2>Our Services</h2>
        <p class="section-sub">Comprehensive financial and advisory services designed for businesses of all sizes.</p>
        <div class="grid services-grid">
          <article class="service-card">
            <h3>Financial Advisory</h3>
            <p>Budgeting, financial modeling, forecasting and risk management to keep your business financially sound.</p>
          </article>
          <article class="service-card">
            <h3>Investment Management</h3>
            <p>Portfolio design, asset allocation and performance monitoring with a disciplined investment framework.</p>
          </article>
          <article class="service-card">
            <h3>Business Growth Consulting</h3>
            <p>Market entry, scaling strategies, operations improvement, and revenue optimization.</p>
          </article>
          <article class="service-card">
            <h3>Corporate Finance</h3>
            <p>M&A advisory, capital raising, valuation and restructuring solutions to meet strategic objectives.</p>
          </article>
        </div>
      </div>
    </section>

    <section id="about" class="section about">
      <div class="container about-inner">
        <div class="about-text">
          <h2>About Hamdani Chase</h2>
          <p>Hamdani Chase Co. Pvt. Ltd. brings together experienced finance professionals and industry experts to deliver pragmatic solutions that accelerate growth. We combine deep technical skills with clear communication to help clients achieve measurable results.</p>
          <ul class="about-list">
            <li>Years of experience across finance, investments and operations</li>
            <li>Client-first, transparent approach</li>
            <li>Data-driven recommendations and implementation support</li>
          </ul>
        </div>
        <div class="about-stats" aria-hidden="true">
          <div class="stat">
            <span class="stat-value">100+</span>
            <span class="stat-label">Projects completed</span>
          </div>
          <div class="stat">
            <span class="stat-value">50+</span>
            <span class="stat-label">Clients served</span>
          </div>
        </div>
      </div>
    </section>

    <section id="contact" class="section contact">
      <div class="container contact-inner">
        <div class="contact-form-wrap">
          <h2>Contact Us</h2>
          <p>Tell us about your goals and we'll reach back to discuss how we can help.</p>
          <form id="contact-form" class="contact-form" action="#" method="post" novalidate>
            <label>
              <span>Name</span>
              <input type="text" name="name" id="name" required>
            </label>
            <label>
              <span>Email</span>
              <input type="email" name="email" id="email" required>
            </label>
            <label>
              <span>Company (optional)</span>
              <input type="text" name="company" id="company">
            </label>
            <label>
              <span>Message</span>
              <textarea name="message" id="message" rows="5" required></textarea>
            </label>
            <div class="form-actions">
              <button type="submit" class="btn primary">Send Message</button>
            </div>
            <p id="form-status" class="form-status" role="status" aria-live="polite"></p>
          </form>
        </div>

        <aside class="contact-info">
          <h3>Office</h3>
          <p>Hamdani Chase Co. Pvt. Ltd.<br>Professional Finance & Advisory</p>
          <p>Email: <a href="mailto:info@hamdanichase.com">info@hamdanichase.com</a></p>
          <p>Phone: +1 (555) 123-4567</p>
          <div class="socials">
            <a href="#" aria-label="LinkedIn">LinkedIn</a>
            <a href="#" aria-label="Twitter">Twitter</a>
          </div>
        </aside>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-inner">
      <p>&copy; <span id="year"></span> Hamdani Chase Co. Pvt. Ltd. All rights reserved.</p>
      <nav class="footer-nav">
        <a href="#privacy">Privacy</a>
        <a href="#terms">Terms</a>
      </nav>
    </div>
  </footer>

  <script src="js/script.js"></script>
</body>
</html>