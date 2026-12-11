# Anand-academy<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Anad Academic | Modern Education</title>
  <!-- Google Fonts: Poppins for headings, Inter for body -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600&family=Poppins:wght@500;600;700&display=swap" rel="stylesheet">
  <style>
    /* ---------- CSS Reset & Base ---------- */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    :root {
      --navy: #1E3A8A;
      --white: #FFFFFF;
      --light-gray: #F3F4F6;
      --gold: #F59E0B;
      --text-dark: #1F2937;
      --text-muted: #4B5563;
      --shadow-sm: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
      --shadow-md: 0 10px 15px -3px rgba(0, 0, 0, 0.08), 0 4px 6px -2px rgba(0, 0, 0, 0.03);
      --border-radius: 16px;
      --border-radius-sm: 12px;
    }

    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--light-gray);
      color: var(--text-dark);
      line-height: 1.6;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
    }

    h1, h2, h3, h4 {
      font-family: 'Poppins', sans-serif;
      font-weight: 600;
      line-height: 1.3;
      color: var(--navy);
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    img {
      max-width: 100%;
      display: block;
    }

    .container {
      width: 100%;
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* ---------- Buttons ---------- */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-weight: 600;
      font-family: 'Inter', sans-serif;
      padding: 12px 28px;
      border-radius: 40px;
      transition: all 0.2s ease;
      cursor: pointer;
      border: none;
      font-size: 1rem;
    }

    .btn-primary {
      background-color: var(--gold);
      color: var(--navy);
      box-shadow: var(--shadow-sm);
    }

    .btn-primary:hover {
      background-color: #e08e0b;
      transform: translateY(-2px);
      box-shadow: var(--shadow-md);
    }

    .btn-outline {
      background: transparent;
      border: 2px solid var(--navy);
      color: var(--navy);
    }

    .btn-outline:hover {
      background: var(--navy);
      color: var(--white);
    }

    /* ---------- Header / Navbar ---------- */
    .navbar {
      background-color: var(--navy);
      color: var(--white);
      padding: 16px 0;
      box-shadow: var(--shadow-sm);
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .nav-container {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      font-family: 'Poppins', sans-serif;
      font-weight: 700;
      font-size: 1.6rem;
      color: var(--white);
      letter-spacing: -0.5px;
    }

    .logo span {
      color: var(--gold);
    }

    .nav-links {
      display: flex;
      gap: 32px;
      align-items: center;
    }

    .nav-links a {
      color: var(--white);
      font-weight: 500;
      font-size: 0.95rem;
      transition: color 0.2s;
      position: relative;
    }

    .nav-links a:hover {
      color: var(--gold);
    }

    .nav-links a::after {
      content: '';
      position: absolute;
      bottom: -4px;
      left: 0;
      width: 0;
      height: 2px;
      background: var(--gold);
      transition: width 0.2s;
    }

    .nav-links a:hover::after {
      width: 100%;
    }

    /* Hamburger menu */
    .hamburger {
      display: none;
      flex-direction: column;
      cursor: pointer;
      gap: 6px;
      background: transparent;
      border: none;
      padding: 8px;
    }

    .hamburger .bar {
      width: 26px;
      height: 3px;
      background-color: var(--white);
      border-radius: 4px;
      transition: 0.2s;
    }

    /* Mobile nav */
    @media (max-width: 768px) {
      .nav-links {
        position: fixed;
        top: 72px;
        left: 0;
        width: 100%;
        background-color: var(--navy);
        flex-direction: column;
        padding: 24px 0 32px;
        gap: 20px;
        transform: translateY(-150%);
        transition: transform 0.3s ease;
        box-shadow: var(--shadow-md);
        opacity: 0;
        pointer-events: none;
        z-index: 99;
      }

      .nav-links.active {
        transform: translateY(0);
        opacity: 1;
        pointer-events: auto;
      }

      .nav-links a {
        font-size: 1.1rem;
      }

      .hamburger {
        display: flex;
      }

      .nav-links a::after {
        display: none;
      }
    }

    /* ---------- Hero Section ---------- */
    .hero {
      padding: 60px 0 70px;
      background: linear-gradient(145deg, #f9fafb 0%, #ffffff 100%);
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 48px;
      align-items: center;
    }

    .hero-content h1 {
      font-size: 3rem;
      color: var(--navy);
      margin-bottom: 20px;
      line-height: 1.2;
    }

    .hero-content p {
      font-size: 1.125rem;
      color: var(--text-muted);
      margin-bottom: 32px;
      max-width: 500px;
    }

    .hero-buttons {
      display: flex;
      gap: 16px;
      flex-wrap: wrap;
    }

    .hero-image {
      background: var(--navy);
      border-radius: var(--border-radius);
      padding: 24px;
      box-shadow: var(--shadow-md);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 280px;
    }

    .hero-image .placeholder-icon {
      color: var(--white);
      font-size: 6rem;
      opacity: 0.9;
      font-family: 'Poppins', sans-serif;
      font-weight: 700;
      letter-spacing: -4px;
    }

    @media (max-width: 900px) {
      .hero-grid {
        grid-template-columns: 1fr;
        gap: 32px;
      }
      .hero-content h1 {
        font-size: 2.4rem;
      }
      .hero-image {
        min-height: 200px;
      }
    }

    @media (max-width: 480px) {
      .hero-content h1 {
        font-size: 2rem;
      }
      .btn {
        padding: 10px 22px;
        font-size: 0.95rem;
      }
    }

    /* ---------- Features / Stats Section ---------- */
    .stats {
      background: var(--white);
      padding: 50px 0;
      border-bottom: 1px solid #e5e7eb;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 24px;
      text-align: center;
    }

    .stat-item h3 {
      font-size: 2.2rem;
      color: var(--navy);
      margin-bottom: 4px;
    }

    .stat-item p {
      color: var(--text-muted);
      font-weight: 500;
      font-size: 0.95rem;
    }

    .stat-item .gold {
      color: var(--gold);
    }

    @media (max-width: 700px) {
      .stats-grid {
        grid-template-columns: 1fr 1fr;
        gap: 32px;
      }
    }

    @media (max-width: 400px) {
      .stats-grid {
        grid-template-columns: 1fr;
      }
    }

    /* ---------- Courses Section ---------- */
    .courses {
      padding: 70px 0;
    }

    .section-header {
      text-align: center;
      margin-bottom: 48px;
    }

    .section-header h2 {
      font-size: 2.4rem;
      margin-bottom: 12px;
    }

    .section-header p {
      color: var(--text-muted);
      max-width: 600px;
      margin: 0 auto;
      font-size: 1.05rem;
    }

    .course-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 30px;
    }

    .course-card {
      background: var(--white);
      border-radius: var(--border-radius);
      padding: 30px 24px;
      box-shadow: var(--shadow-sm);
      transition: transform 0.25s ease, box-shadow 0.25s ease;
      display: flex;
      flex-direction: column;
      border: 1px solid #f0f0f0;
    }

    .course-card:hover {
      transform: translateY(-6px);
      box-shadow: var(--shadow-md);
    }

    .course-icon {
      background: var(--light-gray);
      width: 56px;
      height: 56px;
      border-radius: 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.8rem;
      margin-bottom: 20px;
      color: var(--navy);
      font-weight: 700;
    }

    .course-card h3 {
      font-size: 1.35rem;
      margin-bottom: 10px;
    }

    .course-card p {
      color: var(--text-muted);
      font-size: 0.95rem;
      margin-bottom: 24px;
      flex-grow: 1;
    }

    .course-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-top: 1px solid #eef2f6;
      padding-top: 18px;
      margin-top: auto;
    }

    .course-meta span {
      font-weight: 600;
      color: var(--navy);
    }

    .course-meta .price {
      color: var(--gold);
      font-size: 1.2rem;
    }

    /* ---------- Testimonial / CTA Section ---------- */
    .cta-section {
      background: var(--navy);
      padding: 60px 0;
      color: var(--white);
      margin: 40px 0 0;
    }

    .cta-grid {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 40px;
      flex-wrap: wrap;
    }

    .cta-text h2 {
      color: var(--white);
      font-size: 2rem;
      margin-bottom: 12px;
    }

    .cta-text p {
      opacity: 0.85;
      max-width: 500px;
      font-size: 1.05rem;
    }

    @media (max-width: 700px) {
      .cta-grid {
        flex-direction: column;
        text-align: center;
      }
      .cta-text h2 {
        font-size: 1.8rem;
      }
    }

    /* ---------- Footer ---------- */
    .footer {
      background: #0F172A;
      color: #CBD5E1;
      padding: 48px 0 24px;
      margin-top: auto;
    }

    .footer-grid {
      display: grid;
      grid-template-columns: 2fr 1fr 1fr 1fr;
      gap: 40px;
      margin-bottom: 40px;
    }

    .footer-brand .logo {
      font-size: 1.6rem;
      margin-bottom: 16px;
      display: inline-block;
    }

    .footer-brand p {
      max-width: 260px;
      font-size: 0.95rem;
      line-height: 1.7;
      color: #94A3B8;
    }

    .footer-col h4 {
      color: var(--white);
      font-family: 'Poppins', sans-serif;
      margin-bottom: 20px;
      font-size: 1.1rem;
    }

    .footer-col ul {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .footer-col ul a {
      color: #94A3B8;
      transition: color 0.2s;
      font-size: 0.95rem;
    }

    .footer-col ul a:hover {
      color: var(--gold);
    }

    .footer-bottom {
      border-top: 1px solid #1E293B;
      padding-top: 24px;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 16px;
      font-size: 0.9rem;
      color: #64748B;
    }

    @media (max-width: 800px) {
      .footer-grid {
        grid-template-columns: 1fr 1fr;
      }
      .footer-brand {
        grid-column: span 2;
      }
    }

    @media (max-width: 500px) {
      .footer-grid {
        grid-template-columns: 1fr;
      }
      .footer-brand {
        grid-column: span 1;
      }
      .footer-bottom {
        flex-direction: column;
        text-align: center;
      }
    }

    /* Utility */
    .text-gold {
      color: var(--gold);
    }
  </style>
</head>
<body>

  <!-- ========== HEADER / NAV ========== -->
  <header class="navbar">
    <div class="container nav-container">
      <a href="#" class="logo">Anad<span>Academic</span></a>

      <nav class="nav-links" id="navLinks">
        <a href="#home">Home</a>
        <a href="#courses">Courses</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
        <a href="#" class="btn btn-primary" style="padding: 8px 22px; font-size: 0.9rem;">Enroll Now</a>
      </nav>

      <button class="hamburger" id="hamburgerBtn" aria-label="Toggle navigation">
        <span class="bar"></span>
        <span class="bar"></span>
        <span class="bar"></span>
      </button>
    </div>
  </header>

  <main>
    <!-- ========== HERO ========== -->
    <section class="hero" id="home">
      <div class="container hero-grid">
        <div class="hero-content">
          <h1>Unlock Your Potential with Anad Academic</h1>
          <p>World-class learning experience designed for the modern student. Expert-led courses, flexible schedules, and a community that lifts you higher.</p>
          <div class="hero-buttons">
            <a href="#courses" class="btn btn-primary">Explore Courses</a>
            <a href="#about" class="btn btn-outline">Learn More</a>
          </div>
        </div>
        <div class="hero-image">
          <div class="placeholder-icon">AA</div>
        </div>
      </div>
    </section>

    <!-- ========== STATS ========== -->
    <section class="stats">
      <div class="container stats-grid">
        <div class="stat-item">
          <h3>10k+</h3>
          <p>Active Students</p>
        </div>
        <div class="stat-item">
          <h3>150+</h3>
          <p>Expert Instructors</p>
        </div>
        <div class="stat-item">
          <h3 class="gold">98%</h3>
          <p>Satisfaction Rate</p>
        </div>
        <div class="stat-item">
          <h3>50+</h3>
          <p>Courses Available</p>
        </div>
      </div>
    </section>

    <!-- ========== COURSES ========== -->
    <section class="courses" id="courses">
      <div class="container">
        <div class="section-header">
          <h2>Popular Courses</h2>
          <p>Choose from our most sought-after programs designed to boost your career.</p>
        </div>

        <div class="course-grid">
          <!-- Course 1 -->
          <article class="course-card">
            <div class="course-icon">📊</div>
            <h3>Data Science Fundamentals</h3>
            <p>Master Python, statistics, and machine learning basics to start your data journey.</p>
            <div class="course-meta">
              <span>12 Weeks</span>
              <span class="price">$199</span>
            </div>
          </article>

          <!-- Course 2 -->
          <article class="course-card">
            <div class="course-icon">💻</div>
            <h3>Full-Stack Web Development</h3>
            <p>Build modern web apps with React, Node.js, and MongoDB. Project-based learning.</p>
            <div class="course-meta">
              <span>16 Weeks</span>
              <span class="price">$249</span>
            </div>
          </article>

          <!-- Course 3 -->
          <article class="course-card">
            <div class="course-icon">📈</div>
            <h3>Business Analytics</h3>
            <p>Turn data into decisions with Excel, SQL, and Tableau for business growth.</p>
            <div class="course-meta">
              <span>8 Weeks</span>
              <span class="price">$149</span>
            </div>
          </article>

          <!-- Course 4 -->
          <article class="course-card">
            <div class="course-icon">🎨</div>
            <h3>UI/UX Design Masterclass</h3>
            <p>Learn user-centered design, Figma, and prototyping from industry experts.</p>
            <div class="course-meta">
              <span>10 Weeks</span>
              <span class="price">$179</span>
            </div>
          </article>

          <!-- Course 5 -->
          <article class="course-card">
            <div class="course-icon">🤖</div>
            <h3>AI & Machine Learning</h3>
            <p>Dive into neural networks, NLP, and model deployment with hands-on projects.</p>
            <div class="course-meta">
              <span>14 Weeks</span>
              <span class="price">$299</span>
            </div>
          </article>

          <!-- Course 6 -->
          <article class="course-card">
            <div class="course-icon">☁️</div>
            <h3>Cloud Computing (AWS)</h3>
            <p>Prepare for AWS certification and learn to architect scalable cloud solutions.</p>
            <div class="course-meta">
              <span>9 Weeks</span>
              <span class="price">$189</span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- ========== CTA / ABOUT SHORT ========== -->
    <section class="cta-section" id="about">
      <div class="container cta-grid">
        <div class="cta-text">
          <h2>Start Learning Today</h2>
          <p>Join thousands of students who have transformed their careers with Anad Academic. Get access to all courses, mentors, and community support.</p>
        </div>
        <a href="#" class="btn btn-primary" style="background: var(--gold); color: var(--navy); padding: 16px 36px; font-size: 1.1rem;">Get Started</a>
      </div>
    </section>
  </main>

  <!-- ========== FOOTER ========== -->
  <footer class="footer" id="contact">
    <div class="container">
      <div class="footer-grid">
        <div class="footer-brand">
          <a href="#" class="logo">Anad<span>Academic</span></a>
          <p>Empowering learners worldwide with modern, accessible, and career-focused education.</p>
        </div>

        <div class="footer-col">
          <h4>Programs</h4>
          <ul>
            <li><a href="#">Data Science</a></li>
            <li><a href="#">Web Development</a></li>
            <li><a href="#">AI & ML</a></li>
            <li><a href="#">Design</a></li>
          </ul>
        </div>

        <div class="footer-col">
          <h4>Company</h4>
          <ul>
            <li><a href="#">About Us</a></li>
            <li><a href="#">Careers</a></li>
            <li><a href="#">Blog</a></li>
            <li><a href="#">Contact</a></li>
          </ul>
        </div>

        <div class="footer-col">
          <h4>Support</h4>
          <ul>
            <li><a href="#">Help Center</a></li>
            <li><a href="#">Terms of Service</a></li>
            <li><a href="#">Privacy Policy</a></li>
            <li><a href="#">FAQs</a></li>
          </ul>
        </div>
      </div>

      <div class="footer-bottom">
        <span>&copy; 2025 Anad Academic. All rights reserved.</span>
        <span>Designed for modern learners.</span>
      </div>
    </div>
  </footer>

  <!-- ========== JAVASCRIPT ========== -->
  <script>
    (function() {
      // Hamburger menu toggle
      const hamburger = document.getElementById('hamburgerBtn');
      const navLinks = document.getElementById('navLinks');

      if (hamburger && navLinks) {
        hamburger.addEventListener('click', function(e) {
          e.stopPropagation();
          navLinks.classList.toggle('active');
        });

        // Close menu when clicking a link (for better UX)
        navLinks.querySelectorAll('a').forEach(link => {
          link.addEventListener('click', () => {
            navLinks.classList.remove('active');
          });
        });

        // Close menu when clicking outside
        document.addEventListener('click', function(event) {
          if (!navLinks.contains(event.target) && !hamburger.contains(event.target)) {
            navLinks.classList.remove('active');
          }
        });
      }

      // Smooth scroll for anchor links (optional enhancement)
      document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function(e) {
          const href = this.getAttribute('href');
          if (href === '#') return;
          const target = document.querySelector(href);
          if (target) {
            e.preventDefault();
            target.scrollIntoView({ behavior: 'smooth', block: 'start' });
          }
        });
      });
    })();
  </script>
</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Anad Academic | Modern Education</title>
  <!-- Google Fonts: Poppins for headings, Inter for body -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600&family=Poppins:wght@500;600;700&display=swap" rel="stylesheet">
  <style>
    /* ---------- CSS Reset & Base ---------- */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    :root {
      --navy: #1E3A8A;
      --white: #FFFFFF;
      --light-gray: #F3F4F6;
      --gold: #F59E0B;
      --text-dark: #1F2937;
      --text-muted: #4B5563;
      --shadow-sm: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
      --shadow-md: 0 10px 15px -3px rgba(0, 0, 0, 0.08), 0 4px 6px -2px rgba(0, 0, 0, 0.03);
      --border-radius: 16px;
      --border-radius-sm: 12px;
    }

    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--light-gray);
      color: var(--text-dark);
      line-height: 1.6;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
    }

    h1, h2, h3, h4 {
      font-family: 'Poppins', sans-serif;
      font-weight: 600;
      line-height: 1.3;
      color: var(--navy);
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    img {
      max-width: 100%;
      display: block;
    }

    .container {
      width: 100%;
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* ---------- Buttons ---------- */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-weight: 600;
      font-family: 'Inter', sans-serif;
      padding: 12px 28px;
      border-radius: 40px;
      transition: all 0.2s ease;
      cursor: pointer;
      border: none;
      font-size: 1rem;
    }

    .btn-primary {
      background-color: var(--gold);
      color: var(--navy);
      box-shadow: var(--shadow-sm);
    }

    .btn-primary:hover {
      background-color: #e08e0b;
      transform: translateY(-2px);
      box-shadow: var(--shadow-md);
    }

    .btn-outline {
      background: transparent;
      border: 2px solid var(--navy);
      color: var(--navy);
    }

    .btn-outline:hover {
      background: var(--navy);
      color: var(--white);
    }

    /* ---------- Header / Navbar ---------- */
    .navbar {
      background-color: var(--navy);
      color: var(--white);
      padding: 16px 0;
      box-shadow: var(--shadow-sm);
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .nav-container {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      font-family: 'Poppins', sans-serif;
      font-weight: 700;
      font-size: 1.6rem;
      color: var(--white);
      letter-spacing: -0.5px;
    }

    .logo span {
      color: var(--gold);
    }

    .nav-links {
      display: flex;
      gap: 32px;
      align-items: center;
    }

    .nav-links a {
      color: var(--white);
      font-weight: 500;
      font-size: 0.95rem;
      transition: color 0.2s;
      position: relative;
    }

    .nav-links a:hover {
      color: var(--gold);
    }

    .nav-links a::after {
      content: '';
      position: absolute;
      bottom: -4px;
      left: 0;
      width: 0;
      height: 2px;
      background: var(--gold);
      transition: width 0.2s;
    }

    .nav-links a:hover::after {
      width: 100%;
    }

    /* Hamburger menu */
    .hamburger {
      display: none;
      flex-direction: column;
      cursor: pointer;
      gap: 6px;
      background: transparent;
      border: none;
      padding: 8px;
    }

    .hamburger .bar {
      width: 26px;
      height: 3px;
      background-color: var(--white);
      border-radius: 4px;
      transition: 0.2s;
    }

    /* Mobile nav */
    @media (max-width: 768px) {
      .nav-links {
        position: fixed;
        top: 72px;
        left: 0;
        width: 100%;
        background-color: var(--navy);
        flex-direction: column;
        padding: 24px 0 32px;
        gap: 20px;
        transform: translateY(-150%);
        transition: transform 0.3s ease;
        box-shadow: var(--shadow-md);
        opacity: 0;
        pointer-events: none;
        z-index: 99;
      }

      .nav-links.active {
        transform: translateY(0);
        opacity: 1;
        pointer-events: auto;
      }

      .nav-links a {
        font-size: 1.1rem;
      }

      .hamburger {
        display: flex;
      }

      .nav-links a::after {
        display: none;
      }
    }

    /* ---------- Hero Section ---------- */
    .hero {
      padding: 60px 0 70px;
      background: linear-gradient(145deg, #f9fafb 0%, #ffffff 100%);
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 48px;
      align-items: center;
    }

    .hero-content h1 {
      font-size: 3rem;
      color: var(--navy);
      margin-bottom: 20px;
      line-height: 1.2;
    }

    .hero-content p {
      font-size: 1.125rem;
      color: var(--text-muted);
      margin-bottom: 32px;
      max-width: 500px;
    }

    .hero-buttons {
      display: flex;
      gap: 16px;
      flex-wrap: wrap;
    }

    .hero-image {
      background: var(--navy);
      border-radius: var(--border-radius);
      padding: 24px;
      box-shadow: var(--shadow-md);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 280px;
    }

    .hero-image .placeholder-icon {
      color: var(--white);
      font-size: 6rem;
      opacity: 0.9;
      font-family: 'Poppins', sans-serif;
      font-weight: 700;
      letter-spacing: -4px;
    }

    @media (max-width: 900px) {
      .hero-grid {
        grid-template-columns: 1fr;
        gap: 32px;
      }
      .hero-content h1 {
        font-size: 2.4rem;
      }
      .hero-image {
        min-height: 200px;
      }
    }

    @media (max-width: 480px) {
      .hero-content h1 {
        font-size: 2rem;
      }
      .btn {
        padding: 10px 22px;
        font-size: 0.95rem;
      }
    }

    /* ---------- Features / Stats Section ---------- */
    .stats {
      background: var(--white);
      padding: 50px 0;
      border-bottom: 1px solid #e5e7eb;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 24px;
      text-align: center;
    }

    .stat-item h3 {
      font-size: 2.2rem;
      color: var(--navy);
      margin-bottom: 4px;
    }

    .stat-item p {
      color: var(--text-muted);
      font-weight: 500;
      font-size: 0.95rem;
    }

    .stat-item .gold {
      color: var(--gold);
    }

    @media (max-width: 700px) {
      .stats-grid {
        grid-template-columns: 1fr 1fr;
        gap: 32px;
      }
    }

    @media (max-width: 400px) {
      .stats-grid {
        grid-template-columns: 1fr;
      }
    }

    /* ---------- Courses Section ---------- */
    .courses {
      padding: 70px 0;
    }

    .section-header {
      text-align: center;
      margin-bottom: 48px;
    }

    .section-header h2 {
      font-size: 2.4rem;
      margin-bottom: 12px;
    }

    .section-header p {
      color: var(--text-muted);
      max-width: 600px;
      margin: 0 auto;
      font-size: 1.05rem;
    }

    .course-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 30px;
    }

    .course-card {
      background: var(--white);
      border-radius: var(--border-radius);
      padding: 30px 24px;
      box-shadow: var(--shadow-sm);
      transition: transform 0.25s ease, box-shadow 0.25s ease;
      display: flex;
      flex-direction: column;
      border: 1px solid #f0f0f0;
    }

    .course-card:hover {
      transform: translateY(-6px);
      box-shadow: var(--shadow-md);
    }

    .course-icon {
      background: var(--light-gray);
      width: 56px;
      height: 56px;
      border-radius: 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.8rem;
      margin-bottom: 20px;
      color: var(--navy);
      font-weight: 700;
    }

    .course-card h3 {
      font-size: 1.35rem;
      margin-bottom: 10px;
    }

    .course-card p {
      color: var(--text-muted);
      font-size: 0.95rem;
      margin-bottom: 24px;
      flex-grow: 1;
    }

    .course-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-top: 1px solid #eef2f6;
      padding-top: 18px;
      margin-top: auto;
    }

    .course-meta span {
      font-weight: 600;
      color: var(--navy);
    }

    .course-meta .price {
      color: var(--gold);
      font-size: 1.2rem;
    }

    /* ---------- Testimonial / CTA Section ---------- */
    .cta-section {
      background: var(--navy);
      padding: 60px 0;
      color: var(--white);
      margin: 40px 0 0;
    }

    .cta-grid {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 40px;
      flex-wrap: wrap;
    }

    .cta-text h2 {
      color: var(--white);
      font-size: 2rem;
      margin-bottom: 12px;
    }

    .cta-text p {
      opacity: 0.85;
      max-width: 500px;
      font-size: 1.05rem;
    }

    @media (max-width: 700px) {
      .cta-grid {
        flex-direction: column;
        text-align: center;
      }
      .cta-text h2 {
        font-size: 1.8rem;
      }
    }

    /* ---------- Footer ---------- */
    .footer {
      background: #0F172A;
      color: #CBD5E1;
      padding: 48px 0 24px;
      margin-top: auto;
    }

    .footer-grid {
      display: grid;
      grid-template-columns: 2fr 1fr 1fr 1fr;
      gap: 40px;
      margin-bottom: 40px;
    }

    .footer-brand .logo {
      font-size: 1.6rem;
      margin-bottom: 16px;
      display: inline-block;
    }

    .footer-brand p {
      max-width: 260px;
      font-size: 0.95rem;
      line-height: 1.7;
      color: #94A3B8;
    }

    .footer-col h4 {
      color: var(--white);
      font-family: 'Poppins', sans-serif;
      margin-bottom: 20px;
      font-size: 1.1rem;
    }

    .footer-col ul {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .footer-col ul a {
      color: #94A3B8;
      transition: color 0.2s;
      font-size: 0.95rem;
    }

    .footer-col ul a:hover {
      color: var(--gold);
    }

    .footer-bottom {
      border-top: 1px solid #1E293B;
      padding-top: 24px;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 16px;
      font-size: 0.9rem;
      color: #64748B;
    }

    @media (max-width: 800px) {
      .footer-grid {
        grid-template-columns: 1fr 1fr;
      }
      .footer-brand {
        grid-column: span 2;
      }
    }

    @media (max-width: 500px) {
      .footer-grid {
        grid-template-columns: 1fr;
      }
      .footer-brand {
        grid-column: span 1;
      }
      .footer-bottom {
        flex-direction: column;
        text-align: center;
      }
    }

    /* Utility */
    .text-gold {
      color: var(--gold);
    }
  </style>
</head>
<body>

  <!-- ========== HEADER / NAV ========== -->
  <header class="navbar">
    <div class="container nav-container">
      <a href="#" class="logo">Anad<span>Academic</span></a>

      <nav class="nav-links" id="navLinks">
        <a href="#home">Home</a>
        <a href="#courses">Courses</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
        <a href="#" class="btn btn-primary" style="padding: 8px 22px; font-size: 0.9rem;">Enroll Now</a>
      </nav>

      <button class="hamburger" id="hamburgerBtn" aria-label="Toggle navigation">
        <span class="bar"></span>
        <span class="bar"></span>
        <span class="bar"></span>
      </button>
    </div>
  </header>

  <main>
    <!-- ========== HERO ========== -->
    <section class="hero" id="home">
      <div class="container hero-grid">
        <div class="hero-content">
          <h1>Unlock Your Potential with Anad Academic</h1>
          <p>World-class learning experience designed for the modern student. Expert-led courses, flexible schedules, and a community that lifts you higher.</p>
          <div class="hero-buttons">
            <a href="#courses" class="btn btn-primary">Explore Courses</a>
            <a href="#about" class="btn btn-outline">Learn More</a>
          </div>
        </div>
        <div class="hero-image">
          <div class="placeholder-icon">AA</div>
        </div>
      </div>
    </section>

    <!-- ========== STATS ========== -->
    <section class="stats">
      <div class="container stats-grid">
        <div class="stat-item">
          <h3>10k+</h3>
          <p>Active Students</p>
        </div>
        <div class="stat-item">
          <h3>150+</h3>
          <p>Expert Instructors</p>
        </div>
        <div class="stat-item">
          <h3 class="gold">98%</h3>
          <p>Satisfaction Rate</p>
        </div>
        <div class="stat-item">
          <h3>50+</h3>
          <p>Courses Available</p>
        </div>
      </div>
    </section>

    <!-- ========== COURSES ========== -->
    <section class="courses" id="courses">
      <div class="container">
        <div class="section-header">
          <h2>Popular Courses</h2>
          <p>Choose from our most sought-after programs designed to boost your career.</p>
        </div>

        <div class="course-grid">
          <!-- Course 1 -->
          <article class="course-card">
            <div class="course-icon">📊</div>
            <h3>Data Science Fundamentals</h3>
            <p>Master Python, statistics, and machine learning basics to start your data journey.</p>
            <div class="course-meta">
              <span>12 Weeks</span>
              <span class="price">$199</span>
            </div>
          </article>

          <!-- Course 2 -->
          <article class="course-card">
            <div class="course-icon">💻</div>
            <h3>Full-Stack Web Development</h3>
            <p>Build modern web apps with React, Node.js, and MongoDB. Project-based learning.</p>
            <div class="course-meta">
              <span>16 Weeks</span>
              <span class="price">$249</span>
            </div>
          </article>

          <!-- Course 3 -->
          <article class="course-card">
            <div class="course-icon">📈</div>
            <h3>Business Analytics</h3>
            <p>Turn data into decisions with Excel, SQL, and Tableau for business growth.</p>
            <div class="course-meta">
              <span>8 Weeks</span>
              <span class="price">$149</span>
            </div>
          </article>

          <!-- Course 4 -->
          <article class="course-card">
            <div class="course-icon">🎨</div>
            <h3>UI/UX Design Masterclass</h3>
            <p>Learn user-centered design, Figma, and prototyping from industry experts.</p>
            <div class="course-meta">
              <span>10 Weeks</span>
              <span class="price">$179</span>
            </div>
          </article>

          <!-- Course 5 -->
          <article class="course-card">
            <div class="course-icon">🤖</div>
            <h3>AI & Machine Learning</h3>
            <p>Dive into neural networks, NLP, and model deployment with hands-on projects.</p>
            <div class="course-meta">
              <span>14 Weeks</span>
              <span class="price">$299</span>
            </div>
          </article>

          <!-- Course 6 -->
          <article class="course-card">
            <div class="course-icon">☁️</div>
            <h3>Cloud Computing (AWS)</h3>
            <p>Prepare for AWS certification and learn to architect scalable cloud solutions.</p>
            <div class="course-meta">
              <span>9 Weeks</span>
              <span class="price">$189</span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- ========== CTA / ABOUT SHORT ========== -->
    <section class="cta-section" id="about">
      <div class="container cta-grid">
        <div class="cta-text">
          <h2>Start Learning Today</h2>
          <p>Join thousands of students who have transformed their careers with Anad Academic. Get access to all courses, mentors, and community support.</p>
        </div>
        <a href="#" class="btn btn-primary" style="background: var(--gold); color: var(--navy); padding: 16px 36px; font-size: 1.1rem;">Get Started</a>
      </div>
    </section>
  </main>

  <!-- ========== FOOTER ========== -->
  <footer class="footer" id="contact">
    <div class="container">
      <div class="footer-grid">
        <div class="footer-brand">
          <a href="#" class="logo">Anad<span>Academic</span></a>
          <p>Empowering learners worldwide with modern, accessible, and career-focused education.</p>
        </div>

        <div class="footer-col">
          <h4>Programs</h4>
          <ul>
            <li><a href="#">Data Science</a></li>
            <li><a href="#">Web Development</a></li>
            <li><a href="#">AI & ML</a></li>
            <li><a href="#">Design</a></li>
          </ul>
        </div>

        <div class="footer-col">
          <h4>Company</h4>
          <ul>
            <li><a href="#">About Us</a></li>
            <li><a href="#">Careers</a></li>
            <li><a href="#">Blog</a></li>
            <li><a href="#">Contact</a></li>
          </ul>
        </div>

        <div class="footer-col">
          <h4>Support</h4>
          <ul>
            <li><a href="#">Help Center</a></li>
            <li><a href="#">Terms of Service</a></li>
            <li><a href="#">Privacy Policy</a></li>
            <li><a href="#">FAQs</a></li>
          </ul>
        </div>
      </div>

      <div class="footer-bottom">
        <span>&copy; 2025 Anad Academic. All rights reserved.</span>
        <span>Designed for modern learners.</span>
      </div>
    </div>
  </footer>

  <!-- ========== JAVASCRIPT ========== -->
  <script>
    (function() {
      // Hamburger menu toggle
      const hamburger = document.getElementById('hamburgerBtn');
      const navLinks = document.getElementById('navLinks');

      if (hamburger && navLinks) {
        hamburger.addEventListener('click', function(e) {
          e.stopPropagation();
          navLinks.classList.toggle('active');
        });

        // Close menu when clicking a link (for better UX)
        navLinks.querySelectorAll('a').forEach(link => {
          link.addEventListener('click', () => {
            navLinks.classList.remove('active');
          });
        });

        // Close menu when clicking outside
        document.addEventListener('click', function(event) {
          if (!navLinks.contains(event.target) && !hamburger.contains(event.target)) {
            navLinks.classList.remove('active');
          }
        });
      }

      // Smooth scroll for anchor links (optional enhancement)
      document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function(e) {
          const href = this.getAttribute('href');
          if (href === '#') return;
          const target = document.querySelector(href);
          if (target) {
            e.preventDefault();
            target.scrollIntoView({ behavior: 'smooth', block: 'start' });
          }
        });
      });
    })();
  </script>
</body>
</html>Here is the complete, responsive HTML/CSS/JavaScript code for the "Anad Academic" educational website. It's a single, self-contained file ready to run.
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Anad Academic | Modern Education</title>
  <!-- Google Fonts: Poppins for headings, Inter for body -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600&family=Poppins:wght@500;600;700&display=swap" rel="stylesheet">
  <style>
    /* ---------- CSS Reset & Base ---------- */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    :root {
      --navy: #1E3A8A;
      --white: #FFFFFF;
      --light-gray: #F3F4F6;
      --gold: #F59E0B;
      --text-dark: #1F2937;
      --text-muted: #4B5563;
      --shadow-sm: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
      --shadow-md: 0 10px 15px -3px rgba(0, 0, 0, 0.08), 0 4px 6px -2px rgba(0, 0, 0, 0.03);
      --border-radius: 16px;
      --border-radius-sm: 12px;
    }

    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--light-gray);
      color: var(--text-dark);
      line-height: 1.6;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
    }

    h1, h2, h3, h4 {
      font-family: 'Poppins', sans-serif;
      font-weight: 600;
      line-height: 1.3;
      color: var(--navy);
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    img {
      max-width: 100%;
      display: block;
    }

    .container {
      width: 100%;
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* ---------- Buttons ---------- */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-weight: 600;
      font-family: 'Inter', sans-serif;
      padding: 12px 28px;
      border-radius: 40px;
      transition: all 0.2s ease;
      cursor: pointer;
      border: none;
      font-size: 1rem;
    }

    .btn-primary {
      background-color: var(--gold);
      color: var(--navy);
      box-shadow: var(--shadow-sm);
    }

    .btn-primary:hover {
      background-color: #e08e0b;
      transform: translateY(-2px);
      box-shadow: var(--shadow-md);
    }

    .btn-outline {
      background: transparent;
      border: 2px solid var(--navy);
      color: var(--navy);
    }

    .btn-outline:hover {
      background: var(--navy);
      color: var(--white);
    }

    /* ---------- Header / Navbar ---------- */
    .navbar {
      background-color: var(--navy);
      color: var(--white);
      padding: 16px 0;
      box-shadow: var(--shadow-sm);
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .nav-container {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      font-family: 'Poppins', sans-serif;
      font-weight: 700;
      font-size: 1.6rem;
      color: var(--white);
      letter-spacing: -0.5px;
    }

    .logo span {
      color: var(--gold);
    }

    .nav-links {
      display: flex;
      gap: 32px;
      align-items: center;
    }

    .nav-links a {
      color: var(--white);
      font-weight: 500;
      font-size: 0.95rem;
      transition: color 0.2s;
      position: relative;
    }

    .nav-links a:hover {
      color: var(--gold);
    }

    .nav-links a::after {
      content: '';
      position: absolute;
      bottom: -4px;
      left: 0;
      width: 0;
      height: 2px;
      background: var(--gold);
      transition: width 0.2s;
    }

    .nav-links a:hover::after {
      width: 100%;
    }

    /* Hamburger menu */
    .hamburger {
      display: none;
      flex-direction: column;
      cursor: pointer;
      gap: 6px;
      background: transparent;
      border: none;
      padding: 8px;
    }

    .hamburger .bar {
      width: 26px;
      height: 3px;
      background-color: var(--white);
      border-radius: 4px;
      transition: 0.2s;
    }

    /* Mobile nav */
    @media (max-width: 768px) {
      .nav-links {
        position: fixed;
        top: 72px;
        left: 0;
        width: 100%;
        background-color: var(--navy);
        flex-direction: column;
        padding: 24px 0 32px;
        gap: 20px;
        transform: translateY(-150%);
        transition: transform 0.3s ease;
        box-shadow: var(--shadow-md);
        opacity: 0;
        pointer-events: none;
        z-index: 99;
      }

      .nav-links.active {
        transform: translateY(0);
        opacity: 1;
        pointer-events: auto;
      }

      .nav-links a {
        font-size: 1.1rem;
      }

      .hamburger {
        display: flex;
      }

      .nav-links a::after {
        display: none;
      }
    }

    /* ---------- Hero Section ---------- */
    .hero {
      padding: 60px 0 70px;
      background: linear-gradient(145deg, #f9fafb 0%, #ffffff 100%);
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 48px;
      align-items: center;
    }

    .hero-content h1 {
      font-size: 3rem;
      color: var(--navy);
      margin-bottom: 20px;
      line-height: 1.2;
    }

    .hero-content p {
      font-size: 1.125rem;
      color: var(--text-muted);
      margin-bottom: 32px;
      max-width: 500px;
    }

    .hero-buttons {
      display: flex;
      gap: 16px;
      flex-wrap: wrap;
    }

    .hero-image {
      background: var(--navy);
      border-radius: var(--border-radius);
      padding: 24px;
      box-shadow: var(--shadow-md);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 280px;
    }

    .hero-image .placeholder-icon {
      color: var(--white);
      font-size: 6rem;
      opacity: 0.9;
      font-family: 'Poppins', sans-serif;
      font-weight: 700;
      letter-spacing: -4px;
    }

    @media (max-width: 900px) {
      .hero-grid {
        grid-template-columns: 1fr;
        gap: 32px;
      }
      .hero-content h1 {
        font-size: 2.4rem;
      }
      .hero-image {
        min-height: 200px;
      }
    }

    @media (max-width: 480px) {
      .hero-content h1 {
        font-size: 2rem;
      }
      .btn {
        padding: 10px 22px;
        font-size: 0.95rem;
      }
    }

    /* ---------- Features / Stats Section ---------- */
    .stats {
      background: var(--white);
      padding: 50px 0;
      border-bottom: 1px solid #e5e7eb;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 24px;
      text-align: center;
    }

    .stat-item h3 {
      font-size: 2.2rem;
      color: var(--navy);
      margin-bottom: 4px;
    }

    .stat-item p {
      color: var(--text-muted);
      font-weight: 500;
      font-size: 0.95rem;
    }

    .stat-item .gold {
      color: var(--gold);
    }

    @media (max-width: 700px) {
      .stats-grid {
        grid-template-columns: 1fr 1fr;
        gap: 32px;
      }
    }

    @media (max-width: 400px) {
      .stats-grid {
        grid-template-columns: 1fr;
      }
    }

    /* ---------- Courses Section ---------- */
    .courses {
      padding: 70px 0;
    }

    .section-header {
      text-align: center;
      margin-bottom: 48px;
    }

    .section-header h2 {
      font-size: 2.4rem;
      margin-bottom: 12px;
    }

    .section-header p {
      color: var(--text-muted);
      max-width: 600px;
      margin: 0 auto;
      font-size: 1.05rem;
    }

    .course-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 30px;
    }

    .course-card {
      background: var(--white);
      border-radius: var(--border-radius);
      padding: 30px 24px;
      box-shadow: var(--shadow-sm);
      transition: transform 0.25s ease, box-shadow 0.25s ease;
      display: flex;
      flex-direction: column;
      border: 1px solid #f0f0f0;
    }

    .course-card:hover {
      transform: translateY(-6px);
      box-shadow: var(--shadow-md);
    }

    .course-icon {
      background: var(--light-gray);
      width: 56px;
      height: 56px;
      border-radius: 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.8rem;
      margin-bottom: 20px;
      color: var(--navy);
      font-weight: 700;
    }

    .course-card h3 {
      font-size: 1.35rem;
      margin-bottom: 10px;
    }

    .course-card p {
      color: var(--text-muted);
      font-size: 0.95rem;
      margin-bottom: 24px;
      flex-grow: 1;
    }

    .course-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-top: 1px solid #eef2f6;
      padding-top: 18px;
      margin-top: auto;
    }

    .course-meta span {
      font-weight: 600;
      color: var(--navy);
    }

    .course-meta .price {
      color: var(--gold);
      font-size: 1.2rem;
    }

    /* ---------- Testimonial / CTA Section ---------- */
    .cta-section {
      background: var(--navy);
      padding: 60px 0;
      color: var(--white);
      margin: 40px 0 0;
    }

    .cta-grid {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 40px;
      flex-wrap: wrap;
    }

    .cta-text h2 {
      color: var(--white);
      font-size: 2rem;
      margin-bottom: 12px;
    }

    .cta-text p {
      opacity: 0.85;
      max-width: 500px;
      font-size: 1.05rem;
    }

    @media (max-width: 700px) {
      .cta-grid {
        flex-direction: column;
        text-align: center;
      }
      .cta-text h2 {
        font-size: 1.8rem;
      }
    }

    /* ---------- Footer ---------- */
    .footer {
      background: #0F172A;
      color: #CBD5E1;
      padding: 48px 0 24px;
      margin-top: auto;
    }

    .footer-grid {
      display: grid;
      grid-template-columns: 2fr 1fr 1fr 1fr;
      gap: 40px;
      margin-bottom: 40px;
    }

    .footer-brand .logo {
      font-size: 1.6rem;
      margin-bottom: 16px;
      display: inline-block;
    }

    .footer-brand p {
      max-width: 260px;
      font-size: 0.95rem;
      line-height: 1.7;
      color: #94A3B8;
    }

    .footer-col h4 {
      color: var(--white);
      font-family: 'Poppins', sans-serif;
      margin-bottom: 20px;
      font-size: 1.1rem;
    }

    .footer-col ul {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .footer-col ul a {
      color: #94A3B8;
      transition: color 0.2s;
      font-size: 0.95rem;
    }

    .footer-col ul a:hover {
      color: var(--gold);
    }

    .footer-bottom {
      border-top: 1px solid #1E293B;
      padding-top: 24px;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 16px;
      font-size: 0.9rem;
      color: #64748B;
    }

    @media (max-width: 800px) {
      .footer-grid {
        grid-template-columns: 1fr 1fr;
      }
      .footer-brand {
        grid-column: span 2;
      }
    }

    @media (max-width: 500px) {
      .footer-grid {
        grid-template-columns: 1fr;
      }
      .footer-brand {
        grid-column: span 1;
      }
      .footer-bottom {
        flex-direction: column;
        text-align: center;
      }
    }

    /* Utility */
    .text-gold {
      color: var(--gold);
    }
  </style>
</head>
<body>

  <!-- ========== HEADER / NAV ========== -->
  <header class="navbar">
    <div class="container nav-container">
      <a href="#" class="logo">Anad<span>Academic</span></a>

      <nav class="nav-links" id="navLinks">
        <a href="#home">Home</a>
        <a href="#courses">Courses</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
        <a href="#" class="btn btn-primary" style="padding: 8px 22px; font-size: 0.9rem;">Enroll Now</a>
      </nav>

      <button class="hamburger" id="hamburgerBtn" aria-label="Toggle navigation">
        <span class="bar"></span>
        <span class="bar"></span>
        <span class="bar"></span>
      </button>
    </div>
  </header>

  <main>
    <!-- ========== HERO ========== -->
    <section class="hero" id="home">
      <div class="container hero-grid">
        <div class="hero-content">
          <h1>Unlock Your Potential with Anad Academic</h1>
          <p>World-class learning experience designed for the modern student. Expert-led courses, flexible schedules, and a community that lifts you higher.</p>
          <div class="hero-buttons">
            <a href="#courses" class="btn btn-primary">Explore Courses</a>
            <a href="#about" class="btn btn-outline">Learn More</a>
          </div>
        </div>
        <div class="hero-image">
          <div class="placeholder-icon">AA</div>
        </div>
      </div>
    </section>

    <!-- ========== STATS ========== -->
    <section class="stats">
      <div class="container stats-grid">
        <div class="stat-item">
          <h3>10k+</h3>
          <p>Active Students</p>
        </div>
        <div class="stat-item">
          <h3>150+</h3>
          <p>Expert Instructors</p>
        </div>
        <div class="stat-item">
          <h3 class="gold">98%</h3>
          <p>Satisfaction Rate</p>
        </div>
        <div class="stat-item">
          <h3>50+</h3>
          <p>Courses Available</p>
        </div>
      </div>
    </section>

    <!-- ========== COURSES ========== -->
    <section class="courses" id="courses">
      <div class="container">
        <div class="section-header">
          <h2>Popular Courses</h2>
          <p>Choose from our most sought-after programs designed to boost your career.</p>
        </div>

        <div class="course-grid">
          <!-- Course 1 -->
          <article class="course-card">
            <div class="course-icon">📊</div>
            <h3>Data Science Fundamentals</h3>
            <p>Master Python, statistics, and machine learning basics to start your data journey.</p>
            <div class="course-meta">
              <span>12 Weeks</span>
              <span class="price">$199</span>
            </div>
          </article>

          <!-- Course 2 -->
          <article class="course-card">
            <div class="course-icon">💻</div>
            <h3>Full-Stack Web Development</h3>
            <p>Build modern web apps with React, Node.js, and MongoDB. Project-based learning.</p>
            <div class="course-meta">
              <span>16 Weeks</span>
              <span class="price">$249</span>
            </div>
          </article>

          <!-- Course 3 -->
          <article class="course-card">
            <div class="course-icon">📈</div>
            <h3>Business Analytics</h3>
            <p>Turn data into decisions with Excel, SQL, and Tableau for business growth.</p>
            <div class="course-meta">
              <span>8 Weeks</span>
              <span class="price">$149</span>
            </div>
          </article>

          <!-- Course 4 -->
          <article class="course-card">
            <div class="course-icon">🎨</div>
            <h3>UI/UX Design Masterclass</h3>
            <p>Learn user-centered design, Figma, and prototyping from industry experts.</p>
            <div class="course-meta">
              <span>10 Weeks</span>
              <span class="price">$179</span>
            </div>
          </article>

          <!-- Course 5 -->
          <article class="course-card">
            <div class="course-icon">🤖</div>
            <h3>AI & Machine Learning</h3>
            <p>Dive into neural networks, NLP, and model deployment with hands-on projects.</p>
            <div class="course-meta">
              <span>14 Weeks</span>
              <span class="price">$299</span>
            </div>
          </article>

          <!-- Course 6 -->
          <article class="course-card">
            <div class="course-icon">☁️</div>
            <h3>Cloud Computing (AWS)</h3>
            <p>Prepare for AWS certification and learn to architect scalable cloud solutions.</p>
            <div class="course-meta">
              <span>9 Weeks</span>
              <span class="price">$189</span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- ========== CTA / ABOUT SHORT ========== -->
    <section class="cta-section" id="about">
      <div class="container cta-grid">
        <div class="cta-text">
          <h2>Start Learning Today</h2>
          <p>Join thousands of students who have transformed their careers with Anad Academic. Get access to all courses, mentors, and community support.</p>
        </div>
        <a href="#" class="btn btn-primary" style="background: var(--gold); color: var(--navy); padding: 16px 36px; font-size: 1.1rem;">Get Started</a>
      </div>
    </section>
  </main>

  <!-- ========== FOOTER ========== -->
  <footer class="footer" id="contact">
    <div class="container">
      <div class="footer-grid">
        <div class="footer-brand">
          <a href="#" class="logo">Anad<span>Academic</span></a>
          <p>Empowering learners worldwide with modern, accessible, and career-focused education.</p>
        </div>

        <div class="footer-col">
          <h4>Programs</h4>
          <ul>
            <li><a href="#">Data Science</a></li>
            <li><a href="#">Web Development</a></li>
            <li><a href="#">AI & ML</a></li>
            <li><a href="#">Design</a></li>
          </ul>
        </div>

        <div class="footer-col">
          <h4>Company</h4>
          <ul>
            <li><a href="#">About Us</a></li>
            <li><a href="#">Careers</a></li>
            <li><a href="#">Blog</a></li>
            <li><a href="#">Contact</a></li>
          </ul>
        </div>

        <div class="footer-col">
          <h4>Support</h4>
          <ul>
            <li><a href="#">Help Center</a></li>
            <li><a href="#">Terms of Service</a></li>
            <li><a href="#">Privacy Policy</a></li>
            <li><a href="#">FAQs</a></li>
          </ul>
        </div>
      </div>

      <div class="footer-bottom">
        <span>&copy; 2025 Anad Academic. All rights reserved.</span>
        <span>Designed for modern learners.</span>
      </div>
    </div>
  </footer>

  <!-- ========== JAVASCRIPT ========== -->
  <script>
    (function() {
      // Hamburger menu toggle
      const hamburger = document.getElementById('hamburgerBtn');
      const navLinks = document.getElementById('navLinks');

      if (hamburger && navLinks) {
        hamburger.addEventListener('click', function(e) {
          e.stopPropagation();
          navLinks.classList.toggle('active');
        });

        // Close menu when clicking a link (for better UX)
        navLinks.querySelectorAll('a').forEach(link => {
          link.addEventListener('click', () => {
            navLinks.classList.remove('active');
          });
        });

        // Close menu when clicking outside
        document.addEventListener('click', function(event) {
          if (!navLinks.contains(event.target) && !hamburger.contains(event.target)) {
            navLinks.classList.remove('active');
          }
        });
      }

      // Smooth scroll for anchor links (optional enhancement)
      document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function(e) {
          const href = this.getAttribute('href');
          if (href === '#') return;
          const target = document.querySelector(href);
          if (target) {
            e.preventDefault();
            target.scrollIntoView({ behavior: 'smooth', block: 'start' });
          }
        });
      });
    })();
  </script>
</body>
</html>
```
