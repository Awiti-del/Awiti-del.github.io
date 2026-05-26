[index.html](https://github.com/user-attachments/files/28261296/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Emmanuel Awiti — Sales & Marketing Professional</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --navy: #0f1f3d;
    --blue: #1a3a6b;
    --accent: #c8922a;
    --gold: #e8b84b;
    --cream: #f8f4ee;
    --white: #ffffff;
    --text: #2a2a2a;
    --muted: #6b7280;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--cream);
    color: var(--text);
    overflow-x: hidden;
  }

  /* NAV */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    padding: 1.2rem 4rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: rgba(15, 31, 61, 0.96);
    backdrop-filter: blur(10px);
  }

  .nav-logo {
    font-family: 'Playfair Display', serif;
    font-size: 1.6rem;
    font-weight: 900;
    color: var(--white);
    letter-spacing: -0.5px;
  }

  .nav-logo span { color: var(--gold); }

  .nav-links {
    display: flex;
    gap: 2.5rem;
    list-style: none;
  }

  .nav-links a {
    color: rgba(255,255,255,0.75);
    text-decoration: none;
    font-size: 0.85rem;
    font-weight: 500;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    transition: color 0.3s;
  }

  .nav-links a:hover { color: var(--gold); }

  /* HERO */
  .hero {
    min-height: 100vh;
    background: var(--navy);
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    padding: 8rem 4rem 4rem;
    position: relative;
    overflow: hidden;
  }

  .hero::before {
    content: '';
    position: absolute;
    top: -200px; right: -200px;
    width: 600px; height: 600px;
    background: radial-gradient(circle, rgba(200,146,42,0.15) 0%, transparent 70%);
    border-radius: 50%;
  }

  .hero::after {
    content: '';
    position: absolute;
    bottom: -100px; left: 30%;
    width: 400px; height: 400px;
    background: radial-gradient(circle, rgba(26,58,107,0.6) 0%, transparent 70%);
    border-radius: 50%;
  }

  .hero-content { position: relative; z-index: 2; }

  .hero-tag {
    display: inline-block;
    background: rgba(200,146,42,0.2);
    border: 1px solid rgba(200,146,42,0.4);
    color: var(--gold);
    font-size: 0.75rem;
    font-weight: 600;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    padding: 0.4rem 1rem;
    border-radius: 2rem;
    margin-bottom: 1.5rem;
    opacity: 0;
    animation: fadeUp 0.6s 0.2s forwards;
  }

  .hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(3rem, 5vw, 5rem);
    font-weight: 900;
    color: var(--white);
    line-height: 1.05;
    margin-bottom: 1.5rem;
    opacity: 0;
    animation: fadeUp 0.6s 0.4s forwards;
  }

  .hero h1 em {
    font-style: italic;
    color: var(--gold);
  }

  .hero-desc {
    font-size: 1.05rem;
    color: rgba(255,255,255,0.65);
    line-height: 1.8;
    max-width: 480px;
    margin-bottom: 2.5rem;
    opacity: 0;
    animation: fadeUp 0.6s 0.6s forwards;
  }

  .hero-cta {
    display: flex;
    gap: 1rem;
    opacity: 0;
    animation: fadeUp 0.6s 0.8s forwards;
  }

  .btn-primary {
    background: var(--accent);
    color: var(--white);
    padding: 0.85rem 2rem;
    border-radius: 0.3rem;
    text-decoration: none;
    font-weight: 600;
    font-size: 0.9rem;
    transition: background 0.3s, transform 0.2s;
    letter-spacing: 0.03em;
  }

  .btn-primary:hover { background: var(--gold); transform: translateY(-2px); }

  .btn-secondary {
    background: transparent;
    color: rgba(255,255,255,0.8);
    padding: 0.85rem 2rem;
    border-radius: 0.3rem;
    text-decoration: none;
    font-weight: 500;
    font-size: 0.9rem;
    border: 1px solid rgba(255,255,255,0.25);
    transition: border-color 0.3s, color 0.3s;
  }

  .btn-secondary:hover { border-color: var(--gold); color: var(--gold); }

  .hero-stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
    position: relative;
    z-index: 2;
    padding-left: 4rem;
    opacity: 0;
    animation: fadeIn 0.8s 1s forwards;
  }

  .stat-card {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 1rem;
    padding: 2rem 1.5rem;
    text-align: center;
    transition: background 0.3s, transform 0.3s;
  }

  .stat-card:hover {
    background: rgba(200,146,42,0.1);
    border-color: rgba(200,146,42,0.3);
    transform: translateY(-4px);
  }

  .stat-number {
    font-family: 'Playfair Display', serif;
    font-size: 2.8rem;
    font-weight: 900;
    color: var(--gold);
    display: block;
    line-height: 1;
    margin-bottom: 0.5rem;
  }

  .stat-label {
    color: rgba(255,255,255,0.6);
    font-size: 0.8rem;
    font-weight: 500;
    letter-spacing: 0.05em;
    text-transform: uppercase;
  }

  /* SECTION COMMON */
  section { padding: 6rem 4rem; }

  .section-tag {
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 0.75rem;
  }

  .section-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2rem, 3.5vw, 3rem);
    font-weight: 800;
    color: var(--navy);
    line-height: 1.15;
    margin-bottom: 1rem;
  }

  .section-title em { font-style: italic; color: var(--accent); }

  /* ABOUT */
  .about {
    background: var(--white);
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6rem;
    align-items: center;
  }

  .about-text p {
    color: var(--muted);
    line-height: 1.9;
    margin-bottom: 1.2rem;
    font-size: 0.97rem;
  }

  .about-highlights {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
    margin-top: 2rem;
  }

  .highlight-item {
    display: flex;
    align-items: flex-start;
    gap: 0.75rem;
    padding: 1rem;
    background: var(--cream);
    border-radius: 0.5rem;
    border-left: 3px solid var(--accent);
  }

  .highlight-icon { font-size: 1.2rem; flex-shrink: 0; }

  .highlight-text {
    font-size: 0.85rem;
    font-weight: 600;
    color: var(--navy);
    line-height: 1.4;
  }

  .about-visual {
    position: relative;
  }

  .about-card {
    background: var(--navy);
    border-radius: 1.5rem;
    padding: 3rem;
    color: var(--white);
    position: relative;
    overflow: hidden;
  }

  .about-card::before {
    content: '';
    position: absolute;
    top: -50px; right: -50px;
    width: 200px; height: 200px;
    background: radial-gradient(circle, rgba(200,146,42,0.3) 0%, transparent 70%);
    border-radius: 50%;
  }

  .about-card-title {
    font-family: 'Playfair Display', serif;
    font-size: 1.4rem;
    font-weight: 700;
    margin-bottom: 1.5rem;
    color: var(--gold);
  }

  .skill-list {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .skill-list li {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 0.88rem;
    color: rgba(255,255,255,0.8);
  }

  .skill-bar {
    width: 120px;
    height: 4px;
    background: rgba(255,255,255,0.1);
    border-radius: 2px;
    overflow: hidden;
  }

  .skill-fill {
    height: 100%;
    background: linear-gradient(90deg, var(--accent), var(--gold));
    border-radius: 2px;
    animation: fillBar 1.5s ease forwards;
    transform-origin: left;
  }

  /* EXPERIENCE */
  .experience { background: var(--cream); }

  .experience-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
    margin-top: 3rem;
  }

  .exp-card {
    background: var(--white);
    border-radius: 1rem;
    padding: 2rem;
    border: 1px solid rgba(0,0,0,0.06);
    transition: transform 0.3s, box-shadow 0.3s;
    position: relative;
    overflow: hidden;
  }

  .exp-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 4px; height: 100%;
    background: linear-gradient(180deg, var(--accent), var(--gold));
  }

  .exp-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 20px 40px rgba(0,0,0,0.08);
  }

  .exp-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 0.5rem;
  }

  .exp-role {
    font-family: 'Playfair Display', serif;
    font-size: 1.15rem;
    font-weight: 700;
    color: var(--navy);
  }

  .exp-date {
    font-size: 0.75rem;
    font-weight: 600;
    color: var(--accent);
    background: rgba(200,146,42,0.1);
    padding: 0.25rem 0.75rem;
    border-radius: 2rem;
    white-space: nowrap;
  }

  .exp-company {
    font-size: 0.88rem;
    font-weight: 600;
    color: var(--blue);
    margin-bottom: 1rem;
  }

  .exp-bullets {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  .exp-bullets li {
    font-size: 0.85rem;
    color: var(--muted);
    padding-left: 1rem;
    position: relative;
    line-height: 1.6;
  }

  .exp-bullets li::before {
    content: '→';
    position: absolute;
    left: 0;
    color: var(--accent);
    font-size: 0.75rem;
  }

  /* SKILLS */
  .skills-section { background: var(--navy); }

  .skills-section .section-title { color: var(--white); }
  .skills-section .section-tag { color: var(--gold); }

  .skills-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
    margin-top: 3rem;
  }

  .skill-card {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 1rem;
    padding: 1.75rem;
    transition: background 0.3s, transform 0.3s;
  }

  .skill-card:hover {
    background: rgba(200,146,42,0.1);
    border-color: rgba(200,146,42,0.3);
    transform: translateY(-3px);
  }

  .skill-card-icon {
    font-size: 2rem;
    margin-bottom: 1rem;
    display: block;
  }

  .skill-card-title {
    font-family: 'Playfair Display', serif;
    font-size: 1rem;
    font-weight: 700;
    color: var(--gold);
    margin-bottom: 0.75rem;
  }

  .skill-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
  }

  .skill-tag {
    background: rgba(255,255,255,0.08);
    color: rgba(255,255,255,0.7);
    font-size: 0.72rem;
    padding: 0.25rem 0.6rem;
    border-radius: 0.25rem;
    font-weight: 500;
  }

  /* CONTACT */
  .contact {
    background: var(--cream);
    text-align: center;
  }

  .contact-inner {
    max-width: 700px;
    margin: 0 auto;
  }

  .contact p {
    color: var(--muted);
    font-size: 1rem;
    line-height: 1.8;
    margin: 1rem 0 3rem;
  }

  .contact-links {
    display: flex;
    justify-content: center;
    gap: 1.5rem;
    flex-wrap: wrap;
  }

  .contact-link {
    display: flex;
    align-items: center;
    gap: 0.6rem;
    background: var(--white);
    border: 1.5px solid rgba(0,0,0,0.08);
    color: var(--navy);
    padding: 0.85rem 1.75rem;
    border-radius: 0.5rem;
    text-decoration: none;
    font-weight: 600;
    font-size: 0.88rem;
    transition: all 0.3s;
  }

  .contact-link:hover {
    background: var(--navy);
    color: var(--gold);
    border-color: var(--navy);
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(15,31,61,0.15);
  }

  /* FOOTER */
  footer {
    background: var(--navy);
    text-align: center;
    padding: 2rem;
    color: rgba(255,255,255,0.4);
    font-size: 0.82rem;
  }

  footer span { color: var(--gold); }

  /* ANIMATIONS */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }

  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  @keyframes fillBar {
    from { width: 0; }
  }

  /* SCROLL REVEAL */
  .reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }

  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }

  /* RESPONSIVE */
  @media (max-width: 900px) {
    nav { padding: 1rem 1.5rem; }
    .nav-links { display: none; }
    .hero { grid-template-columns: 1fr; padding: 6rem 1.5rem 3rem; }
    .hero-stats { padding-left: 0; grid-template-columns: repeat(3,1fr); margin-top: 3rem; }
    section { padding: 4rem 1.5rem; }
    .about { grid-template-columns: 1fr; gap: 2.5rem; }
    .experience-grid { grid-template-columns: 1fr; }
    .skills-grid { grid-template-columns: 1fr 1fr; }
  }

  @media (max-width: 500px) {
    .hero-stats { grid-template-columns: 1fr; }
    .skills-grid { grid-template-columns: 1fr; }
    .about-highlights { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo">E<span>A</span></div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-content">
    <div class="hero-tag">📍 Eldoret, Kenya · Available Now</div>
    <h1>Emmanuel<br><em>Awiti</em></h1>
    <p class="hero-desc">Sales & Marketing Professional with 3+ years of hands-on experience in B2B field sales, client relationship management, and FMCG operations across Kenya.</p>
    <div class="hero-cta">
      <a href="#contact" class="btn-primary">Get In Touch</a>
      <a href="#experience" class="btn-secondary">View Experience</a>
    </div>
  </div>

  <div class="hero-stats">
    <div class="stat-card">
      <span class="stat-number">300+</span>
      <span class="stat-label">Accounts Managed</span>
    </div>
    <div class="stat-card">
      <span class="stat-number">50+</span>
      <span class="stat-label">Clients Onboarded</span>
    </div>
    <div class="stat-card">
      <span class="stat-number">3+</span>
      <span class="stat-label">Years Experience</span>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section class="about" id="about">
  <div class="about-text reveal">
    <div class="section-tag">About Me</div>
    <h2 class="section-title">Driven by <em>results,</em> built on relationships</h2>
    <p>I am a vibrant, ambitious, and results-driven sales professional based in Eldoret, Kenya. With over three years of hands-on experience managing large client portfolios, driving field sales, and building lasting business relationships, I bring energy and discipline to every role I take on.</p>
    <p>I have worked across FMCG, financial services, and client activation sectors — always as the person who shows up, follows through, and delivers. I am fluent in English and Kiswahili, street smart and book smart, and ready to contribute from day one.</p>
    <div class="about-highlights">
      <div class="highlight-item">
        <span class="highlight-icon">🎯</span>
        <span class="highlight-text">Target-driven field sales professional</span>
      </div>
      <div class="highlight-item">
        <span class="highlight-icon">🤝</span>
        <span class="highlight-text">Strong B2B relationship builder</span>
      </div>
      <div class="highlight-item">
        <span class="highlight-icon">📊</span>
        <span class="highlight-text">Data-driven reporting & tracking</span>
      </div>
      <div class="highlight-item">
        <span class="highlight-icon">⚡</span>
        <span class="highlight-text">Immediately available to start</span>
      </div>
    </div>
  </div>

  <div class="about-visual reveal">
    <div class="about-card">
      <div class="about-card-title">Core Strengths</div>
      <ul class="skill-list">
        <li>
          Field Sales & Business Development
          <div class="skill-bar"><div class="skill-fill" style="width:92%"></div></div>
        </li>
        <li>
          Client Relationship Management
          <div class="skill-bar"><div class="skill-fill" style="width:95%"></div></div>
        </li>
        <li>
          FMCG & Route Execution
          <div class="skill-bar"><div class="skill-fill" style="width:88%"></div></div>
        </li>
        <li>
          Customer Service & Complaint Handling
          <div class="skill-bar"><div class="skill-fill" style="width:90%"></div></div>
        </li>
        <li>
          Reporting & Data Management
          <div class="skill-bar"><div class="skill-fill" style="width:85%"></div></div>
        </li>
        <li>
          Communication (English & Kiswahili)
          <div class="skill-bar"><div class="skill-fill" style="width:98%"></div></div>
        </li>
      </ul>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section class="experience" id="experience">
  <div class="reveal">
    <div class="section-tag">Work History</div>
    <h2 class="section-title">Professional <em>Experience</em></h2>
  </div>
  <div class="experience-grid">
    <div class="exp-card reveal">
      <div class="exp-header">
        <div class="exp-role">Maintenance Service Officer & Field Sales</div>
        <div class="exp-date">2023 – 2025</div>
      </div>
      <div class="exp-company">DO Stores · Uasin Gishu & Elgeyo Marakwet</div>
      <ul class="exp-bullets">
        <li>Managed 300+ active FMCG accounts across two counties monthly</li>
        <li>Drove direct sales meeting targets in a competitive field environment</li>
        <li>Produced detailed monthly performance reports for all accounts</li>
        <li>Trained outlet staff on product standards and procedures</li>
        <li>Relayed market intelligence to management weekly</li>
      </ul>
    </div>

    <div class="exp-card reveal">
      <div class="exp-header">
        <div class="exp-role">Client Activation Specialist</div>
        <div class="exp-date">2020 – 2022</div>
      </div>
      <div class="exp-company">Shell Africa · Kitengela, Kenya</div>
      <ul class="exp-bullets">
        <li>Onboarded 50+ commercial B2B clients ahead of schedule</li>
        <li>Managed full client activation cycle from pitch to go-live</li>
        <li>Coordinated with sales, technical & support teams</li>
        <li>Tracked client progress and produced management reports</li>
      </ul>
    </div>

    <div class="exp-card reveal">
      <div class="exp-header">
        <div class="exp-role">Remote Client Services & Freelance</div>
        <div class="exp-date">2023 – Present</div>
      </div>
      <div class="exp-company">Self-Employed · Remote</div>
      <ul class="exp-bullets">
        <li>Managed multiple client accounts independently</li>
        <li>Delivered professional communication via voice and email</li>
        <li>Maintained accurate records and met all deadlines</li>
      </ul>
    </div>

    <div class="exp-card reveal">
      <div class="exp-header">
        <div class="exp-role">Business & IT Studies</div>
        <div class="exp-date">2016 – 2019</div>
      </div>
      <div class="exp-company">Riara University · Nairobi</div>
      <ul class="exp-bullets">
        <li>Bachelor of Business and Information Technology</li>
        <li>Coursework in business management, marketing & IT systems</li>
        <li>Strong foundation in analytical and strategic thinking</li>
      </ul>
    </div>
  </div>
</section>

<!-- SKILLS -->
<section class="skills-section" id="skills">
  <div class="reveal">
    <div class="section-tag">What I Bring</div>
    <h2 class="section-title">Skills & <em>Expertise</em></h2>
  </div>
  <div class="skills-grid">
    <div class="skill-card reveal">
      <span class="skill-card-icon">🚀</span>
      <div class="skill-card-title">Sales & Business Development</div>
      <div class="skill-tags">
        <span class="skill-tag">Field Sales</span>
        <span class="skill-tag">B2B Prospecting</span>
        <span class="skill-tag">Deal Closing</span>
        <span class="skill-tag">Pipeline Management</span>
        <span class="skill-tag">Target Achievement</span>
      </div>
    </div>

    <div class="skill-card reveal">
      <span class="skill-card-icon">🤝</span>
      <div class="skill-card-title">Client & Account Management</div>
      <div class="skill-tags">
        <span class="skill-tag">Portfolio Management</span>
        <span class="skill-tag">Client Onboarding</span>
        <span class="skill-tag">Relationship Building</span>
        <span class="skill-tag">Retention</span>
        <span class="skill-tag">Stakeholder Engagement</span>
      </div>
    </div>

    <div class="skill-card reveal">
      <span class="skill-card-icon">📦</span>
      <div class="skill-card-title">FMCG & Field Operations</div>
      <div class="skill-tags">
        <span class="skill-tag">Route Planning</span>
        <span class="skill-tag">Merchandising</span>
        <span class="skill-tag">Stock Management</span>
        <span class="skill-tag">Planogram Compliance</span>
        <span class="skill-tag">Market Intelligence</span>
      </div>
    </div>

    <div class="skill-card reveal">
      <span class="skill-card-icon">💬</span>
      <div class="skill-card-title">Communication</div>
      <div class="skill-tags">
        <span class="skill-tag">English (Fluent)</span>
        <span class="skill-tag">Kiswahili (Fluent)</span>
        <span class="skill-tag">Presentations</span>
        <span class="skill-tag">Negotiation</span>
        <span class="skill-tag">Report Writing</span>
      </div>
    </div>

    <div class="skill-card reveal">
      <span class="skill-card-icon">💻</span>
      <div class="skill-card-title">Digital & Tools</div>
      <div class="skill-tags">
        <span class="skill-tag">MS Office Suite</span>
        <span class="skill-tag">Google Workspace</span>
        <span class="skill-tag">CRM Tools</span>
        <span class="skill-tag">SFA Platforms</span>
        <span class="skill-tag">Data Tracking</span>
      </div>
    </div>

    <div class="skill-card reveal">
      <span class="skill-card-icon">⭐</span>
      <div class="skill-card-title">Professional Attributes</div>
      <div class="skill-tags">
        <span class="skill-tag">Self-Motivated</span>
        <span class="skill-tag">Disciplined</span>
        <span class="skill-tag">Punctual</span>
        <span class="skill-tag">Team Player</span>
        <span class="skill-tag">Immediately Available</span>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="contact" id="contact">
  <div class="contact-inner reveal">
    <div class="section-tag">Get In Touch</div>
    <h2 class="section-title">Let's <em>Connect</em></h2>
    <p>I am actively looking for new opportunities and am immediately available. Whether you have a role, a project, or just want to connect — reach out and let's talk.</p>
    <div class="contact-links">
      <a href="mailto:eawiti64@gmail.com" class="contact-link">✉ eawiti64@gmail.com</a>
      <a href="tel:+254720179719" class="contact-link">📞 0720 179 719</a>
      <a href="#" class="contact-link">📍 Eldoret, Kenya</a>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <p>© 2026 <span>Emmanuel Omondi Awiti</span> · Sales & Marketing Professional · Eldoret, Kenya</p>
</footer>

<script>
  // Scroll reveal
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry, i) => {
      if (entry.isIntersecting) {
        setTimeout(() => entry.target.classList.add('visible'), i * 100);
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.1 });
  reveals.forEach(el => observer.observe(el));
</script>
</body>
</html>
