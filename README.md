<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <!-- SEO Meta Tags -->
  <title>Funngro – Where Teen Talent Meets Real Opportunity</title>
  <meta name="description" content="Funngro connects talented teenagers with companies to earn real money through micro-tasks, projects, and skill development. Join 50,000+ teens building their future today." />
  <meta name="keywords" content="Funngro, teen freelancing, earn money as a teen, micro-tasks for students, teen talent platform, student income, company projects for teens" />
  <meta name="author" content="Funngro" />
  <meta name="robots" content="index, follow" />

  <!-- Open Graph / Social -->
  <meta property="og:type" content="website" />
  <meta property="og:title" content="Funngro – Where Teen Talent Meets Real Opportunity" />
  <meta property="og:description" content="Earn real money, build real skills. Funngro is the platform where teens prove their talent and companies find their next great hire." />
  <meta property="og:url" content="https://www.funngro.com/" />

  <!-- Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet" />

  <style>
    :root {
      --lime: #c8f53a;
      --lime-dark: #a8d020;
      --dark: #0d0f0a;
      --dark-2: #141710;
      --dark-3: #1c2015;
      --mid: #2a3020;
      --muted: #6b7a55;
      --light: #e8edd6;
      --white: #f5f8ec;
      --font-display: 'Syne', sans-serif;
      --font-body: 'DM Sans', sans-serif;
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    html { scroll-behavior: smooth; }

    body {
      background: var(--dark);
      color: var(--light);
      font-family: var(--font-body);
      font-size: 16px;
      line-height: 1.6;
      overflow-x: hidden;
    }

    /* ─── NAV ─── */
    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      display: flex; align-items: center; justify-content: space-between;
      padding: 1.2rem 3rem;
      background: rgba(13,15,10,0.85);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid rgba(200,245,58,0.08);
    }
    .logo {
      font-family: var(--font-display);
      font-size: 1.6rem;
      font-weight: 800;
      color: var(--lime);
      letter-spacing: -0.02em;
      text-decoration: none;
    }
    .nav-links { display: flex; gap: 2rem; list-style: none; }
    .nav-links a {
      color: var(--muted);
      text-decoration: none;
      font-size: 0.9rem;
      font-weight: 500;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      transition: color 0.2s;
    }
    .nav-links a:hover, .nav-links a.active { color: var(--lime); }
    .nav-cta {
      background: var(--lime);
      color: var(--dark);
      padding: 0.6rem 1.4rem;
      border-radius: 100px;
      font-weight: 700;
      font-size: 0.88rem;
      text-decoration: none;
      letter-spacing: 0.02em;
      transition: background 0.2s, transform 0.15s;
    }
    .nav-cta:hover { background: var(--lime-dark); transform: scale(1.03); }

    /* ─── PAGE SECTIONS ─── */
    .page { display: none; }
    .page.active { display: block; }

    /* ─── HERO ─── */
    .hero {
      min-height: 100vh;
      display: flex; flex-direction: column; justify-content: center;
      padding: 8rem 3rem 4rem;
      position: relative;
      overflow: hidden;
    }
    .hero::before {
      content: '';
      position: absolute; top: -20%; right: -10%;
      width: 70vw; height: 70vw; max-width: 700px; max-height: 700px;
      background: radial-gradient(circle, rgba(200,245,58,0.12) 0%, transparent 65%);
      pointer-events: none;
    }
    .hero-tag {
      display: inline-flex; align-items: center; gap: 0.5rem;
      background: rgba(200,245,58,0.1);
      border: 1px solid rgba(200,245,58,0.25);
      color: var(--lime);
      padding: 0.4rem 1rem;
      border-radius: 100px;
      font-size: 0.82rem;
      font-weight: 600;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      margin-bottom: 2rem;
      width: fit-content;
      animation: fadeUp 0.6s ease both;
    }
    .hero-tag span { width: 6px; height: 6px; background: var(--lime); border-radius: 50%; animation: pulse 1.6s infinite; }
    @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.3} }

    .hero h1 {
      font-family: var(--font-display);
      font-size: clamp(3rem, 7vw, 6.5rem);
      font-weight: 800;
      line-height: 1.0;
      letter-spacing: -0.03em;
      max-width: 850px;
      animation: fadeUp 0.6s 0.1s ease both;
    }
    .hero h1 em { color: var(--lime); font-style: normal; }
    .hero-sub {
      font-size: clamp(1rem, 2vw, 1.2rem);
      color: var(--muted);
      max-width: 520px;
      margin-top: 1.5rem;
      font-weight: 300;
      animation: fadeUp 0.6s 0.2s ease both;
    }
    .hero-actions {
      display: flex; gap: 1rem; flex-wrap: wrap;
      margin-top: 2.5rem;
      animation: fadeUp 0.6s 0.3s ease both;
    }
    .btn-primary {
      background: var(--lime); color: var(--dark);
      padding: 0.9rem 2rem; border-radius: 100px;
      font-weight: 700; font-size: 0.95rem;
      text-decoration: none; border: none; cursor: pointer;
      transition: background 0.2s, transform 0.15s;
      letter-spacing: 0.01em;
    }
    .btn-primary:hover { background: var(--lime-dark); transform: translateY(-2px); }
    .btn-ghost {
      background: transparent; color: var(--light);
      padding: 0.9rem 2rem; border-radius: 100px;
      font-weight: 500; font-size: 0.95rem;
      text-decoration: none; border: 1px solid rgba(255,255,255,0.15); cursor: pointer;
      transition: border-color 0.2s, color 0.2s, transform 0.15s;
    }
    .btn-ghost:hover { border-color: var(--lime); color: var(--lime); transform: translateY(-2px); }

    .hero-stats {
      display: flex; gap: 3rem; flex-wrap: wrap;
      margin-top: 5rem;
      padding-top: 3rem;
      border-top: 1px solid rgba(255,255,255,0.06);
      animation: fadeUp 0.6s 0.4s ease both;
    }
    .stat { }
    .stat-num {
      font-family: var(--font-display);
      font-size: 2.4rem; font-weight: 800;
      color: var(--lime); letter-spacing: -0.03em;
    }
    .stat-label { font-size: 0.85rem; color: var(--muted); margin-top: 0.2rem; }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(20px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    /* ─── MARQUEE ─── */
    .marquee-wrap {
      background: var(--lime);
      overflow: hidden; padding: 0.9rem 0;
    }
    .marquee-track {
      display: flex; gap: 3rem;
      animation: marquee 22s linear infinite;
      width: max-content;
    }
    .marquee-track span {
      font-family: var(--font-display);
      font-size: 0.85rem; font-weight: 700;
      color: var(--dark); text-transform: uppercase;
      letter-spacing: 0.1em; white-space: nowrap;
    }
    .marquee-track span.dot { color: rgba(0,0,0,0.35); }
    @keyframes marquee { from{transform:translateX(0)} to{transform:translateX(-50%)} }

    /* ─── HOW IT WORKS ─── */
    .section { padding: 7rem 3rem; }
    .section-label {
      font-size: 0.78rem; font-weight: 600; letter-spacing: 0.15em;
      text-transform: uppercase; color: var(--lime);
      margin-bottom: 1rem;
    }
    .section-title {
      font-family: var(--font-display);
      font-size: clamp(2rem, 4vw, 3.2rem);
      font-weight: 800; letter-spacing: -0.03em;
      max-width: 650px; line-height: 1.1;
    }

    .steps-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1.5px;
      margin-top: 4rem;
      background: rgba(255,255,255,0.04);
      border: 1px solid rgba(255,255,255,0.04);
      border-radius: 16px; overflow: hidden;
    }
    .step-card {
      background: var(--dark-2);
      padding: 2.5rem 2rem;
      position: relative; overflow: hidden;
      transition: background 0.3s;
    }
    .step-card:hover { background: var(--dark-3); }
    .step-num {
      font-family: var(--font-display);
      font-size: 4rem; font-weight: 800;
      color: rgba(200,245,58,0.12);
      line-height: 1; margin-bottom: 1.5rem;
      letter-spacing: -0.04em;
    }
    .step-icon {
      font-size: 2rem; margin-bottom: 1rem;
    }
    .step-card h3 {
      font-family: var(--font-display);
      font-size: 1.15rem; font-weight: 700;
      margin-bottom: 0.6rem; letter-spacing: -0.02em;
    }
    .step-card p { font-size: 0.9rem; color: var(--muted); line-height: 1.6; }

    /* ─── FEATURES / WHY ─── */
    .features-layout {
      display: grid; grid-template-columns: 1fr 1fr; gap: 4rem;
      align-items: center; margin-top: 4rem;
    }
    .features-visual {
      background: var(--dark-3);
      border: 1px solid rgba(255,255,255,0.05);
      border-radius: 20px; overflow: hidden;
      aspect-ratio: 4/5;
      display: flex; flex-direction: column;
      padding: 2rem;
      position: relative;
    }
    .features-visual::before {
      content: '';
      position: absolute; bottom: 0; left: 0; right: 0; height: 60%;
      background: radial-gradient(ellipse at bottom, rgba(200,245,58,0.08) 0%, transparent 70%);
    }
    .card-mock {
      background: var(--mid);
      border-radius: 12px; padding: 1.2rem 1.4rem;
      margin-bottom: 1rem;
      border: 1px solid rgba(200,245,58,0.08);
    }
    .card-mock-title { font-size: 0.82rem; font-weight: 600; color: var(--lime); margin-bottom: 0.3rem; }
    .card-mock-body { font-size: 0.78rem; color: var(--muted); }
    .card-mock-footer { display: flex; align-items: center; justify-content: space-between; margin-top: 0.8rem; }
    .badge {
      background: rgba(200,245,58,0.15);
      color: var(--lime);
      font-size: 0.7rem; font-weight: 700;
      padding: 0.25rem 0.6rem; border-radius: 100px;
      letter-spacing: 0.04em; text-transform: uppercase;
    }
    .earn { font-family: var(--font-display); font-size: 1.1rem; font-weight: 800; color: var(--lime); }

    .features-list { display: flex; flex-direction: column; gap: 2rem; }
    .feature-item { display: flex; gap: 1.2rem; }
    .feature-icon {
      width: 44px; height: 44px; border-radius: 10px;
      background: rgba(200,245,58,0.1); border: 1px solid rgba(200,245,58,0.2);
      display: flex; align-items: center; justify-content: center;
      font-size: 1.2rem; flex-shrink: 0;
    }
    .feature-item h4 {
      font-family: var(--font-display);
      font-size: 1rem; font-weight: 700; margin-bottom: 0.3rem;
    }
    .feature-item p { font-size: 0.88rem; color: var(--muted); }

    /* ─── CTA BANNER ─── */
    .cta-section {
      margin: 0 3rem 5rem;
      background: var(--lime);
      border-radius: 20px;
      padding: 4rem 3rem;
      display: flex; align-items: center; justify-content: space-between;
      gap: 2rem; flex-wrap: wrap;
    }
    .cta-section h2 {
      font-family: var(--font-display);
      font-size: clamp(1.8rem, 4vw, 3rem);
      font-weight: 800; color: var(--dark);
      letter-spacing: -0.03em; line-height: 1.1;
    }
    .btn-dark {
      background: var(--dark); color: var(--lime);
      padding: 1rem 2.2rem; border-radius: 100px;
      font-weight: 700; font-size: 1rem;
      text-decoration: none; white-space: nowrap;
      transition: transform 0.15s;
    }
    .btn-dark:hover { transform: translateY(-2px); }

    /* ─── TEEN PAGE ─── */
    .teen-hero {
      min-height: 100vh;
      display: flex; align-items: center;
      padding: 8rem 3rem 4rem;
      position: relative; overflow: hidden;
    }
    .teen-hero::before {
      content: '';
      position: absolute; top: 10%; left: -15%;
      width: 60vw; height: 60vw; max-width: 600px; max-height: 600px;
      background: radial-gradient(circle, rgba(200,245,58,0.1) 0%, transparent 65%);
      pointer-events: none;
    }
    .teen-hero-content { max-width: 680px; }
    .teen-hero h1 {
      font-family: var(--font-display);
      font-size: clamp(2.8rem, 6vw, 5.5rem);
      font-weight: 800;
      line-height: 1.0; letter-spacing: -0.03em;
      animation: fadeUp 0.6s ease both;
    }
    .teen-hero h1 em { color: var(--lime); font-style: normal; }
    .teen-hero p {
      font-size: 1.1rem; color: var(--muted);
      margin-top: 1.5rem; max-width: 480px;
      animation: fadeUp 0.6s 0.1s ease both;
    }
    .teen-hero-actions {
      display: flex; gap: 1rem; flex-wrap: wrap;
      margin-top: 2.5rem;
      animation: fadeUp 0.6s 0.2s ease both;
    }

    /* ─── CATEGORIES ─── */
    .categories-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
      gap: 1rem; margin-top: 3rem;
    }
    .cat-card {
      background: var(--dark-2);
      border: 1px solid rgba(255,255,255,0.05);
      border-radius: 14px; padding: 1.5rem 1.2rem;
      cursor: pointer; transition: all 0.2s;
      text-align: center;
    }
    .cat-card:hover {
      border-color: rgba(200,245,58,0.3);
      background: var(--dark-3);
      transform: translateY(-3px);
    }
    .cat-icon { font-size: 2rem; margin-bottom: 0.7rem; }
    .cat-name { font-weight: 600; font-size: 0.9rem; }
    .cat-count { font-size: 0.75rem; color: var(--muted); margin-top: 0.2rem; }

    /* ─── EARNINGS CALC ─── */
    .calc-wrap {
      background: var(--dark-2);
      border: 1px solid rgba(255,255,255,0.06);
      border-radius: 20px; padding: 3rem;
      max-width: 700px; margin: 3rem auto 0;
    }
    .calc-wrap h3 {
      font-family: var(--font-display);
      font-size: 1.6rem; font-weight: 800;
      letter-spacing: -0.02em; margin-bottom: 0.5rem;
    }
    .calc-sub { font-size: 0.9rem; color: var(--muted); margin-bottom: 2rem; }
    .calc-sliders { display: flex; flex-direction: column; gap: 1.5rem; }
    .slider-row { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 0.5rem; }
    .slider-label { font-size: 0.9rem; font-weight: 500; }
    .slider-val {
      font-family: var(--font-display);
      font-weight: 800; color: var(--lime); font-size: 1rem;
    }
    input[type=range] {
      width: 100%; accent-color: var(--lime);
      height: 4px; margin-top: 0.5rem; cursor: pointer;
    }
    .calc-result {
      margin-top: 2rem; padding-top: 2rem;
      border-top: 1px solid rgba(255,255,255,0.06);
      display: flex; align-items: flex-end; gap: 1rem; flex-wrap: wrap;
    }
    .result-num {
      font-family: var(--font-display);
      font-size: 3.5rem; font-weight: 800;
      color: var(--lime); letter-spacing: -0.04em;
    }
    .result-label { font-size: 0.9rem; color: var(--muted); padding-bottom: 0.5rem; }

    /* ─── TESTIMONIALS ─── */
    .testimonials-grid {
      display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 1.5rem; margin-top: 3rem;
    }
    .testi-card {
      background: var(--dark-2);
      border: 1px solid rgba(255,255,255,0.05);
      border-radius: 16px; padding: 2rem;
      position: relative;
    }
    .testi-quote { font-size: 2rem; color: var(--lime); opacity: 0.5; margin-bottom: 0.8rem; line-height: 1; }
    .testi-text { font-size: 0.92rem; color: var(--light); line-height: 1.65; }
    .testi-author { display: flex; align-items: center; gap: 0.8rem; margin-top: 1.5rem; }
    .testi-avatar {
      width: 38px; height: 38px; border-radius: 50%;
      background: linear-gradient(135deg, var(--lime), var(--dark));
      display: flex; align-items: center; justify-content: center;
      font-weight: 800; font-size: 0.9rem; color: var(--dark);
    }
    .testi-name { font-weight: 600; font-size: 0.88rem; }
    .testi-role { font-size: 0.78rem; color: var(--muted); }

    /* ─── FOOTER ─── */
    footer {
      border-top: 1px solid rgba(255,255,255,0.05);
      padding: 3rem;
      display: flex; align-items: center; justify-content: space-between;
      flex-wrap: wrap; gap: 1rem;
    }
    .footer-logo { font-family: var(--font-display); font-size: 1.3rem; font-weight: 800; color: var(--lime); }
    .footer-links { display: flex; gap: 1.5rem; flex-wrap: wrap; }
    .footer-links a { font-size: 0.85rem; color: var(--muted); text-decoration: none; }
    .footer-links a:hover { color: var(--lime); }
    .footer-copy { font-size: 0.8rem; color: var(--muted); }

    /* ─── RESPONSIVE ─── */
    @media (max-width: 768px) {
      nav { padding: 1rem 1.5rem; }
      .nav-links { display: none; }
      .hero, .section, .teen-hero { padding-left: 1.5rem; padding-right: 1.5rem; }
      .features-layout { grid-template-columns: 1fr; }
      .features-visual { display: none; }
      .cta-section { margin: 0 1.5rem 4rem; padding: 2.5rem 1.5rem; }
      footer { padding: 2rem 1.5rem; }
    }
  </style>
</head>
<body>

  <!-- NAV -->
  <nav>
    <a href="#" class="logo" onclick="showPage('company')">funngro</a>
    <ul class="nav-links">
      <li><a href="#" id="nav-company" class="active" onclick="showPage('company')">For Companies</a></li>
      <li><a href="#" id="nav-teen" onclick="showPage('teen')">For Teens</a></li>
      <li><a href="#">How It Works</a></li>
      <li><a href="#">Blog</a></li>
    </ul>
    <a href="#" class="nav-cta" onclick="showPage('teen')">Start Earning →</a>
  </nav>

  <!-- ══════════════════════════════════ COMPANY PAGE ══════════════════════════════════ -->
  <div id="page-company" class="page active">

    <!-- Hero -->
    <section class="hero">
      <div class="hero-tag"><span></span>For Forward-Thinking Companies</div>
      <h1>Hire the <em>next-gen</em><br>workforce. Today.</h1>
      <p class="hero-sub">Access a pool of motivated, digitally-native teens who complete real tasks — from social media to content, research to design — at a fraction of traditional agency costs.</p>
      <div class="hero-actions">
        <a href="#" class="btn-primary">Post a Project →</a>
        <a href="#" class="btn-ghost">See How It Works</a>
      </div>
      <div class="hero-stats">
        <div class="stat">
          <div class="stat-num">50K+</div>
          <div class="stat-label">Verified Teen Talents</div>
        </div>
        <div class="stat">
          <div class="stat-num">2,800+</div>
          <div class="stat-label">Companies Onboarded</div>
        </div>
        <div class="stat">
          <div class="stat-num">98%</div>
          <div class="stat-label">On-Time Delivery Rate</div>
        </div>
        <div class="stat">
          <div class="stat-num">4.9★</div>
          <div class="stat-label">Average Company Rating</div>
        </div>
      </div>
    </section>

    <!-- Marquee -->
    <div class="marquee-wrap" aria-hidden="true">
      <div class="marquee-track">
        <span>Content Creation</span><span class="dot">✦</span>
        <span>Social Media Management</span><span class="dot">✦</span>
        <span>Video Editing</span><span class="dot">✦</span>
        <span>Graphic Design</span><span class="dot">✦</span>
        <span>Data Research</span><span class="dot">✦</span>
        <span>SEO &amp; Blogging</span><span class="dot">✦</span>
        <span>App Testing</span><span class="dot">✦</span>
        <span>Web Development</span><span class="dot">✦</span>
        <span>Content Creation</span><span class="dot">✦</span>
        <span>Social Media Management</span><span class="dot">✦</span>
        <span>Video Editing</span><span class="dot">✦</span>
        <span>Graphic Design</span><span class="dot">✦</span>
        <span>Data Research</span><span class="dot">✦</span>
        <span>SEO &amp; Blogging</span><span class="dot">✦</span>
        <span>App Testing</span><span class="dot">✦</span>
        <span>Web Development</span><span class="dot">✦</span>
      </div>
    </div>

    <!-- How It Works -->
    <section class="section">
      <div class="section-label">Process</div>
      <h2 class="section-title">From brief to<br>delivered — in days.</h2>
      <div class="steps-grid">
        <div class="step-card">
          <div class="step-num">01</div>
          <div class="step-icon">📋</div>
          <h3>Post Your Project</h3>
          <p>Describe the task, set your budget, and list your requirements. Takes less than 5 minutes.</p>
        </div>
        <div class="step-card">
          <div class="step-num">02</div>
          <div class="step-icon">🎯</div>
          <h3>Match with Talent</h3>
          <p>Our algorithm surfaces the best-fit teens based on skills, ratings, and past work samples.</p>
        </div>
        <div class="step-card">
          <div class="step-num">03</div>
          <div class="step-icon">⚡</div>
          <h3>Work Gets Done</h3>
          <p>Track progress in real-time. Communicate directly. Revision rounds included.</p>
        </div>
        <div class="step-card">
          <div class="step-num">04</div>
          <div class="step-icon">✅</div>
          <h3>Approve &amp; Pay</h3>
          <p>Only pay when you're happy with the output. Secure escrow protects every transaction.</p>
        </div>
      </div>
    </section>

    <!-- Why Funngro -->
    <section class="section" style="padding-top: 0;">
      <div class="section-label">Advantages</div>
      <h2 class="section-title">Why 2,800 companies<br>choose Funngro.</h2>
      <div class="features-layout">
        <div class="features-visual">
          <div class="card-mock">
            <div class="card-mock-title">🎨 Brand Social Kit</div>
            <div class="card-mock-body">10 Instagram posts + Reels scripts + Story templates</div>
            <div class="card-mock-footer">
              <span class="badge">Delivered ✓</span>
              <span class="earn">₹1,200</span>
            </div>
          </div>
          <div class="card-mock">
            <div class="card-mock-title">📝 Blog Article – SEO</div>
            <div class="card-mock-body">1,500 word article with keyword research + meta</div>
            <div class="card-mock-footer">
              <span class="badge">In Review</span>
              <span class="earn">₹600</span>
            </div>
          </div>
          <div class="card-mock">
            <div class="card-mock-title">📊 Market Research Report</div>
            <div class="card-mock-body">Competitor analysis + consumer survey summary</div>
            <div class="card-mock-footer">
              <span class="badge">In Progress</span>
              <span class="earn">₹900</span>
            </div>
          </div>
        </div>
        <div class="features-list">
          <div class="feature-item">
            <div class="feature-icon">💸</div>
            <div>
              <h4>60% Lower Cost vs. Agencies</h4>
              <p>Get high-quality work at startup-friendly rates. No retainers, no hidden fees — pay per task.</p>
            </div>
          </div>
          <div class="feature-item">
            <div class="feature-icon">🏆</div>
            <div>
              <h4>Skill-Verified Profiles</h4>
              <p>Every teen completes assessments before going live. You see ratings, samples, and reviews — always.</p>
            </div>
          </div>
          <div class="feature-item">
            <div class="feature-icon">⚡</div>
            <div>
              <h4>Fast Turnaround, Every Time</h4>
              <p>Most tasks are completed within 24–72 hours. Scale up or down based on your project load.</p>
            </div>
          </div>
          <div class="feature-item">
            <div class="feature-icon">🔒</div>
            <div>
              <h4>Safe &amp; Compliant Platform</h4>
              <p>All teens are age-verified. Work is school-hour aware. Full compliance with youth employment norms.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <div class="cta-section">
      <h2>Ready to unlock<br>next-gen talent?</h2>
      <a href="#" class="btn-dark">Post Your First Project Free →</a>
    </div>

  </div><!-- /company page -->

  <!-- ══════════════════════════════════ TEEN PAGE ══════════════════════════════════ -->
  <div id="page-teen" class="page">

    <!-- Hero -->
    <section class="teen-hero">
      <div class="teen-hero-content">
        <div class="hero-tag" style="animation-delay:0s"><span></span>For Teens Aged 13–19</div>
        <h1>Your skills.<br><em>Real money.</em><br>No degree needed.</h1>
        <p>Funngro lets you work on real company projects from your phone or laptop — and get paid for what you know.</p>
        <div class="teen-hero-actions">
          <a href="#" class="btn-primary">Join Free Today →</a>
          <a href="#" class="btn-ghost">Browse Projects</a>
        </div>
      </div>
    </section>

    <!-- Category Grid -->
    <section class="section" style="padding-top: 2rem;">
      <div class="section-label">Skills That Pay</div>
      <h2 class="section-title">Pick your skill.<br>Start earning.</h2>
      <div class="categories-grid">
        <div class="cat-card"><div class="cat-icon">✍️</div><div class="cat-name">Content Writing</div><div class="cat-count">1,240 tasks open</div></div>
        <div class="cat-card"><div class="cat-icon">🎨</div><div class="cat-name">Graphic Design</div><div class="cat-count">830 tasks open</div></div>
        <div class="cat-card"><div class="cat-icon">📱</div><div class="cat-name">Social Media</div><div class="cat-count">1,600 tasks open</div></div>
        <div class="cat-card"><div class="cat-icon">🎬</div><div class="cat-name">Video Editing</div><div class="cat-count">520 tasks open</div></div>
        <div class="cat-card"><div class="cat-icon">💻</div><div class="cat-name">Web Dev</div><div class="cat-count">340 tasks open</div></div>
        <div class="cat-card"><div class="cat-icon">📊</div><div class="cat-name">Research</div><div class="cat-count">710 tasks open</div></div>
        <div class="cat-card"><div class="cat-icon">🔍</div><div class="cat-name">SEO &amp; Blogging</div><div class="cat-count">480 tasks open</div></div>
        <div class="cat-card"><div class="cat-icon">🤖</div><div class="cat-name">AI &amp; Data</div><div class="cat-count">290 tasks open</div></div>
      </div>
    </section>

    <!-- Earnings Calc -->
    <section class="section" style="padding-top: 0;">
      <div class="section-label">Earnings Estimator</div>
      <h2 class="section-title">See what you<br>could earn.</h2>
      <div class="calc-wrap">
        <h3>Monthly Earnings Calculator</h3>
        <p class="calc-sub">Slide to estimate — based on real Funngro payout data.</p>
        <div class="calc-sliders">
          <div>
            <div class="slider-row">
              <span class="slider-label">Hours per week</span>
              <span class="slider-val" id="hrs-val">8 hrs</span>
            </div>
            <input type="range" min="2" max="30" value="8" id="hrs-slider" oninput="calcEarnings()" />
          </div>
          <div>
            <div class="slider-row">
              <span class="slider-label">Skill level</span>
              <span class="slider-val" id="skill-val">Intermediate</span>
            </div>
            <input type="range" min="1" max="3" value="2" id="skill-slider" oninput="calcEarnings()" />
          </div>
        </div>
        <div class="calc-result">
          <div class="result-num" id="result-num">₹3,200</div>
          <div class="result-label">estimated per month<br><span style="color:var(--lime);font-size:0.78rem;">Based on avg Funngro task rates</span></div>
        </div>
      </div>
    </section>

    <!-- Testimonials -->
    <section class="section" style="padding-top: 0;">
      <div class="section-label">Real Stories</div>
      <h2 class="section-title">Teens who are<br>already winning.</h2>
      <div class="testimonials-grid">
        <div class="testi-card">
          <div class="testi-quote">"</div>
          <p class="testi-text">I made ₹4,500 in my first month writing blog articles. The companies give proper feedback and I learned so much about SEO without any course.</p>
          <div class="testi-author">
            <div class="testi-avatar">P</div>
            <div><div class="testi-name">Priya S.</div><div class="testi-role">17 · Content Writer · Mumbai</div></div>
          </div>
        </div>
        <div class="testi-card">
          <div class="testi-quote">"</div>
          <p class="testi-text">I designed logos and social kits for 3 startups last semester. The portfolio I built on Funngro got me into my dream college design program.</p>
          <div class="testi-author">
            <div class="testi-avatar">A</div>
            <div><div class="testi-name">Arjun K.</div><div class="testi-role">18 · Graphic Designer · Bengaluru</div></div>
          </div>
        </div>
        <div class="testi-card">
          <div class="testi-quote">"</div>
          <p class="testi-text">Managing social media for two D2C brands while studying. Funngro's task system makes it easy to work on weekends without any pressure.</p>
          <div class="testi-author">
            <div class="testi-avatar">Z</div>
            <div><div class="testi-name">Zara M.</div><div class="testi-role">16 · Social Media · Hyderabad</div></div>
          </div>
        </div>
      </div>
    </section>

    <!-- Teen CTA -->
    <div class="cta-section">
      <h2>Your talent is worth<br>more than likes.</h2>
      <a href="#" class="btn-dark">Create Free Profile →</a>
    </div>

  </div><!-- /teen page -->

  <!-- FOOTER -->
  <footer>
    <div class="footer-logo">funngro</div>
    <div class="footer-links">
      <a href="#">About</a>
      <a href="#">Blog</a>
      <a href="#">Careers</a>
      <a href="#">Privacy</a>
      <a href="#">Terms</a>
      <a href="https://www.instagram.com/funngro/" target="_blank">Instagram</a>
    </div>
    <div class="footer-copy">© 2024 Funngro. All rights reserved.</div>
  </footer>

  <script>
    function showPage(page) {
      document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
      document.getElementById('page-' + page).classList.add('active');
      document.querySelectorAll('.nav-links a').forEach(a => a.classList.remove('active'));
      document.getElementById('nav-' + page).classList.add('active');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    const skillNames = { 1: 'Beginner', 2: 'Intermediate', 3: 'Expert' };
    const skillMultiplier = { 1: 60, 2: 100, 3: 165 };

    function calcEarnings() {
      const hrs = parseInt(document.getElementById('hrs-slider').value);
      const skill = parseInt(document.getElementById('skill-slider').value);
      document.getElementById('hrs-val').textContent = hrs + ' hrs';
      document.getElementById('skill-val').textContent = skillNames[skill];
      const monthly = Math.round(hrs * 4 * skillMultiplier[skill] / 10) * 10;
      document.getElementById('result-num').textContent = '₹' + monthly.toLocaleString('en-IN');
    }
  </script>
</body>
</html>
