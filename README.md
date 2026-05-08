<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Brightpath Academy</title>

  <!-- Google Fonts: Playfair Display for headings, Lato for body -->
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700;900&family=Lato:wght@300;400;700&display=swap" rel="stylesheet"/>

  <!-- ===================== INTERNAL CSS ===================== -->
  <style>
    /* ── CSS Variables: central theme ── */
    :root {
      --navy:   #0d2137;
      --navy2:  #162e4a;
      --gold:   #e8a020;
      --gold2:  #f5c15a;
      --cream:  #faf7f2;
      --white:  #ffffff;
      --text:   #2c3e50;
      --muted:  #6b7d8e;
      --radius: 12px;
      --shadow: 0 8px 30px rgba(13,33,55,0.12);
    }

    /* ── Reset & Base ── */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Lato', sans-serif;
      color: var(--text);
      background: var(--cream);
      line-height: 1.7;
    }
    img { max-width: 100%; display: block; }
    a  { text-decoration: none; color: inherit; }

    /* ── Utility ── */
    .container { max-width: 1100px; margin: 0 auto; padding: 0 24px; }
    .section   { padding: 90px 0; }
    .section-tag {
      display: inline-block;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 12px;
    }
    .section-title {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2rem, 4vw, 2.8rem);
      color: var(--navy);
      line-height: 1.2;
      margin-bottom: 16px;
    }
    .section-sub {
      color: var(--muted);
      font-size: 1.05rem;
      max-width: 560px;
    }

    /* ── HEADER / NAV ── */
    header {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 1000;
      background: var(--navy);
      box-shadow: 0 2px 20px rgba(0,0,0,0.3);
      transition: background 0.3s;
    }
    .nav-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 24px;
      height: 68px;
      max-width: 1100px;
      margin: 0 auto;
    }
    /* School logo / name */
    .logo {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .logo-icon {
      width: 38px; height: 38px;
      background: var(--gold);
      border-radius: 8px;
      display: flex; align-items: center; justify-content: center;
      font-size: 1.2rem;
    }
    .logo-text {
      font-family: 'Playfair Display', serif;
      font-size: 1.3rem;
      color: var(--white);
      letter-spacing: 0.02em;
    }
    .logo-text span { color: var(--gold); }

    /* Desktop nav links */
    .nav-links {
      display: flex;
      gap: 8px;
      list-style: none;
    }
    .nav-links a {
      color: rgba(255,255,255,0.78);
      font-size: 0.92rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      padding: 8px 14px;
      border-radius: 6px;
      transition: color 0.2s, background 0.2s;
    }
    .nav-links a:hover {
      color: var(--gold);
      background: rgba(255,255,255,0.07);
    }

    /* Hamburger (mobile) */
    .hamburger {
      display: none;
      flex-direction: column;
      gap: 5px;
      cursor: pointer;
      background: none;
      border: none;
      padding: 6px;
    }
    .hamburger span {
      display: block;
      width: 24px; height: 2px;
      background: var(--white);
      border-radius: 2px;
      transition: transform 0.3s, opacity 0.3s;
    }
    /* Mobile menu overlay */
    .mobile-menu {
      display: none;
      position: fixed;
      top: 68px; left: 0; right: 0;
      background: var(--navy2);
      padding: 20px 24px 28px;
      z-index: 999;
      flex-direction: column;
      gap: 4px;
    }
    .mobile-menu.open { display: flex; }
    .mobile-menu a {
      color: rgba(255,255,255,0.82);
      font-size: 1rem;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      padding: 12px 16px;
      border-radius: 8px;
      transition: background 0.2s, color 0.2s;
    }
    .mobile-menu a:hover { background: rgba(255,255,255,0.08); color: var(--gold); }

    /* ── HERO / HOME ── */
    #home {
      min-height: 100vh;
      background:
        linear-gradient(160deg, rgba(13,33,55,0.88) 0%, rgba(13,33,55,0.55) 60%, transparent 100%),
        url('https://images.unsplash.com/photo-1580582932707-520aed937b7b?w=1400&q=80') center/cover no-repeat;
      display: flex;
      align-items: center;
      padding-top: 68px;
    }
    .hero-content {
      color: var(--white);
      max-width: 620px;
    }
    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: rgba(232,160,32,0.2);
      border: 1px solid rgba(232,160,32,0.5);
      color: var(--gold2);
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      padding: 6px 14px;
      border-radius: 40px;
      margin-bottom: 24px;
    }
    .hero-title {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2.4rem, 6vw, 4rem);
      font-weight: 900;
      line-height: 1.12;
      margin-bottom: 20px;
    }
    .hero-title em { color: var(--gold); font-style: normal; }
    .hero-sub {
      font-size: 1.1rem;
      color: rgba(255,255,255,0.8);
      margin-bottom: 36px;
      max-width: 500px;
    }
    .hero-actions { display: flex; gap: 14px; flex-wrap: wrap; }
    /* Primary button */
    .btn-primary {
      background: var(--gold);
      color: var(--navy);
      font-size: 0.9rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      padding: 14px 28px;
      border-radius: 8px;
      border: none;
      cursor: pointer;
      transition: background 0.2s, transform 0.2s, box-shadow 0.2s;
      box-shadow: 0 4px 16px rgba(232,160,32,0.35);
    }
    .btn-primary:hover {
      background: var(--gold2);
      transform: translateY(-2px);
      box-shadow: 0 8px 24px rgba(232,160,32,0.45);
    }
    /* Ghost button */
    .btn-ghost {
      background: transparent;
      color: var(--white);
      font-size: 0.9rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      padding: 14px 28px;
      border-radius: 8px;
      border: 2px solid rgba(255,255,255,0.45);
      cursor: pointer;
      transition: border-color 0.2s, background 0.2s, transform 0.2s;
    }
    .btn-ghost:hover {
      border-color: var(--gold);
      color: var(--gold);
      background: rgba(232,160,32,0.08);
      transform: translateY(-2px);
    }
    /* Welcome popup banner (JS-triggered) */
    #welcome-banner {
      display: none;
      margin-top: 28px;
      background: rgba(232,160,32,0.18);
      border-left: 4px solid var(--gold);
      padding: 14px 20px;
      border-radius: 8px;
      color: var(--white);
      font-size: 1rem;
      font-weight: 700;
      animation: slideIn 0.4s ease;
    }
    @keyframes slideIn {
      from { opacity: 0; transform: translateY(10px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    /* ── ABOUT ── */
    #about { background: var(--white); }
    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 60px;
      align-items: center;
    }
    .about-img-wrap {
      position: relative;
    }
    .about-img-wrap img {
      border-radius: var(--radius);
      width: 100%;
      object-fit: cover;
      height: 400px;
      box-shadow: var(--shadow);
    }
    /* Floating stat card */
    .stat-card {
      position: absolute;
      bottom: -24px;
      right: -24px;
      background: var(--navy);
      color: var(--white);
      padding: 18px 24px;
      border-radius: 12px;
      box-shadow: var(--shadow);
      text-align: center;
    }
    .stat-card .stat-num {
      font-family: 'Playfair Display', serif;
      font-size: 2.2rem;
      font-weight: 900;
      color: var(--gold);
      line-height: 1;
    }
    .stat-card .stat-label {
      font-size: 0.78rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: rgba(255,255,255,0.65);
      margin-top: 4px;
    }
    .about-text { padding-bottom: 24px; }
    .about-text p { color: var(--muted); margin-bottom: 18px; }
    .about-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-top: 20px;
    }
    .about-list li {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      font-size: 0.95rem;
      color: var(--text);
    }
    .about-list li::before {
      content: '✦';
      color: var(--gold);
      font-size: 0.7rem;
      margin-top: 5px;
      flex-shrink: 0;
    }

    /* ── COURSES ── */
    #courses { background: var(--cream); }
    .courses-header { margin-bottom: 52px; }
    .courses-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
      gap: 28px;
    }
    /* Individual course card */
    .course-card {
      background: var(--white);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: 0 4px 18px rgba(13,33,55,0.08);
      transition: transform 0.25s, box-shadow 0.25s;
      cursor: pointer;
    }
    .course-card:hover {
      transform: translateY(-6px);
      box-shadow: 0 14px 36px rgba(13,33,55,0.14);
    }
    .course-top {
      height: 160px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 3rem;
    }
    .course-body { padding: 24px; }
    .course-level {
      display: inline-block;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      padding: 4px 10px;
      border-radius: 40px;
      margin-bottom: 10px;
    }
    .level-beginner { background: #e6f7ee; color: #1b8a4b; }
    .level-intermediate { background: #fff4e0; color: #c07800; }
    .level-advanced { background: #fde8e8; color: #b93535; }
    .course-name {
      font-family: 'Playfair Display', serif;
      font-size: 1.25rem;
      color: var(--navy);
      margin-bottom: 10px;
    }
    .course-desc { color: var(--muted); font-size: 0.93rem; margin-bottom: 18px; }
    .course-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-top: 1px solid #f0eee9;
      padding-top: 14px;
      font-size: 0.85rem;
      color: var(--muted);
    }
    .course-footer strong { color: var(--navy); }

    /* ── CONTACT ── */
    #contact { background: var(--navy); }
    .contact-wrap {
      display: grid;
      grid-template-columns: 1fr 1.4fr;
      gap: 70px;
      align-items: start;
    }
    .contact-info .section-title { color: var(--white); }
    .contact-info .section-sub  { color: rgba(255,255,255,0.6); }
    .contact-detail {
      margin-top: 36px;
      display: flex;
      flex-direction: column;
      gap: 22px;
    }
    .contact-item {
      display: flex;
      gap: 14px;
      align-items: flex-start;
    }
    .contact-icon {
      width: 42px; height: 42px;
      background: rgba(255,255,255,0.06);
      border: 1px solid rgba(255,255,255,0.12);
      border-radius: 10px;
      display: flex; align-items: center; justify-content: center;
      font-size: 1.1rem;
      flex-shrink: 0;
    }
    .contact-item-text strong {
      display: block;
      color: rgba(255,255,255,0.9);
      font-size: 0.88rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      margin-bottom: 3px;
    }
    .contact-item-text span {
      color: rgba(255,255,255,0.55);
      font-size: 0.9rem;
    }

    /* Contact form */
    .contact-form {
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(255,255,255,0.1);
      border-radius: 16px;
      padding: 36px;
    }
    .form-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
    }
    .form-group { margin-bottom: 20px; }
    .form-group label {
      display: block;
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: rgba(255,255,255,0.6);
      margin-bottom: 8px;
    }
    .form-group input,
    .form-group textarea {
      width: 100%;
      background: rgba(255,255,255,0.06);
      border: 1px solid rgba(255,255,255,0.14);
      color: var(--white);
      font-family: 'Lato', sans-serif;
      font-size: 0.95rem;
      padding: 12px 16px;
      border-radius: 8px;
      outline: none;
      transition: border-color 0.2s, background 0.2s;
    }
    .form-group input::placeholder,
    .form-group textarea::placeholder { color: rgba(255,255,255,0.3); }
    .form-group input:focus,
    .form-group textarea:focus {
      border-color: var(--gold);
      background: rgba(255,255,255,0.09);
    }
    .form-group textarea { resize: vertical; min-height: 120px; }
    /* Validation error text */
    .error-msg {
      display: none;
      color: #f87171;
      font-size: 0.8rem;
      margin-top: 5px;
    }
    /* Success toast */
    #form-success {
      display: none;
      background: rgba(27,138,75,0.18);
      border: 1px solid rgba(27,138,75,0.5);
      color: #6ee7a2;
      padding: 14px 18px;
      border-radius: 8px;
      font-size: 0.92rem;
      font-weight: 700;
      margin-top: 16px;
      animation: slideIn 0.4s ease;
    }

    /* ── FOOTER ── */
    footer {
      background: #07111d;
      padding: 36px 0;
      text-align: center;
    }
    footer p {
      color: rgba(255,255,255,0.3);
      font-size: 0.85rem;
    }
    footer span { color: var(--gold); }

    /* ── SCROLL REVEAL animation class ── */
    .reveal {
      opacity: 0;
      transform: translateY(30px);
      transition: opacity 0.6s ease, transform 0.6s ease;
    }
    .reveal.visible {
      opacity: 1;
      transform: none;
    }

    /* ── RESPONSIVE: tablet ── */
    @media (max-width: 900px) {
      .about-grid, .contact-wrap { grid-template-columns: 1fr; gap: 40px; }
      .stat-card { right: 0; bottom: -20px; }
      .form-row  { grid-template-columns: 1fr; }
    }

    /* ── RESPONSIVE: mobile ── */
    @media (max-width: 640px) {
      .section { padding: 70px 0; }
      .nav-links { display: none; }
      .hamburger { display: flex; }
      .hero-actions { flex-direction: column; }
      .btn-primary, .btn-ghost { width: 100%; text-align: center; }
      .contact-form { padding: 24px; }
      .about-img-wrap img { height: 260px; }
    }
  </style>
</head>
<body>

  <!-- ============================================================
       HEADER & NAVIGATION
       ============================================================ -->
  <header id="main-header">
    <nav class="nav-inner">

      <!-- School Logo / Name -->
      <a href="#home" class="logo">
        <div class="logo-icon">🎓</div>
        <div class="logo-text">Bright<span>path</span> Academy</div>
      </a>

      <!-- Desktop Navigation Links -->
      <ul class="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#courses">Courses</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>

      <!-- Hamburger Button (shown on mobile) -->
      <button class="hamburger" id="hamburger-btn" aria-label="Toggle menu">
        <span></span>
        <span></span>
        <span></span>
      </button>
    </nav>

    <!-- Mobile Dropdown Menu -->
    <div class="mobile-menu" id="mobile-menu">
      <a href="#home"    onclick="closeMobileMenu()">Home</a>
      <a href="#about"   onclick="closeMobileMenu()">About</a>
      <a href="#courses" onclick="closeMobileMenu()">Courses</a>
      <a href="#contact" onclick="closeMobileMenu()">Contact</a>
    </div>
  </header>


  <!-- ============================================================
       HOME / HERO SECTION
       ============================================================ -->
  <section id="home">
    <div class="container">
      <div class="hero-content">

        <!-- Small badge above heading -->
        <div class="hero-badge">⭐ Ranked #1 District School 2024</div>

        <!-- Main headline -->
        <h1 class="hero-title">
          Shaping<br><em>Bright Futures</em><br>Together
        </h1>

        <!-- Sub-text -->
        <p class="hero-sub">
          A nurturing environment where curiosity meets excellence.
          Inspiring the next generation of leaders, thinkers, and innovators.
        </p>

        <!-- CTA Buttons -->
        <div class="hero-actions">
          <!-- Smooth-scroll to courses -->
          <a href="#courses" class="btn-primary">Explore Courses</a>

          <!-- JS interactive feature: show welcome message -->
          <button class="btn-ghost" onclick="showWelcome()">Say Hello 👋</button>
        </div>

        <!-- Welcome Banner (hidden by default, toggled by JS) -->
        <div id="welcome-banner">🎉 Welcome to Brightpath Academy — where every student shines!</div>

      </div>
    </div>
  </section>


  <!-- ============================================================
       ABOUT SECTION
       ============================================================ -->
  <section id="about" class="section">
    <div class="container">
      <div class="about-grid">

        <!-- Left: Image with floating stat card -->
        <div class="about-img-wrap reveal">
          <img
            src="https://images.unsplash.com/photo-1509062522246-3755977927d7?w=700&q=80"
            alt="Students studying at Brightpath Academy"
          />
          <!-- Floating statistic -->
          <div class="stat-card">
            <div class="stat-num">98%</div>
            <div class="stat-label">Pass Rate</div>
          </div>
        </div>

        <!-- Right: Text content -->
        <div class="about-text reveal">
          <span class="section-tag">Our Story</span>
          <h2 class="section-title">Dedicated to Excellence Since 1998</h2>
          <p>
            Brightpath Academy was founded with a simple but powerful vision — to provide
            every child with world-class education in a safe, inclusive, and stimulating
            environment. Over the past 25 years, we have grown into one of the most
            trusted schools in the region.
          </p>
          <p>
            Our team of 120+ qualified educators works tirelessly to ignite a love of
            learning, build character, and equip students with the skills they need to
            succeed in a rapidly changing world.
          </p>

          <!-- Key highlights list -->
          <ul class="about-list">
            <li>Small class sizes (max 25 students) for personalised attention</li>
            <li>State-of-the-art STEM labs, library, and sports facilities</li>
            <li>Holistic curriculum blending academics, arts, and sports</li>
            <li>Active parent–teacher partnership programme</li>
            <li>Award-winning extracurricular activities</li>
          </ul>
        </div>

      </div>
    </div>
  </section>


  <!-- ============================================================
       COURSES SECTION
       ============================================================ -->
  <section id="courses" class="section">
    <div class="container">

      <!-- Section header -->
      <div class="courses-header reveal">
        <span class="section-tag">What We Teach</span>
        <h2 class="section-title">Our Academic Programmes</h2>
        <p class="section-sub">
          From foundational literacy to advanced sciences, every programme is
          designed to challenge, inspire, and develop well-rounded learners.
        </p>
      </div>

      <!-- Course Cards Grid -->
      <div class="courses-grid">

        <!-- Card 1: Mathematics -->
        <div class="course-card reveal">
          <div class="course-top" style="background: linear-gradient(135deg,#e8f4fd,#d0eafb);">
            🔢
          </div>
          <div class="course-body">
            <span class="course-level level-beginner">Beginner – Advanced</span>
            <h3 class="course-name">Mathematics & Reasoning</h3>
            <p class="course-desc">
              From arithmetic foundations to calculus and statistical analysis,
              students develop strong analytical and problem-solving skills.
            </p>
            <div class="course-footer">
              <span>📅 <strong>5 days/week</strong></span>
              <span>👨‍🏫 <strong>12 teachers</strong></span>
            </div>
          </div>
        </div>

        <!-- Card 2: Science & Technology -->
        <div class="course-card reveal">
          <div class="course-top" style="background: linear-gradient(135deg,#e8fdf4,#c8f5e2);">
            🔬
          </div>
          <div class="course-body">
            <span class="course-level level-intermediate">Intermediate – Advanced</span>
            <h3 class="course-name">Science & Technology</h3>
            <p class="course-desc">
              Hands-on labs in Biology, Chemistry, and Physics complemented by
              coding and robotics workshops to spark innovation.
            </p>
            <div class="course-footer">
              <span>📅 <strong>4 days/week</strong></span>
              <span>👨‍🏫 <strong>18 teachers</strong></span>
            </div>
          </div>
        </div>

        <!-- Card 3: English Language Arts -->
        <div class="course-card reveal">
          <div class="course-top" style="background: linear-gradient(135deg,#fdf5e8,#fbe9c8);">
            📖
          </div>
          <div class="course-body">
            <span class="course-level level-beginner">Beginner – Intermediate</span>
            <h3 class="course-name">English Language Arts</h3>
            <p class="course-desc">
              Reading, writing, grammar, and public speaking, empowering students
              to communicate confidently and creatively in English.
            </p>
            <div class="course-footer">
              <span>📅 <strong>5 days/week</strong></span>
              <span>👨‍🏫 <strong>15 teachers</strong></span>
            </div>
          </div>
        </div>

        <!-- Card 4: Arts & Creative Expression -->
        <div class="course-card reveal">
          <div class="course-top" style="background: linear-gradient(135deg,#fde8f8,#f7c8f2);">
            🎨
          </div>
          <div class="course-body">
            <span class="course-level level-beginner">All Levels</span>
            <h3 class="course-name">Arts & Creative Expression</h3>
            <p class="course-desc">
              Visual arts, music, drama, and dance that nurture creativity,
              self-expression, and cultural appreciation in every student.
            </p>
            <div class="course-footer">
              <span>📅 <strong>2 days/week</strong></span>
              <span>👨‍🏫 <strong>8 teachers</strong></span>
            </div>
          </div>
        </div>

        <!-- Card 5: Social Studies & History -->
        <div class="course-card reveal">
          <div class="course-top" style="background: linear-gradient(135deg,#f0e8fd,#ddc8fb);">
            🌍
          </div>
          <div class="course-body">
            <span class="course-level level-intermediate">Intermediate</span>
            <h3 class="course-name">Social Studies & History</h3>
            <p class="course-desc">
              Exploring world history, geography, civics, and economics to build
              informed, empathetic, and responsible global citizens.
            </p>
            <div class="course-footer">
              <span>📅 <strong>3 days/week</strong></span>
              <span>👨‍🏫 <strong>10 teachers</strong></span>
            </div>
          </div>
        </div>

        <!-- Card 6: Physical Education -->
        <div class="course-card reveal">
          <div class="course-top" style="background: linear-gradient(135deg,#fde8e8,#fbc8c8);">
            ⚽
          </div>
          <div class="course-body">
            <span class="course-level level-advanced">All Grades</span>
            <h3 class="course-name">Physical Education & Sport</h3>
            <p class="course-desc">
              Team sports, athletics, yoga, and life-skills training to build
              fitness, resilience, and a healthy competitive spirit.
            </p>
            <div class="course-footer">
              <span>📅 <strong>3 days/week</strong></span>
              <span>👨‍🏫 <strong>7 coaches</strong></span>
            </div>
          </div>
        </div>

      </div><!-- /courses-grid -->
    </div>
  </section>


  <!-- ============================================================
       CONTACT SECTION
       ============================================================ -->
  <section id="contact" class="section">
    <div class="container">
      <div class="contact-wrap">

        <!-- Left: Info -->
        <div class="contact-info reveal">
          <span class="section-tag">Get In Touch</span>
          <h2 class="section-title">We'd Love to Hear From You</h2>
          <p class="section-sub">
            Whether you have a question about admissions, programmes, or events —
            our team is ready to help.
          </p>

          <!-- Contact details -->
          <div class="contact-detail">
            <div class="contact-item">
              <div class="contact-icon">📍</div>
              <div class="contact-item-text">
                <strong>Address</strong>
                <span>12 Academy Road, Knowledge City – 400001</span>
              </div>
            </div>
            <div class="contact-item">
              <div class="contact-icon">📞</div>
              <div class="contact-item-text">
                <strong>Phone</strong>
                <span>+91 98765 43210</span>
              </div>
            </div>
            <div class="contact-item">
              <div class="contact-icon">📧</div>
              <div class="contact-item-text">
                <strong>Email</strong>
                <span>admissions@brightpathacademy.edu</span>
              </div>
            </div>
            <div class="contact-item">
              <div class="contact-icon">🕘</div>
              <div class="contact-item-text">
                <strong>Office Hours</strong>
                <span>Mon – Fri: 8 AM – 4 PM</span>
              </div>
            </div>
          </div>
        </div><!-- /contact-info -->

        <!-- Right: Form -->
        <div class="contact-form reveal">
          <div class="form-row">
            <!-- Name field -->
            <div class="form-group">
              <label for="fname">First Name</label>
              <input type="text" id="fname" placeholder="e.g. Priya"/>
              <span class="error-msg" id="err-fname">Please enter your first name.</span>
            </div>
            <!-- Last name field -->
            <div class="form-group">
              <label for="lname">Last Name</label>
              <input type="text" id="lname" placeholder="e.g. Sharma"/>
              <span class="error-msg" id="err-lname">Please enter your last name.</span>
            </div>
          </div>

          <!-- Email field -->
          <div class="form-group">
            <label for="email">Email Address</label>
            <input type="email" id="email" placeholder="you@example.com"/>
            <span class="error-msg" id="err-email">Please enter a valid email address.</span>
          </div>

          <!-- Message field -->
          <div class="form-group">
            <label for="message">Your Message</label>
            <textarea id="message" placeholder="Tell us how we can help you…"></textarea>
            <span class="error-msg" id="err-message">Please enter a message.</span>
          </div>

          <!-- Submit button -->
          <button class="btn-primary" onclick="submitForm()" style="width:100%;">
            Send Message →
          </button>

          <!-- Success message (shown after valid submission) -->
          <div id="form-success">
            ✅ Thank you! Your message has been sent. We'll respond within 24 hours.
          </div>

        </div><!-- /contact-form -->
      </div>
    </div>
  </section>


  <!-- ============================================================
       FOOTER
       ============================================================ -->
  <footer>
    <div class="container">
      <p>© 2024 <span>Brightpath Academy</span>. All rights reserved. Made with ❤️ for learners everywhere.</p>
    </div>
  </footer>


  <!-- ============================================================
       JAVASCRIPT
       ============================================================ -->
  <script>
    /* ─── 1. MOBILE MENU TOGGLE ─── */

    const hamburgerBtn = document.getElementById('hamburger-btn');
    const mobileMenu   = document.getElementById('mobile-menu');

    // Toggle the mobile menu open/closed when hamburger is clicked
    hamburgerBtn.addEventListener('click', () => {
      mobileMenu.classList.toggle('open');
    });

    // Function called from each mobile menu link to close the menu
    function closeMobileMenu() {
      mobileMenu.classList.remove('open');
    }


    /* ─── 2. INTERACTIVE FEATURE: Show Welcome Banner ─── */

    // This function is called when the user clicks "Say Hello 👋"
    function showWelcome() {
      const banner = document.getElementById('welcome-banner');
      // Toggle the banner visibility
      if (banner.style.display === 'block') {
        banner.style.display = 'none';
      } else {
        banner.style.display = 'block';
      }
    }


    /* ─── 3. FORM VALIDATION & SUBMISSION ─── */

    function submitForm() {
      // Grab input values
      const fname   = document.getElementById('fname').value.trim();
      const lname   = document.getElementById('lname').value.trim();
      const email   = document.getElementById('email').value.trim();
      const message = document.getElementById('message').value.trim();

      // Hide all previous error messages
      document.querySelectorAll('.error-msg').forEach(el => el.style.display = 'none');
      document.getElementById('form-success').style.display = 'none';

      let hasError = false; // track if any field fails

      // Check: first name is not empty
      if (!fname) {
        document.getElementById('err-fname').style.display = 'block';
        hasError = true;
      }

      // Check: last name is not empty
      if (!lname) {
        document.getElementById('err-lname').style.display = 'block';
        hasError = true;
      }

      // Check: email is not empty AND looks like a valid email
      // The regex checks for something@something.something
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!email || !emailRegex.test(email)) {
        document.getElementById('err-email').style.display = 'block';
        hasError = true;
      }

      // Check: message is not empty
      if (!message) {
        document.getElementById('err-message').style.display = 'block';
        hasError = true;
      }

      // If no errors, show success message and clear the form
      if (!hasError) {
        document.getElementById('form-success').style.display = 'block';

        // Clear all fields after successful submission
        document.getElementById('fname').value   = '';
        document.getElementById('lname').value   = '';
        document.getElementById('email').value   = '';
        document.getElementById('message').value = '';

        // Also show a browser alert (as requested)
        alert('🎉 Message sent successfully! Thank you for reaching out to Brightpath Academy.');
      }
    }


    /* ─── 4. SCROLL REVEAL ANIMATION ─── */

    // We use IntersectionObserver to detect when elements enter the viewport.
    // Elements with class "reveal" start invisible and animate into view.
    const revealObserver = new IntersectionObserver(
      (entries) => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            entry.target.classList.add('visible'); // adds the visible class → CSS animates it
            revealObserver.unobserve(entry.target); // stop watching once revealed
          }
        });
      },
      { threshold: 0.12 } // trigger when 12% of the element is visible
    );

    // Attach observer to every element with the "reveal" class
    document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));


    /* ─── 5. HEADER SCROLL EFFECT ─── */

    // Add a subtle shadow and slightly darken the header on scroll
    window.addEventListener('scroll', () => {
      const header = document.getElementById('main-header');
      if (window.scrollY > 50) {
        header.style.background = '#07111d'; // slightly darker when scrolled
      } else {
        header.style.background = '';        // revert to CSS variable color
      }
    });
  </script>

</body>
</html>
