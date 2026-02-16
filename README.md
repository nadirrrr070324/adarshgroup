Here is the updated HTML code with the new Google Maps link and corrected image URLs to ensure they are visible in the live preview.
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Adarsh Group · Apno ka Vishwas</title>
  <!-- Fonts & Icons -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&family=Poppins:wght@300;400;500&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Poppins', sans-serif;
      background-color: #fcfcfc;
      color: #1e1e2f;
      line-height: 1.5;
    }

    h1, h2, h3, h4, .nav-links, .btn, .section-title {
      font-family: 'Montserrat', sans-serif;
      font-weight: 600;
    }

    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* Color scheme : Navy + Gold + White */
    :root {
      --navy: #0a2a44;
      --gold: #c9a03d;
      --white: #ffffff;
      --light-bg: #f5f7fa;
      --soft-gold: #e9d49c;
    }

    .bg-navy { background-color: var(--navy); }
    .bg-gold { background-color: var(--gold); }
    .text-gold { color: var(--gold); }
    .text-navy { color: var(--navy); }
    .btn-gold {
      background-color: var(--gold);
      color: var(--navy);
      font-weight: 600;
      padding: 10px 24px;
      border-radius: 40px;
      border: none;
      cursor: pointer;
      transition: 0.3s;
      display: inline-block;
      text-decoration: none;
      border: 2px solid transparent;
    }
    .btn-gold:hover {
      background-color: transparent;
      border: 2px solid var(--gold);
      color: var(--gold);
    }
    .btn-outline-gold {
      background: transparent;
      border: 2px solid var(--gold);
      color: var(--gold);
      padding: 8px 20px;
      border-radius: 40px;
      font-weight: 500;
      text-decoration: none;
      transition: 0.3s;
      display: inline-block;
    }
    .btn-outline-gold:hover {
      background: var(--gold);
      color: var(--navy);
    }

    /* Header */
    header {
      background-color: var(--navy);
      padding: 16px 0;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }
    .header-flex {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
    }
    .logo h1 {
      color: var(--white);
      font-size: 1.8rem;
      font-weight: 700;
    }
    .logo p {
      color: var(--gold);
      font-size: 0.9rem;
      letter-spacing: 1px;
    }
    .nav-links {
      display: flex;
      gap: 28px;
    }
    .nav-links a {
      color: var(--white);
      text-decoration: none;
      font-weight: 500;
      transition: 0.3s;
      font-size: 1rem;
    }
    .nav-links a:hover {
      color: var(--gold);
    }
    .whatsapp-float {
      position: fixed;
      bottom: 30px;
      right: 30px;
      background-color: #25d366;
      color: white;
      width: 60px;
      height: 60px;
      border-radius: 50%;
      text-align: center;
      font-size: 30px;
      line-height: 60px;
      z-index: 999;
      box-shadow: 0 4px 12px rgba(0,0,0,0.2);
      transition: 0.3s;
    }
    .whatsapp-float:hover {
      transform: scale(1.1);
    }

    /* HERO */
    .hero {
      background: linear-gradient(rgba(0,52,89,0.7), rgba(0,52,89,0.7)), url('https://images.unsplash.com/photo-1600607687920-4e2a09cf159d?q=80&w=2070&auto=format&fit=crop');
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      color: white;
      padding: 120px 0 80px;
      text-align: center;
      position: relative;
    }
    .hero h2 {
      font-size: 3.2rem;
      font-weight: 700;
    }
    .hero .tagline {
      font-size: 1.8rem;
      color: var(--gold);
      margin: 16px 0 8px;
    }
    .hero .vision {
      font-size: 1.3rem;
      font-style: italic;
      margin-bottom: 32px;
      opacity: 0.9;
    }
    .hero-buttons {
      display: flex;
      gap: 24px;
      justify-content: center;
      flex-wrap: wrap;
    }

    /* Service cards */
    .service-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 30px;
      margin: 40px 0;
    }
    .service-card {
      background: var(--white);
      border-radius: 16px;
      overflow: hidden;
      box-shadow: 0 10px 20px rgba(0,0,0,0.05);
      transition: 0.3s;
      text-align: center;
      border-bottom: 4px solid var(--gold);
    }
    .service-card:hover {
      transform: translateY(-8px);
      box-shadow: 0 18px 30px rgba(0,0,0,0.1);
    }
    .service-card img {
      width: 100%;
      height: 180px;
      object-fit: cover;
    }
    .service-card h3 {
      font-size: 1.4rem;
      margin: 16px 0 8px;
      color: var(--navy);
    }
    .service-card p {
      padding: 0 12px 16px;
      color: #333;
    }
    .card-btn {
      margin-bottom: 20px;
      display: inline-block;
    }

    /* sections */
    .section-title {
      font-size: 2.2rem;
      color: var(--navy);
      position: relative;
      margin-bottom: 40px;
      text-align: center;
    }
    .section-title:after {
      content: '';
      width: 80px;
      height: 4px;
      background: var(--gold);
      position: absolute;
      bottom: -12px;
      left: 50%;
      transform: translateX(-50%);
    }

    .about-section {
      background: linear-gradient(rgba(245,247,250,0.9), rgba(245,247,250,0.9)), url('https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?q=80&w=2070&auto=format&fit=crop');
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      padding: 60px 0;
    }
    .about-text {
      max-width: 900px;
      margin: 0 auto;
      font-size: 1.1rem;
      text-align: center;
      color: #1e2a3a;
    }

    /* business tabs / sections on Our Businesses page */
    .business-block {
      margin-bottom: 60px;
      background: linear-gradient(rgba(255,255,255,0.95), rgba(255,255,255,0.95)), url('https://images.unsplash.com/photo-1557804506-669a147797b5?q=80&w=2070&auto=format&fit=crop');
      background-size: cover;
      background-position: center;
      border-radius: 24px;
      padding: 32px;
      box-shadow: 0 5px 20px rgba(0,0,0,0.03);
      border: 1px solid #eee;
    }
    .business-title {
      font-size: 2rem;
      color: var(--navy);
      border-left: 8px solid var(--gold);
      padding-left: 20px;
      margin-bottom: 24px;
    }
    .business-content {
      display: flex;
      flex-wrap: wrap;
      gap: 30px;
      align-items: center;
    }
    .business-desc {
      flex: 1 1 300px;
    }
    .business-desc p {
      margin-bottom: 20px;
    }
    .business-gallery {
      flex: 1 1 300px;
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      justify-content: center;
    }
    .business-gallery img {
      width: 130px;
      height: 100px;
      object-fit: cover;
      border-radius: 16px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    .whatsapp-small {
      background-color: #25d366;
      color: white;
      padding: 10px 20px;
      border-radius: 40px;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-weight: 500;
      margin: 12px 0;
    }
    .inquiry-form {
      margin-top: 20px;
      background: #fafafa;
      padding: 20px;
      border-radius: 20px;
      max-width: 400px;
    }
    .inquiry-form input, .inquiry-form textarea, .inquiry-form select {
      width: 100%;
      padding: 12px;
      margin-bottom: 12px;
      border: 1px solid #ccc;
      border-radius: 30px;
      font-family: 'Poppins', sans-serif;
    }
    .inquiry-form button {
      background: var(--navy);
      color: white;
      border: none;
      padding: 12px 30px;
      border-radius: 40px;
      font-weight: 600;
      cursor: pointer;
    }

    /* gallery grid */
    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
      gap: 24px;
      margin: 40px 0;
      background: linear-gradient(rgba(245,247,250,0.5), rgba(245,247,250,0.5)), url('https://images.unsplash.com/photo-1524634126798-4e4374b1d307?q=80&w=2070&auto=format&fit=crop');
      background-size: cover;
      background-position: center;
      padding: 40px;
      border-radius: 20px;
    }
    .gallery-item {
      border-radius: 16px;
      overflow: hidden;
      height: 200px;
    }
    .gallery-item img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    /* contact */
    .contact-flex {
      display: flex;
      flex-wrap: wrap;
      gap: 40px;
      margin: 40px 0;
      background: linear-gradient(rgba(245,247,250,0.8), rgba(245,247,250,0.8)), url('https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?q=80&w=2070&auto=format&fit=crop');
      background-size: cover;
      background-position: center;
      padding: 40px;
      border-radius: 20px;
    }
    .contact-info {
      flex: 1 1 300px;
    }
    .contact-map {
      flex: 2 1 400px;
    }

    footer {
      background: var(--navy);
      color: white;
      padding: 40px 0 20px;
      margin-top: 60px;
    }
    .footer-content {
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 30px;
    }
    .footer-logo h3 {
      color: var(--gold);
      font-size: 1.8rem;
    }
    .footer-links a {
      color: #ccc;
      text-decoration: none;
      display: block;
      margin-bottom: 8px;
    }

    /* chatbot simulator */
    .chat-preview {
      background: #eef2f6;
      border-radius: 32px;
      padding: 24px;
      margin: 30px 0;
    }
    .chat-msg {
      background: var(--navy);
      color: white;
      padding: 14px 18px;
      border-radius: 20px 20px 20px 4px;
      max-width: 80%;
      margin-bottom: 16px;
    }
    .chat-msg.user {
      background: var(--gold);
      color: #000;
      margin-left: auto;
      border-radius: 20px 20px 4px 20px;
    }

    /* Dark mode variables */
    body.dark-mode {
      --navy: #0d1b2a;
      --gold: #e9c46a;
      --white: #1b263b;
      --light-bg: #0d1b2a;
      background-color: #0d1b2a;
      color: #e0e1dd;
    }

    /* Scroll animations */
    .animate-on-scroll {
      opacity: 0;
      transform: translateY(30px);
      transition: opacity 0.6s ease, transform 0.6s ease;
    }
    .animate-on-scroll.visible {
      opacity: 1;
      transform: translateY(0);
    }
    .animate-fade-left {
      opacity: 0;
      transform: translateX(-50px);
      transition: opacity 0.6s ease, transform 0.6s ease;
    }
    .animate-fade-left.visible {
      opacity: 1;
      transform: translateX(0);
    }
    .animate-fade-right {
      opacity: 0;
      transform: translateX(50px);
      transition: opacity 0.6s ease, transform 0.6s ease;
    }
    .animate-fade-right.visible {
      opacity: 1;
      transform: translateX(0);
    }
    .animate-scale {
      opacity: 0;
      transform: scale(0.8);
      transition: opacity 0.6s ease, transform 0.6s ease;
    }
    .animate-scale.visible {
      opacity: 1;
      transform: scale(1);
    }

    /* Parallax effect */
    .parallax-bg {
      background-attachment: fixed;
      background-position: center;
      background-repeat: no-repeat;
      background-size: cover;
    }

    /* Enhanced hover effects */
    .service-card:hover {
      transform: translateY(-12px) scale(1.02);
      box-shadow: 0 25px 50px rgba(0,0,0,0.15);
    }

    /* Back to top button */
    .back-to-top {
      position: fixed;
      bottom: 100px;
      right: 30px;
      background: var(--gold);
      color: var(--navy);
      width: 50px;
      height: 50px;
      border-radius: 50%;
      text-align: center;
      line-height: 50px;
      cursor: pointer;
      opacity: 0;
      visibility: hidden;
      transition: all 0.3s;
      z-index: 998;
      box-shadow: 0 4px 12px rgba(0,0,0,0.2);
    }
    .back-to-top.visible {
      opacity: 1;
      visibility: visible;
    }
    .back-to-top:hover {
      transform: scale(1.1);
      background: var(--navy);
      color: var(--gold);
    }

    /* Dark mode toggle */
    .dark-mode-toggle {
      position: fixed;
      top: 80px;
      right: 30px;
      background: var(--gold);
      color: var(--navy);
      width: 45px;
      height: 45px;
      border-radius: 50%;
      text-align: center;
      line-height: 45px;
      cursor: pointer;
      z-index: 997;
      box-shadow: 0 4px 12px rgba(0,0,0,0.2);
      transition: all 0.3s;
    }
    .dark-mode-toggle:hover {
      transform: scale(1.1);
    }

    /* Enhanced Navigation */
    header {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      background: rgba(0, 52, 89, 0.95);
      backdrop-filter: blur(10px);
      z-index: 1000;
      padding: 15px 0;
      transition: all 0.3s ease;
    }
    header.scrolled {
      background: rgba(0, 52, 89, 0.98);
      box-shadow: 0 4px 20px rgba(0,0,0,0.1);
    }
    .nav-links {
      display: flex;
      gap: 30px;
      align-items: center;
    }
    .nav-links a {
      color: white;
      text-decoration: none;
      font-weight: 500;
      padding: 8px 16px;
      border-radius: 25px;
      transition: all 0.3s ease;
      position: relative;
    }
    .nav-links a:hover {
      background: var(--gold);
      color: var(--navy);
      transform: translateY(-2px);
    }
    .nav-links a.active {
      background: var(--gold);
      color: var(--navy);
    }
    /* Mobile Navigation */
    .mobile-menu-toggle {
      display: none;
      background: none;
      border: none;
      color: white;
      font-size: 24px;
      cursor: pointer;
    }
    @media (max-width: 768px) {
      .mobile-menu-toggle {
        display: block;
      }
      .nav-links {
        position: fixed;
        top: 70px;
        left: -100%;
        width: 100%;
        height: calc(100vh - 70px);
        background: rgba(0, 52, 89, 0.98);
        flex-direction: column;
        justify-content: flex-start;
        padding: 40px 20px;
        transition: left 0.3s ease;
      }
      .nav-links.active {
        left: 0;
      }
      .nav-links a {
        font-size: 18px;
        padding: 15px 20px;
        text-align: center;
        width: 100%;
      }
    }

    /* Stats section */
    .stats-section {
      background: linear-gradient(rgba(245,247,250,0.9), rgba(245,247,250,0.9)), url('https://images.unsplash.com/photo-1586023492125-27b2c045efd7?q=80&w=2070&auto=format&fit=crop');
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      padding: 60px 0;
      margin: 40px 0;
    }
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 30px;
      text-align: center;
    }
    .stat-item h3 {
      font-size: 2.5rem;
      color: var(--gold);
      margin-bottom: 8px;
    }
    .stat-item p {
      font-size: 1.1rem;
      color: var(--navy);
    }

    /* Testimonials */
    .testimonials-section {
      margin: 60px 0;
      background: linear-gradient(rgba(255,255,255,0.9), rgba(255,255,255,0.9)), url('https://images.unsplash.com/photo-1511795409834-ef04bbd61622?q=80&w=2069&auto=format&fit=crop');
      background-size: cover;
      background-position: center;
      padding: 40px;
      border-radius: 20px;
    }
    .testimonial-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 30px;
      margin-top: 40px;
    }
    .testimonial-card {
      background: var(--white);
      padding: 24px;
      border-radius: 20px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.05);
      transition: 0.3s;
    }
    .testimonial-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 15px 30px rgba(0,0,0,0.1);
    }
    .star-rating {
      color: var(--gold);
      margin-bottom: 15px;
    }
    .testimonial-text {
      font-style: italic;
      margin-bottom: 20px;
      color: #444;
    }
    .testimonial-author {
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .testimonial-avatar {
      width: 50px;
      height: 50px;
      background: var(--navy);
      color: white;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 600;
      font-size: 1.2rem;
    }
    .testimonial-info h4 {
      font-size: 1.1rem;
      margin-bottom: 4px;
    }
    .testimonial-info p {
      font-size: 0.9rem;
      color: #666;
    }

    /* FAQ */
    .faq-section {
      background: linear-gradient(rgba(245,247,250,0.9), rgba(245,247,250,0.9)), url('https://images.unsplash.com/photo-1603199506016-b9a594b54c1e?q=80&w=2070&auto=format&fit=crop');
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      padding: 60px 0;
      margin: 40px 0;
    }
    .faq-container {
      max-width: 800px;
      margin: 0 auto;
    }
    .faq-item {
      background: var(--white);
      border-radius: 16px;
      margin-bottom: 16px;
      overflow: hidden;
    }
    .faq-question {
      padding: 20px;
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-weight: 600;
      color: var(--navy);
    }
    .faq-question i {
      transition: transform 0.3s;
    }
    .faq-item.active .faq-question i {
      transform: rotate(180deg);
    }
    .faq-answer {
      max-height: 0;
      padding: 0 20px;
      overflow: hidden;
      transition: all 0.3s ease;
    }
    .faq-item.active .faq-answer {
      max-height: 300px;
      padding: 0 20px 20px;
    }
    .faq-answer p {
      color: #555;
    }

    /* Form validation */
    .error {
      border: 2px solid #ff4444 !important;
    }
    .success-message {
      background: #4CAF50;
      color: white;
      padding: 12px;
      border-radius: 30px;
      text-align: center;
      margin-top: 10px;
      animation: fadeIn 0.5s;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(-10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Counter initial */
    .counter {
      display: inline-block;
    }
  </style>
</head>
<body>
  <!-- floating WhatsApp (main contact) -->
  <a href="https://wa.me/919876543210?text=Hello%20Adarsh%20Group" class="whatsapp-float" target="_blank"><i class="fab fa-whatsapp"></i></a>

  <!-- Back to Top Button -->
  <div class="back-to-top" id="backToTop" onclick="scrollToTop()"><i class="fas fa-arrow-up"></i></div>

  <!-- Dark Mode Toggle -->
  <div class="dark-mode-toggle" id="darkModeToggle" onclick="toggleDarkMode()"><i class="fas fa-moon"></i></div>

  <!-- HEADER -->
  <header id="header">
    <div class="container header-flex">
      <div class="logo">
        <h1>ADARSH GROUP</h1>
        <p>Apno ka Vishwas</p>
      </div>
      <button class="mobile-menu-toggle" onclick="toggleMobileMenu()">
        <i class="fas fa-bars"></i>
      </button>
      <nav class="nav-links" id="navLinks">
        <a href="#home" class="nav-link active">Home</a>
        <a href="#about" class="nav-link">About</a>
        <a href="#businesses" class="nav-link">Our Businesses</a>
        <a href="#gallery" class="nav-link">Gallery</a>
        <a href="#contact" class="nav-link">Contact</a>
      </nav>
    </div>
  </header>

  <!-- HERO -->
  <section id="home" class="hero">
    <div class="container">
      <h2>ADARSH GROUP</h2>
      <div class="tagline">Apno ka Vishwas</div>
      <div class="tagline" style="font-size:1.8rem;">Parivaar se Pragati tak</div>
      <div class="vision">Local Roots, Big Vision</div>
      <div class="hero-buttons">
        <a href="#businesses" class="btn-gold">👉 Our Businesses</a>
        <a href="#contact" class="btn-outline-gold">👉 Get Quote</a>
      </div>
    </div>
  </section>

  <!-- HOME service cards (quick preview) -->
  <div class="container" style="margin-top:60px;">
    <h2 class="section-title">Our Services</h2>
    <div class="service-grid">
      <div class="service-card"><img src="https://images.unsplash.com/photo-1564013799919-ab600027ffc6?q=80&w=2070&auto=format&fit=crop" alt="Builder"><h3>Construction</h3><p>Residential & commercial construction</p><a href="#businesses" class="btn-outline-gold card-btn">View Details</a></div>
      <div class="service-card"><img src="https://images.unsplash.com/photo-1555041469-a586c61ea9bc?q=80&w=2070&auto=format&fit=crop" alt="Furniture"><h3>Furniture</h3><p>Wooden beds, chairs, wardrobes</p><a href="#businesses" class="btn-outline-gold card-btn">View Details</a></div>
      <div class="service-card"><img src="https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?q=80&w=2070&auto=format&fit=crop" alt="Sofa & Mattress"><h3>Sofa & Mattress</h3><p>Royal sofas, mattresses, kaleen</p><a href="#businesses" class="btn-outline-gold card-btn">View Details</a></div>
      <div class="service-card"><img src="https://images.unsplash.com/photo-1577106263724-2c8e03bfe9cf?q=80&w=2070&auto=format&fit=crop" alt="Crockery"><h3>Crockery</h3><p>Rental for events</p><a href="#businesses" class="btn-outline-gold card-btn">View Details</a></div>
    </div>
  </div>

  <!-- ABOUT SECTION -->
  <section id="about" class="about-section">
    <div class="container">
      <h2 class="section-title">About Adarsh Group</h2>
      <div class="about-text">
        <p>“Adarsh Group is a growing family enterprise rooted in trust and tradition. What began as small local services has evolved into multiple businesses under one name — serving construction, furniture, home comfort products, and crockery needs. Guided by our belief ‘Apno ka Vishwas – Parivaar se Pragati tak,’ we focus on quality workmanship, fair pricing, and long-term relationships. With strong local roots and a big vision for the future, Adarsh Group is committed to bringing comfort, beauty, and reliability into every home and celebration.”</p>
      </div>
    </div>
  </section>

  <!-- OUR BUSINESSES (updated with numbers and images) -->
  <section id="businesses" class="container" style="margin-top:60px;">
    <h2 class="section-title">Our Businesses</h2>

    <!-- 1) CONSTRUCTION MANAGER with building images -->
    <div class="business-block">
      <h3 class="business-title">🏗️ Construction Manager</h3>
      <div class="business-content">
        <div class="business-desc">
          <p>Residential & commercial buildings, renovations, civil work. We build homes that last generations.</p>
          <p><strong>📞 +91 72501 52182 (Alternate: +91 93047 37417)</strong></p>
          <a href="https://wa.me/917250152182?text=Enquiry%20about%20Construction%20services" class="whatsapp-small"><i class="fab fa-whatsapp"></i> WhatsApp +91 72501 52182</a>
          <div class="inquiry-form">
            <h4>Quick inquiry</h4>
            <input type="text" placeholder="Your name" required>
            <input type="tel" placeholder="Phone" required>
            <textarea rows="2" placeholder="Tell us your requirement" required></textarea>
            <button type="button">Send</button>
          </div>
        </div>
        <div class="business-gallery">
          <img src="https://images.unsplash.com/photo-1487958449943-2429e8be8625?q=80&w=2070&auto=format&fit=crop" alt="Modern building">
          <img src="https://images.unsplash.com/photo-1512917774080-9991f1c4c750?q=80&w=2070&auto=format&fit=crop" alt="Construction site">
          <img src="https://images.unsplash.com/photo-1541888946425-d81bb640ff4a?q=80&w=2070&auto=format&fit=crop" alt="Building under construction">
        </div>
      </div>
    </div>

    <!-- 2) FURNITURE with wooden beds & chairs -->
    <div class="business-block">
      <h3 class="business-title">🪑 Wooden Furniture</h3>
      <div class="business-content">
        <div class="business-desc">
          <p>Handcrafted wooden beds, chairs, tables, wardrobes – designed for Indian homes.</p>
          <p><strong>📞 +91 97719 34097 (Alternate: +91 62032 67747)</strong></p>
          <a href="https://wa.me/919771934097?text=Furniture%20enquiry%20-%20wooden%20bed%20and%20chairs" class="whatsapp-small"><i class="fab fa-whatsapp"></i> WhatsApp +91 97719 34097</a>
          <div class="inquiry-form"><input placeholder="Name" required><input placeholder="Phone" required><textarea placeholder="Furniture requirement" required></textarea><button type="button">Send</button></div>
        </div>
        <div class="business-gallery">
        <img src="https://images.unsplash.com/photo-1555041469-a586c61ea9bc?q=80&w=2070&auto=format&fit=crop" alt="Royal wooden bed">
          <img src="https://images.unsplash.com/photo-1543700579-d1047d095875?q=80&w=2070&auto=format&fit=crop" alt="Wooden chair">
          <img src="https://images.unsplash.com/photo-1592078615290-033ee584e267?q=80&w=2070&auto=format&fit=crop" alt="Wooden wardrobe">
        </div>
      </div>
    </div>

    <!-- 3) SOFA, MATTRESS & ROYAL KALEEN -->
    <div class="business-block">
      <h3 class="business-title">🛋️ Royal Sofa, Mattress & Kaleen</h3>
      <div class="business-content">
        <div class="business-desc">
          <p>Luxury sofa sets, premium mattresses, royal kaleen (carpets), cushions & furnishing.</p>
          <p><strong>📞 +91 98524 67050 (Alternate: +91 98524 67050)</strong></p>
          <a href="https://wa.me/919852467050?text=Enquiry%20for%20Royal%20Sofa%20%26%20Mattress" class="whatsapp-small"><i class="fab fa-whatsapp"></i> WhatsApp +91 98524 67050</a>
          <div class="inquiry-form"><input placeholder="Name" required><input placeholder="Phone" required><textarea placeholder="Which product? (sofa/mattress/kaleen)" required></textarea><button type="button">Send</button></div>
        </div>
        <div class="business-gallery">
          <img src="https://images.unsplash.com/photo-1550226891-ef816aed4a98?q=80&w=2070&auto=format&fit=crop" alt="Royal sofa">
          <img src="https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?q=80&w=2070&auto=format&fit=crop" alt="Luxury sofa with cushions">
          <img src="https://images.unsplash.com/photo-1600166898405-da9535204843?q=80&w=2070&auto=format&fit=crop" alt="Royal kaleen carpet">
        </div>
      </div>
    </div>

    <!-- 4) CROCKERY SERVICES -->
    <div class="business-block">
      <h3 class="business-title">🍽️ Crockery Services</h3>
      <div class="business-content">
        <div class="business-desc">
          <p>Premium crockery rental for weddings & events – plates, glasses, serving items.</p>
          <p><strong>📞 +91 75418 05405 (Alternate: +91 75418 05405)</strong></p>
          <a href="https://wa.me/917541805405?text=Crockery%20rental%20enquiry" class="whatsapp-small"><i class="fab fa-whatsapp"></i> WhatsApp +91 75418 05405</a>
          <div class="inquiry-form"><input placeholder="Name" required><input placeholder="Phone" required><textarea placeholder="Crockery items & quantity" required></textarea><button type="button">Send</button></div>
        </div>
        <div class="business-gallery">
          <img src="https://images.unsplash.com/photo-1603199506016-b9a594b54c1e?q=80&w=2070&auto=format&fit=crop" alt="Elegant dinnerware">
          <img src="https://images.unsplash.com/photo-1577106263724-2c8e03bfe9cf?q=80&w=2070&auto=format&fit=crop" alt="Crockery set">
          <img src="https://images.unsplash.com/photo-1563865436874-9aef32095fad?q=80&w=2070&auto=format&fit=crop" alt="Wedding crockery setup">
        </div>
      </div>
    </div>
  </section>

  <!-- GALLERY -->
  <section id="gallery" class="container" style="margin-top:40px;">
    <h2 class="section-title">Gallery</h2>
    <div class="gallery-grid">
      <div class="gallery-item"><img src="https://images.unsplash.com/photo-1487958449943-2429e8be8625?q=80&w=2070&auto=format&fit=crop" alt="building"></div>
      <div class="gallery-item"><img src="https://images.unsplash.com/photo-1555041469-a586c61ea9bc?q=80&w=2070&auto=format&fit=crop" alt="bed"></div>
      <div class="gallery-item"><img src="https://images.unsplash.com/photo-1550226891-ef816aed4a98?q=80&w=2070&auto=format&fit=crop" alt="sofa"></div>
      <div class="gallery-item"><img src="https://images.unsplash.com/photo-1600166898405-da9535204843?q=80&w=2070&auto=format&fit=crop" alt="kaleen"></div>
      <div class="gallery-item"><img src="https://images.unsplash.com/photo-1603199506016-b9a594b54c1e?q=80&w=2070&auto=format&fit=crop" alt="crockery"></div>
      <div class="gallery-item"><img src="https://images.unsplash.com/photo-1512917774080-9991f1c4c750?q=80&w=2070&auto=format&fit=crop" alt="construction"></div>
    </div>
  </section>

  <!-- AI CHAT PREVIEW -->
  <div class="container chat-preview">
    <h3 style="color:var(--navy); margin-bottom:12px;">🤖 Virtual Assistant (sample)</h3>
    <div class="chat-msg">नमस्ते! I'm Adarsh Group’s assistant. Which service do you need? (Construction, Furniture, Sofa & Mattress, Crockery)</div>
    <div class="chat-msg user">I need wooden furniture for my new home</div>
    <div class="chat-msg">Great! Please share Name, Phone, City and requirement briefly.</div>
    <div class="chat-msg user">Rohan, 98765xxxx, Indore, need wooden bed and chairs</div>
    <div class="chat-msg">Thank you Rohan! We'll connect shortly. You can also book via WhatsApp. *Thank you for trusting Adarsh Group — Apno ka Vishwas.*</div>
  </div>

  <!-- STATS SECTION -->
  <section class="stats-section">
    <div class="container">
      <div class="stats-grid">
        <div class="stat-item animate-on-scroll">
          <h3 class="counter" data-target="28">0</h3>
          <p>Years of Experience</p>
        </div>
        <div class="stat-item animate-on-scroll">
          <h3 class="counter" data-target="5000">0</h3>
          <p>Happy Customers</p>
        </div>
        <div class="stat-item animate-on-scroll">
          <h3 class="counter" data-target="15">0</h3>
          <p>Expert Team Members</p>
        </div>
        <div class="stat-item animate-on-scroll">
          <h3 class="counter" data-target="2000">0</h3>
          <p>Projects Completed</p>
        </div>
      </div>
    </div>
  </section>

  <!-- LOCATION SYSTEM -->
  <section id="contact" class="container" style="margin-top:40px;">
    <h2 class="section-title">Find Our Location</h2>
    <div class="contact-flex">
      <div class="contact-info">
        <div style="margin-top: 20px;">
          <a href="https://maps.app.goo.gl/gVKhameFVHFrhUG69" target="_blank" class="btn-gold" style="margin-right: 10px;">
            <i class="fas fa-map-marked-alt"></i> View on Google Maps
          </a>
          <a href="https://www.google.com/maps/dir/?api=1&destination=23.2599,77.4126" target="_blank" class="btn-outline-gold">
            <i class="fas fa-directions"></i> Get Directions
          </a>
        </div>
      </div>
      <div class="contact-map">
        <!-- Google Maps Embed using the provided link (extracted coordinates) -->
        

  <!-- TESTIMONIALS SECTION -->
  <section class="testimonials-section container">
    <h2 class="section-title">What Our Clients Say</h2>
    <div class="testimonial-grid">
      <div class="testimonial-card animate-on-scroll">
        <div class="star-rating"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div>
        <p class="testimonial-text">"Adarsh Group built our dream home with such dedication and quality. The attention to detail in construction was remarkable."</p>
        <div class="testimonial-author"><div class="testimonial-avatar">RS</div><div class="testimonial-info"><h4>Rajesh Sharma</h4><p>Home Owner, Indore</p></div></div>
      </div>
      <div class="testimonial-card animate-on-scroll">
        <div class="star-rating"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div>
        <p class="testimonial-text">"The wooden furniture we got from Adarsh is still as good as new after 5 years. Custom-made wardrobes that perfectly fit our space."</p>
        <div class="testimonial-author"><div class="testimonial-avatar">PP</div><div class="testimonial-info"><h4>Priya Patel</h4><p>Interior Designer</p></div></div>
      </div>
      <div class="testimonial-card animate-on-scroll">
        <div class="star-rating"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div>
        <p class="testimonial-text">"Excellent crockery service for our event. Everything was pristine and well-packed. Highly recommend!"</p>
        <div class="testimonial-author"><div class="testimonial-avatar">AK</div><div class="testimonial-info"><h4>Arun Kumar</h4><p>Event Organizer</p></div></div>
      </div>
    </div>
  </section>

  <!-- FAQ SECTION -->
  <section class="faq-section">
    <div class="container">
      <h2 class="section-title">Frequently Asked Questions</h2>
      <div class="faq-container">
        <div class="faq-item"><div class="faq-question" onclick="toggleFaq(this)"><span>How do I get a quote for construction work?</span><i class="fas fa-chevron-down"></i></div><div class="faq-answer"><p>Call +91 72501 52182 or fill the inquiry form. Our team will visit your site and provide a detailed estimate.</p></div></div>
        <div class="faq-item"><div class="faq-question" onclick="toggleFaq(this)"><span>Do you offer custom wooden furniture?</span><i class="fas fa-chevron-down"></i></div><div class="faq-answer"><p>Yes! Share your requirements with dimensions, and our craftsmen will create exactly what you envision.</p></div></div>
        <div class="faq-item"><div class="faq-question" onclick="toggleFaq(this)"><span>What areas do you serve for crockery rental?</span><i class="fas fa-chevron-down"></i></div><div class="faq-answer"><p>We serve across Madhya Pradesh and nearby states. Contact +91 75418 05405 for details.</p></div></div>
        <div class="faq-item"><div class="faq-question" onclick="toggleFaq(this)"><span>What warranty on mattresses and sofas?</span><i class="fas fa-chevron-down"></i></div><div class="faq-answer"><p>Mattresses: 5-10 years, Sofas: 3-year structural warranty. Free service visits for defects.</p></div></div>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="container footer-content">
      <div class="footer-logo">
        <h3>ADARSH GROUP</h3>
        <p style="color:var(--gold);">Apno ka Vishwas</p>
        <p style="font-size:0.9rem;">Parivaar se Pragati tak<br>Local Roots, Big Vision</p>
        <p>📞 +91 98765 43210<br>
        +91 93047 37417<br>
        +91 97719 34097<br>
        +91 9852467050<br>
        +91 75418 05405<br>
        📍Bodhgaya (GAYA,BIHAR), India</p>
      </div>
      <div class="footer-links">
        <strong style="color:white;">Businesses</strong>
        <a href="#">Construction</a>
        <a href="#">Furniture</a>
        <a href="#">Sofa & Mattress</a>
        <a href="#">Crockery</a>
      </div>
      <div style="color:#ccc;">
        <strong style="color:white;">Connect</strong><br>
        <i class="fab fa-facebook"></i> /adarshgroup<br>
        <i class="fab fa-instagram"></i> @adarshgroup<br>
        🌐 www.adarshgroup.in<br>
        📧 info@adarshgroup.in
      </div>
    </div>
    <div class="container" style="text-align:center; padding-top:30px; border-top:1px solid #334; margin-top:30px;">
      <p style="color:#aaa;">&copy; Adarsh Group — Apno ka Vishwas. Family legacy since 1995.</p>
    </div>
  </footer>

  <!-- JavaScript -->
  <script>
    function toggleMobileMenu() { document.getElementById('navLinks').classList.toggle('active'); }
    window.addEventListener('scroll', function() {
      document.getElementById('header').classList.toggle('scrolled', window.scrollY > 50);
    });
    function setActiveNavLink() {
      let sections = document.querySelectorAll('section[id]'), current = '';
      sections.forEach(s => { if (scrollY >= (s.offsetTop-100)) current = s.getAttribute('id'); });
      document.querySelectorAll('.nav-link').forEach(link => {
        link.classList.remove('active');
        if (link.getAttribute('href').slice(1) === current) link.classList.add('active');
      });
    }
    window.addEventListener('scroll', setActiveNavLink);
    function toggleDarkMode() {
      document.body.classList.toggle('dark-mode');
      let icon = document.querySelector('#darkModeToggle i');
      if (document.body.classList.contains('dark-mode')) { icon.classList.replace('fa-moon','fa-sun'); localStorage.setItem('darkMode','enabled'); }
      else { icon.classList.replace('fa-sun','fa-moon'); localStorage.setItem('darkMode','disabled'); }
    }
    if (localStorage.getItem('darkMode') === 'enabled') { document.body.classList.add('dark-mode'); document.querySelector('#darkModeToggle i').classList.replace('fa-moon','fa-sun'); }
    function scrollToTop() { window.scrollTo({ top:0, behavior:'smooth' }); }
    window.addEventListener('scroll', function() { document.getElementById('backToTop').classList.toggle('visible', window.pageYOffset > 300); });
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); if (e.target.querySelector('.counter')) animateCounter(e.target.querySelector('.counter')); } });
    }, { threshold:0.1 });
    document.querySelectorAll('.animate-on-scroll, .animate-fade-left, .animate-fade-right, .animate-scale').forEach(el => observer.observe(el));
    function animateCounter(c) { let t=parseInt(c.dataset.target), s=t/(2000/16), i=0; const u=()=>{ i+=s; if(i<t) { c.textContent=Math.floor(i); requestAnimationFrame(u); } else c.textContent=t; }; u(); }
    function toggleFaq(e) { let i=e.parentElement; document.querySelectorAll('.faq-item').forEach(i=>i.classList.remove('active')); i.classList.add('active'); }
    function validateForm(f) { let v=true; f.querySelectorAll('input,textarea').forEach(i=>{ i.classList.remove('error'); if(i.hasAttribute('required')&&!i.value.trim()) { i.classList.add('error'); v=false; } }); return v; }
    document.querySelectorAll('.inquiry-form button').forEach(b=>{ b.addEventListener('click', function(e){ e.preventDefault(); let f=this.closest('.inquiry-form'); if(validateForm(f)) { let s=document.createElement('div'); s.className='success-message show'; s.textContent='Thank you! We will contact you shortly.'; f.appendChild(s); setTimeout(()=>{ f.reset(); s.remove(); },3000); } }); });
    document.querySelectorAll('a[href^="#"]').forEach(a=>{ a.addEventListener('click',function(e){ e.preventDefault(); let t=document.querySelector(this.getAttribute('href')); if(t) { t.scrollIntoView({behavior:'smooth'}); document.getElementById('navLinks').classList.remove('active'); } }); });
  </script>
</body>
</html>
```
