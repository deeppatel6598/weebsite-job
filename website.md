# Aivora Jobs — Website Build Specification

> **Design source:** 17 screenshots of NetBounce (exact layout replica)
> **Content source:** aivorajobs.com (real company details)
> **Goal:** Pixel-perfect responsive website matching screenshot design, all branding replaced with Aivora Jobs

---

## 1. Company Details

| Field | Value |
|---|---|
| Company Name | Aivora Jobs |
| Tagline | Launch Your Career with Strategy |
| Email | service@aivorajobs.com |
| Phone | +1 (212) 555-0198 |
| Address | Tech Plaza, Suite 400, New York, NY 10001 |
| Website | aivorajobs.com |
| LinkedIn | https://www.linkedin.com/company/ardentrecruitersllc |

---

## 2. Design Tokens

Paste these CSS custom properties at `:root` in `styles.css`. Every component references these — never hardcode colors.

```css
:root {
  /* ── Brand Colors ── */
  --blue-primary:    #003DA5;   /* nav bar, hero bg, CTA buttons */
  --blue-dark:       #002880;   /* hover states, footer */
  --blue-mid:        #1A56C4;   /* gradient mid-stop */
  --blue-light:      #2D6BE4;   /* lighter hero gradient end */
  --purple-accent:   #7C3AED;   /* pill labels on service pages */
  --yellow-accent:   #F59E0B;   /* service card #3, step card */
  --green-accent:    #10B981;   /* advantage card, step card */
  --cyan-accent:     #06B6D4;   /* service card, step card */
  --pink-accent:     #EC4899;   /* service card accent */
  --orange-accent:   #F97316;   /* step card #1 */
  --red-danger:      #EF4444;   /* "struggle" comparison card */

  /* ── Neutrals ── */
  --white:           #FFFFFF;
  --off-white:       #F8F9FA;
  --gray-100:        #F3F4F6;
  --gray-200:        #E5E7EB;
  --gray-400:        #9CA3AF;
  --gray-600:        #4B5563;
  --gray-800:        #1F2937;
  --dark:            #0D0D0D;   /* dark section backgrounds */

  /* ── Typography ── */
  --font:            'Inter', 'Segoe UI', Arial, sans-serif;
  --text-xs:         0.75rem;   /* 12px */
  --text-sm:         0.875rem;  /* 14px */
  --text-base:       1rem;      /* 16px */
  --text-lg:         1.125rem;  /* 18px */
  --text-xl:         1.25rem;   /* 20px */
  --text-2xl:        1.5rem;    /* 24px */
  --text-3xl:        1.875rem;  /* 30px */
  --text-4xl:        2.25rem;   /* 36px */
  --text-5xl:        3rem;      /* 48px */
  --text-6xl:        3.75rem;   /* 60px — hero headline desktop */

  /* ── Spacing ── */
  --sp-1:  0.25rem;   --sp-2:  0.5rem;   --sp-3:  0.75rem;
  --sp-4:  1rem;      --sp-6:  1.5rem;   --sp-8:  2rem;
  --sp-10: 2.5rem;    --sp-12: 3rem;     --sp-16: 4rem;
  --sp-20: 5rem;      --sp-24: 6rem;

  /* ── Layout ── */
  --container-max:   1200px;
  --container-px:    1.25rem;   /* 20px on mobile */

  /* ── Radius ── */
  --r-sm:   4px;   --r-md:   8px;   --r-lg:   12px;
  --r-xl:   16px;  --r-2xl:  24px;  --r-full: 9999px;

  /* ── Shadows ── */
  --shadow-sm:  0 1px 3px rgba(0,0,0,0.12);
  --shadow-md:  0 4px 12px rgba(0,0,0,0.15);
  --shadow-lg:  0 8px 32px rgba(0,0,0,0.18);

  /* ── Transitions ── */
  --ease-fast: 150ms ease;
  --ease-base: 250ms ease;
  --ease-slow: 400ms ease;
}
```

---

## 3. File Structure

```
aivora-jobs/
├── index.html                    ← Homepage
├── job-placement.html
├── recruitment-staffing.html
├── background-verification.html
├── it-training.html
├── payroll-taxes.html
├── about.html
├── contact.html
├── refer-earn.html
├── careers.html
├── insights.html
│
├── css/
│   ├── styles.css                ← ALL styles (tokens + components + pages)
│   └── animations.css            ← scroll-reveal, float keyframes, marquee
│
├── js/
│   ├── components.js             ← injects shared header + footer HTML
│   └── main.js                   ← all interactivity (nav, accordion, stats, etc.)
│
└── assets/
    ├── logo/
    │   └── aivora-logo.svg       ← white variant for dark nav
    ├── icons/                    ← SVG icons for service cards & steps
    └── images/
        ├── team/                 ← team headshots (placeholders ok)
        └── blog/                 ← article thumbnails
```

---

## 4. Shared Header Component

**Exact layout from screenshot 13.33.32:**

```html
<header class="site-header">
  <div class="container header-inner">

    <!-- Logo -->
    <a href="index.html" class="logo">
      <span class="logo-icon">A</span>
      <span class="logo-text">AIVORA<span class="logo-sub">JOBS</span></span>
    </a>

    <!-- Desktop Nav -->
    <nav class="main-nav" aria-label="Main navigation">
      <ul class="nav-list">
        <li class="nav-item has-mega">
          <button class="nav-link" aria-expanded="false">
            SERVICES <span class="nav-chevron">&#8964;</span>
          </button>
          <!-- Mega Menu: 3-column grid -->
          <div class="mega-menu" role="region">
            <div class="mega-grid">
              <a href="job-placement.html" class="mega-item">
                <strong>Job Placement</strong>
                <span>Your Partner in Career Success Across the USA</span>
              </a>
              <a href="recruitment-staffing.html" class="mega-item">
                <strong>Recruitment & Staffing</strong>
                <span>Technical Staffing Solutions That Scale Your Business</span>
              </a>
              <a href="it-training.html" class="mega-item">
                <strong>IT Training</strong>
                <span>Training that prepares candidates for real world careers</span>
              </a>
              <a href="background-verification.html" class="mega-item">
                <strong>Background Verification</strong>
                <span>Comprehensive Employee Background Check USA</span>
              </a>
              <a href="payroll-taxes.html" class="mega-item">
                <strong>Payroll & Taxes</strong>
                <span>Payroll & Taxes After Placement</span>
              </a>
              <a href="#" class="mega-item">
                <strong>Talent Acquisition</strong>
                <span>Full-Cycle Talent Acquisition Solutions</span>
              </a>
            </div>
          </div>
        </li>
        <li class="nav-item"><a href="about.html" class="nav-link">ABOUT US</a></li>
        <li class="nav-item"><a href="careers.html" class="nav-link">CAREER</a></li>
        <li class="nav-item"><a href="contact.html" class="nav-link">CONTACT</a></li>
        <li class="nav-item"><a href="refer-earn.html" class="nav-link">REFER & EARN</a></li>
        <li class="nav-item"><a href="insights.html" class="nav-link">INSIGHTS</a></li>
      </ul>
    </nav>

    <!-- CTA + Hamburger -->
    <a href="contact.html" class="btn btn-cta">Book Free Call &#9990;</a>
    <button class="hamburger" aria-label="Open menu" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>

  </div>
</header>
```

**Header CSS:**
```css
.site-header {
  position: sticky; top: 0; z-index: 1000;
  background: var(--blue-primary);
  box-shadow: var(--shadow-md);
}
.header-inner {
  display: flex; align-items: center; gap: var(--sp-6);
  max-width: var(--container-max);
  margin: 0 auto; padding: 0.75rem var(--container-px);
}
.logo { display: flex; align-items: center; gap: var(--sp-2); color: var(--white); text-decoration: none; }
.logo-icon {
  width: 36px; height: 36px; background: var(--white); color: var(--blue-primary);
  border-radius: var(--r-md); display: grid; place-items: center;
  font-weight: 800; font-size: var(--text-lg);
}
.logo-text { font-weight: 700; font-size: var(--text-lg); letter-spacing: 0.05em; }
.logo-sub { font-weight: 400; opacity: 0.8; margin-left: 2px; }
.nav-list { display: flex; list-style: none; gap: var(--sp-1); margin: 0; padding: 0; }
.nav-link {
  color: var(--white); text-decoration: none; font-size: var(--text-xs);
  font-weight: 600; letter-spacing: 0.08em; padding: var(--sp-2) var(--sp-3);
  border-radius: var(--r-md); background: none; border: none; cursor: pointer;
  transition: background var(--ease-fast);
}
.nav-link:hover { background: rgba(255,255,255,0.12); }
.btn-cta {
  margin-left: auto; white-space: nowrap;
  background: var(--white); color: var(--blue-primary);
  padding: 0.5rem 1.25rem; border-radius: var(--r-full);
  font-weight: 700; font-size: var(--text-sm); text-decoration: none;
  transition: transform var(--ease-fast), box-shadow var(--ease-fast);
}
.btn-cta:hover { transform: translateY(-1px); box-shadow: var(--shadow-md); }

/* Mega menu */
.mega-menu {
  position: absolute; top: 100%; left: 0; right: 0;
  background: var(--white); border-radius: 0 0 var(--r-xl) var(--r-xl);
  box-shadow: var(--shadow-lg); padding: var(--sp-6);
  display: none; /* shown by JS adding .is-open */
}
.mega-menu.is-open { display: block; }
.mega-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: var(--sp-4); }
.mega-item {
  display: flex; flex-direction: column; gap: var(--sp-1);
  padding: var(--sp-3); border-radius: var(--r-lg); text-decoration: none;
  color: var(--gray-800); transition: background var(--ease-fast);
}
.mega-item:hover { background: var(--gray-100); }
.mega-item strong { font-size: var(--text-sm); font-weight: 700; color: var(--blue-primary); }
.mega-item span { font-size: var(--text-xs); color: var(--gray-600); }

/* Hamburger (mobile) */
.hamburger { display: none; flex-direction: column; gap: 5px; background: none; border: none; cursor: pointer; padding: var(--sp-2); }
.hamburger span { display: block; width: 22px; height: 2px; background: var(--white); border-radius: 2px; transition: var(--ease-base); }
@media (max-width: 767px) {
  .main-nav { display: none; }
  .hamburger { display: flex; }
  .btn-cta { font-size: var(--text-xs); padding: 0.4rem 0.875rem; }
}
```

---

## 5. Shared Footer Component

**Structure (4 columns, dark background):**

```html
<footer class="site-footer">
  <div class="container footer-grid">
    <div class="footer-col footer-brand">
      <a href="index.html" class="logo logo--footer">
        <span class="logo-icon">A</span>
        <span class="logo-text">AIVORA<span class="logo-sub">JOBS</span></span>
      </a>
      <p>Connecting talent with opportunity. Your career partner across the USA.</p>
      <div class="social-links">
        <a href="https://www.linkedin.com/company/ardentrecruitersllc" aria-label="LinkedIn" target="_blank" rel="noopener noreferrer">in</a>
      </div>
    </div>
    <div class="footer-col">
      <h4>OUR SERVICES</h4>
      <ul>
        <li><a href="job-placement.html">Job Placement</a></li>
        <li><a href="recruitment-staffing.html">Recruitment & Staffing</a></li>
        <li><a href="it-training.html">IT Training</a></li>
        <li><a href="background-verification.html">Background Verification</a></li>
        <li><a href="payroll-taxes.html">Payroll & Taxes</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>COMPANY</h4>
      <ul>
        <li><a href="about.html">About Us</a></li>
        <li><a href="careers.html">Career</a></li>
        <li><a href="contact.html">Contact</a></li>
        <li><a href="refer-earn.html">Refer & Earn</a></li>
        <li><a href="insights.html">Insights</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>CONTACT</h4>
      <address>
        Tech Plaza, Suite 400<br>New York, NY 10001
      </address>
      <a href="tel:+12125550198">+1 (212) 555-0198</a>
      <a href="mailto:service@aivorajobs.com">service@aivorajobs.com</a>
      <div class="footer-subscribe">
        <h5>SUBSCRIBE</h5>
        <form class="subscribe-form">
          <input type="email" placeholder="Your email address">
          <button type="submit">→</button>
        </form>
      </div>
    </div>
  </div>
  <div class="footer-bottom">
    <div class="container">
      <p>© 2024 Aivora Jobs. All rights reserved.</p>
    </div>
  </div>
</footer>
```

**Footer CSS:**
```css
.site-footer { background: var(--dark); color: var(--gray-400); padding: var(--sp-16) 0 0; }
.footer-grid { display: grid; grid-template-columns: 2fr 1fr 1fr 1.5fr; gap: var(--sp-8); }
.footer-brand p { font-size: var(--text-sm); margin-top: var(--sp-4); line-height: 1.6; }
.footer-col h4 { color: var(--white); font-size: var(--text-xs); letter-spacing: 0.1em; margin-bottom: var(--sp-4); }
.footer-col ul { list-style: none; padding: 0; display: flex; flex-direction: column; gap: var(--sp-3); }
.footer-col a { color: var(--gray-400); text-decoration: none; font-size: var(--text-sm); transition: color var(--ease-fast); }
.footer-col a:hover { color: var(--white); }
.footer-bottom { border-top: 1px solid rgba(255,255,255,0.08); margin-top: var(--sp-12); padding: var(--sp-6) 0; }
.footer-bottom p { font-size: var(--text-sm); text-align: center; }
.subscribe-form { display: flex; gap: var(--sp-2); margin-top: var(--sp-2); }
.subscribe-form input { flex: 1; background: rgba(255,255,255,0.08); border: 1px solid rgba(255,255,255,0.15); border-radius: var(--r-md); padding: var(--sp-2) var(--sp-3); color: var(--white); font-size: var(--text-sm); }
.subscribe-form button { background: var(--blue-primary); color: var(--white); border: none; border-radius: var(--r-md); padding: var(--sp-2) var(--sp-4); cursor: pointer; }
@media (max-width: 767px) { .footer-grid { grid-template-columns: 1fr; gap: var(--sp-8); } }
```

---

## 6. Reusable Components

### 6.1 Hero Section (used on every page)

```html
<section class="hero" data-variant="job-placement">
  <div class="container hero-inner">
    <div class="hero-content">
      <span class="hero-pill">JOB PLACEMENT</span>
      <h1 class="hero-title">Turning Jobless Grads Into<br>Job-Ready Professionals</h1>
      <p class="hero-subtitle">Specialized job placement support for F-1, H-1B, H-4, GC, and USC candidates.
        From ATS-optimized resumes to recruiter-led job applications and interview coaching.</p>
      <div class="hero-actions">
        <a href="contact.html" class="btn btn-white">Get Free Resume Score →</a>
        <a href="#" class="btn btn-outline-white">Watch our Success</a>
      </div>
    </div>
    <div class="hero-visual">
      <!-- illustration placeholder -->
      <div class="hero-illustration"></div>
    </div>
  </div>
  <!-- floating blobs -->
  <div class="hero-blob hero-blob--1"></div>
  <div class="hero-blob hero-blob--2"></div>
</section>
```

```css
.hero {
  position: relative; overflow: hidden;
  background: radial-gradient(ellipse at 65% 40%, var(--blue-mid) 0%, var(--blue-primary) 45%, #001E6C 100%);
  color: var(--white);
  padding: var(--sp-16) 0 var(--sp-12);
  min-height: 85vh;
}
.hero-inner {
  display: grid; grid-template-columns: 1fr 1fr; gap: var(--sp-12);
  align-items: center; position: relative; z-index: 1;
}
.hero-pill {
  display: inline-block; border: 1px solid rgba(255,255,255,0.3);
  background: rgba(255,255,255,0.12); border-radius: var(--r-full);
  padding: 4px 14px; font-size: var(--text-xs); letter-spacing: 0.1em;
  text-transform: uppercase; margin-bottom: var(--sp-4);
}
.hero-title { font-size: var(--text-5xl); font-weight: 800; line-height: 1.1; margin-bottom: var(--sp-4); }
.hero-subtitle { font-size: var(--text-base); opacity: 0.85; line-height: 1.7; max-width: 520px; margin-bottom: var(--sp-8); }
.hero-actions { display: flex; gap: var(--sp-4); flex-wrap: wrap; }
.btn-white { background: var(--white); color: var(--blue-primary); padding: 0.75rem 1.5rem; border-radius: var(--r-full); font-weight: 700; text-decoration: none; font-size: var(--text-sm); transition: transform var(--ease-fast); }
.btn-white:hover { transform: translateY(-2px); }
.btn-outline-white { border: 2px solid rgba(255,255,255,0.5); color: var(--white); padding: 0.75rem 1.5rem; border-radius: var(--r-full); font-weight: 600; text-decoration: none; font-size: var(--text-sm); transition: border-color var(--ease-fast); }
.btn-outline-white:hover { border-color: var(--white); }
.hero-illustration { width: 100%; aspect-ratio: 1; background: rgba(255,255,255,0.06); border-radius: var(--r-2xl); }
/* Floating blobs */
.hero-blob { position: absolute; border-radius: 50%; opacity: 0.08; animation: float 7s ease-in-out infinite; }
.hero-blob--1 { width: 400px; height: 400px; background: var(--white); top: -100px; right: -80px; }
.hero-blob--2 { width: 250px; height: 250px; background: var(--blue-light); bottom: 60px; left: -60px; animation-delay: 3s; }
@keyframes float { 0%,100% { transform: translateY(0) rotate(0deg); } 50% { transform: translateY(-24px) rotate(5deg); } }
@media (max-width: 767px) {
  .hero-inner { grid-template-columns: 1fr; }
  .hero-title { font-size: var(--text-4xl); }
  .hero-visual { display: none; }
}
```

### 6.2 Stats Bar

```html
<section class="stats-bar">
  <div class="container stats-grid">
    <div class="stat-card">
      <span class="stat-num">230+</span>
      <span class="stat-label">Partner Companies</span>
      <span class="stat-desc">From Fortune 500 to innovative startups we have partnered with companies for direct placements.</span>
    </div>
    <div class="stat-card">
      <span class="stat-num">45 days</span>
      <span class="stat-label">Avg. Time of Placement</span>
      <span class="stat-desc">From Job Search to Job Offer we try to deliver it to within 45 days.</span>
    </div>
    <div class="stat-card stat-card--cta">
      <p class="stat-cta-text">Ready to Get Placed?</p>
      <a href="contact.html" class="btn btn-white btn-sm">Start Now →</a>
    </div>
  </div>
</section>
```

```css
.stats-bar { background: var(--off-white); padding: var(--sp-8) 0; }
.stats-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: var(--sp-6); }
.stat-card { padding: var(--sp-6); background: var(--white); border-radius: var(--r-xl); box-shadow: var(--shadow-sm); }
.stat-num { display: block; font-size: var(--text-4xl); font-weight: 800; color: var(--blue-primary); }
.stat-label { display: block; font-weight: 700; font-size: var(--text-base); margin: var(--sp-1) 0; }
.stat-desc { font-size: var(--text-sm); color: var(--gray-600); line-height: 1.5; }
.stat-card--cta { background: var(--blue-primary); color: var(--white); display: flex; flex-direction: column; justify-content: center; align-items: flex-start; gap: var(--sp-3); }
.stat-cta-text { font-size: var(--text-xl); font-weight: 700; }
@media (max-width: 767px) { .stats-grid { grid-template-columns: 1fr; } }
```

### 6.3 Accordion Section

```html
<section class="accordion-section">
  <div class="container">
    <h2 class="section-title">Complete Job Search Solution</h2>
    <p class="section-sub">From professional resume writing to interview coaching and full-service job application support,
      we provide everything you need to secure your dream job in the USA.</p>
    <a href="contact.html" class="btn btn-blue">Start your Journey →</a>

    <div class="accordion" role="list">
      <details class="accordion-item">
        <summary class="accordion-trigger">
          <span class="acc-icon">&#128188;</span>
          Full-Time Job Placement
          <span class="acc-plus">+</span>
        </summary>
        <div class="accordion-body">
          <p>We connect job seekers directly with top U.S. employers for full-time roles,
             handling applications, follow-ups, and interview coordination end-to-end.</p>
        </div>
      </details>
      <details class="accordion-item">
        <summary class="accordion-trigger">
          <span class="acc-icon">&#128196;</span>
          Resume Writing & Optimization
          <span class="acc-plus">+</span>
        </summary>
        <div class="accordion-body">
          <p>We revamp your resume with clear structure, strong keywords, and compelling language
             so you can confidently stand out in the ATS and to recruiters.</p>
        </div>
      </details>
      <details class="accordion-item">
        <summary class="accordion-trigger">
          <span class="acc-icon">&#127942;</span>
          Interview Preparation & Coaching
          <span class="acc-plus">+</span>
        </summary>
        <div class="accordion-body">
          <p>We help you prepare for technical and behavioral interviews step by step—covering
             concepts, practice questions, and mock sessions with real-time feedback.</p>
        </div>
      </details>
      <details class="accordion-item">
        <summary class="accordion-trigger">
          <span class="acc-icon">&#128269;</span>
          Job Application Services
          <span class="acc-plus">+</span>
        </summary>
        <div class="accordion-body">
          <p>Our team applies to relevant openings on your behalf, tracks responses,
             and follows up with recruiters—so you spend time preparing, not browsing boards.</p>
        </div>
      </details>
    </div>
  </div>
</section>
```

```css
.accordion-section { background: var(--dark); color: var(--white); padding: var(--sp-20) 0; }
.section-title { font-size: var(--text-4xl); font-weight: 800; margin-bottom: var(--sp-4); }
.section-sub { font-size: var(--text-base); opacity: 0.8; line-height: 1.7; max-width: 680px; margin-bottom: var(--sp-6); }
.accordion { margin-top: var(--sp-10); border-top: 1px solid rgba(255,255,255,0.1); }
.accordion-item { border-bottom: 1px solid rgba(255,255,255,0.1); }
.accordion-trigger {
  display: flex; align-items: center; gap: var(--sp-4);
  width: 100%; padding: var(--sp-6) 0; cursor: pointer;
  list-style: none; font-size: var(--text-lg); font-weight: 600;
}
.accordion-trigger::-webkit-details-marker { display: none; }
.acc-icon { font-size: var(--text-xl); opacity: 0.7; }
.acc-plus { margin-left: auto; font-size: var(--text-2xl); font-weight: 300; transition: transform var(--ease-base); }
details[open] .acc-plus { transform: rotate(45deg); }
.accordion-body { padding: 0 0 var(--sp-6) calc(var(--text-xl) + var(--sp-4)); }
.accordion-body p { font-size: var(--text-sm); opacity: 0.75; line-height: 1.8; }
```

### 6.4 Comparison Cards (Red / Green)

```html
<section class="comparison-section">
  <div class="container">
    <h2>Why Job Seekers Choose Aivora Jobs</h2>
    <p>See how the right guidance and strategy can transform your job search.</p>
    <div class="comparison-grid">
      <div class="comparison-card comparison-card--bad">
        <div class="card-badge card-badge--red">&#10006;</div>
        <h3>The Job Search Struggle</h3>
        <p class="card-sub">Without Aivora Jobs</p>
        <ul class="check-list check-list--bad">
          <li>Applying to hundreds of jobs with no response</li>
          <li>Unable to find fulltime roles</li>
          <li>Resumes not optimized for ATS systems</li>
          <li>Difficulty finding quality job opportunities</li>
          <li>No interview coaching or practice</li>
        </ul>
      </div>
      <div class="comparison-card comparison-card--good">
        <div class="card-badge card-badge--green">&#10004;</div>
        <h3>The Aivora Advantage</h3>
        <p class="card-sub">With Aivora Jobs</p>
        <ul class="check-list check-list--good">
          <li>Strategic applications for 3–4 interviews weekly</li>
          <li>No fulltime role — no contract or temporary role</li>
          <li>ATS friendly resume for higher shortlist chance</li>
          <li>Dedicated recruiter for daily quality applications</li>
          <li>Mock interviews and real-time coaching support</li>
        </ul>
      </div>
    </div>
  </div>
</section>
```

```css
.comparison-section { padding: var(--sp-20) 0; background: var(--white); }
.comparison-section h2 { font-size: var(--text-4xl); font-weight: 800; text-align: center; margin-bottom: var(--sp-2); }
.comparison-section p { text-align: center; color: var(--gray-600); margin-bottom: var(--sp-10); }
.comparison-grid { display: grid; grid-template-columns: 1fr 1fr; gap: var(--sp-6); }
.comparison-card { position: relative; padding: var(--sp-8); border-radius: var(--r-2xl); }
.comparison-card--bad { background: #FEF2F2; border: 1px solid #FECACA; }
.comparison-card--good { background: #F0FDF4; border: 1px solid #BBF7D0; }
.card-badge {
  position: absolute; top: var(--sp-4); right: var(--sp-4);
  width: 40px; height: 40px; border-radius: var(--r-full);
  display: grid; place-items: center; font-size: var(--text-lg); font-weight: 700;
}
.card-badge--red { background: var(--red-danger); color: var(--white); }
.card-badge--green { background: var(--green-accent); color: var(--white); }
.comparison-card h3 { font-size: var(--text-xl); font-weight: 700; margin-bottom: var(--sp-1); }
.card-sub { font-size: var(--text-sm); color: var(--gray-600); margin-bottom: var(--sp-6); }
.check-list { list-style: none; padding: 0; display: flex; flex-direction: column; gap: var(--sp-3); }
.check-list li { font-size: var(--text-sm); padding-left: var(--sp-6); position: relative; }
.check-list--bad li::before { content: "✕"; position: absolute; left: 0; color: var(--red-danger); font-weight: 700; }
.check-list--good li::before { content: "✓"; position: absolute; left: 0; color: var(--green-accent); font-weight: 700; }
@media (max-width: 767px) { .comparison-grid { grid-template-columns: 1fr; } }
```

### 6.5 Process Step Cards (6 Steps)

```html
<section class="process-section">
  <div class="container">
    <h2>Simple 6-Step Placement Process</h2>
    <div class="process-grid">
      <div class="process-card" style="--card-color: #F97316;">
        <span class="step-num">01</span>
        <h3>Share Your Goals</h3>
        <p>Tell us about your target roles, skills, and visa status so we can tailor the strategy.</p>
      </div>
      <div class="process-card" style="--card-color: #F59E0B;">
        <span class="step-num">02</span>
        <h3>Resume & Profile Build</h3>
        <p>We craft an ATS-optimized resume and a standout LinkedIn profile aligned to your strengths.</p>
      </div>
      <div class="process-card" style="--card-color: #10B981;">
        <span class="step-num">03</span>
        <h3>Targeted Applications</h3>
        <p>Our recruiters apply to quality openings on your behalf — 3–4 interviews per week, guaranteed.</p>
      </div>
      <div class="process-card" style="--card-color: #06B6D4;">
        <span class="step-num">04</span>
        <h3>Interview Preparation</h3>
        <p>Mock sessions, concept review, and real-time on-call coaching to get you interview-confident.</p>
      </div>
      <div class="process-card" style="--card-color: #7C3AED;">
        <span class="step-num">05</span>
        <h3>Offer Negotiation</h3>
        <p>We guide you through offer evaluation, negotiation, and acceptance for the best outcome.</p>
      </div>
      <div class="process-card" style="--card-color: #3B82F6;">
        <span class="step-num">06</span>
        <h3>Onboarding Support</h3>
        <p>Stay stress-free from offer to day one with our end-to-end onboarding documentation support.</p>
      </div>
    </div>
  </div>
</section>
```

```css
.process-section { padding: var(--sp-20) 0; background: var(--off-white); }
.process-section h2 { font-size: var(--text-4xl); font-weight: 800; text-align: center; margin-bottom: var(--sp-10); }
.process-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: var(--sp-6); }
.process-card {
  background: var(--card-color, var(--blue-primary));
  color: var(--white); padding: var(--sp-8); border-radius: var(--r-2xl);
  transition: transform var(--ease-base);
}
.process-card:hover { transform: translateY(-4px); }
.step-num { font-size: var(--text-5xl); font-weight: 900; opacity: 0.3; display: block; }
.process-card h3 { font-size: var(--text-xl); font-weight: 700; margin: var(--sp-2) 0 var(--sp-3); }
.process-card p { font-size: var(--text-sm); opacity: 0.9; line-height: 1.7; }
@media (max-width: 767px) { .process-grid { grid-template-columns: 1fr; } }
@media (min-width: 768px) and (max-width: 1023px) { .process-grid { grid-template-columns: repeat(2, 1fr); } }
```

### 6.6 Partner Logos Bar (Marquee)

```html
<section class="logos-bar">
  <p class="logos-label">Candidates Placed in</p>
  <div class="logos-track-wrapper">
    <div class="logos-track">
      <!-- Duplicate list for seamless loop -->
      <span class="logo-pill">Amazon</span>
      <span class="logo-pill">Microsoft</span>
      <span class="logo-pill">Google</span>
      <span class="logo-pill">Meta</span>
      <span class="logo-pill">Goldman Sachs</span>
      <span class="logo-pill">PayPal</span>
      <span class="logo-pill">Visa</span>
      <span class="logo-pill">Mastercard</span>
      <span class="logo-pill">NVIDIA</span>
      <span class="logo-pill">Cognizant</span>
      <span class="logo-pill">TCS</span>
      <span class="logo-pill">Wipro</span>
      <!-- duplicate for marquee seamlessness -->
      <span class="logo-pill">Amazon</span>
      <span class="logo-pill">Microsoft</span>
      <span class="logo-pill">Google</span>
      <span class="logo-pill">Meta</span>
      <span class="logo-pill">Goldman Sachs</span>
      <span class="logo-pill">PayPal</span>
      <span class="logo-pill">Visa</span>
      <span class="logo-pill">Mastercard</span>
      <span class="logo-pill">NVIDIA</span>
      <span class="logo-pill">Cognizant</span>
      <span class="logo-pill">TCS</span>
      <span class="logo-pill">Wipro</span>
    </div>
  </div>
</section>
```

```css
.logos-bar { padding: var(--sp-8) 0; background: var(--white); overflow: hidden; }
.logos-label { text-align: center; font-size: var(--text-sm); color: var(--gray-400); letter-spacing: 0.05em; margin-bottom: var(--sp-4); }
.logos-track-wrapper { overflow: hidden; }
.logos-track {
  display: flex; gap: var(--sp-6); width: max-content;
  animation: marquee 30s linear infinite;
}
.logos-track:hover { animation-play-state: paused; }
.logo-pill {
  display: inline-flex; align-items: center;
  padding: var(--sp-2) var(--sp-4); border: 1px solid var(--gray-200);
  border-radius: var(--r-full); font-size: var(--text-sm); font-weight: 600;
  color: var(--gray-600); white-space: nowrap; background: var(--white);
}
@keyframes marquee { from { transform: translateX(0); } to { transform: translateX(-50%); } }
```

### 6.7 CTA Banner (repeats on every page above footer)

```html
<section class="cta-banner">
  <div class="container cta-inner">
    <div class="cta-content">
      <h2>Got a Job Hunt Stress or Hiring Problem? We Love Those</h2>
      <p>Big careers and great teams actually start with a sit-down message. Send in one and let's see what we can build together.</p>
      <div class="cta-actions">
        <a href="contact.html" class="btn btn-white">Book Free Call →</a>
        <a href="about.html" class="btn btn-outline-white">Meet Our Team</a>
      </div>
    </div>
    <div class="cta-image">
      <!-- Team photo placeholder -->
      <div class="cta-img-placeholder"></div>
    </div>
  </div>
</section>
```

```css
.cta-banner {
  background: radial-gradient(ellipse at 30% 50%, var(--blue-mid) 0%, var(--blue-primary) 60%, #001E6C 100%);
  color: var(--white); padding: var(--sp-16) 0; overflow: hidden;
}
.cta-inner { display: grid; grid-template-columns: 1fr auto; align-items: center; gap: var(--sp-12); }
.cta-content h2 { font-size: var(--text-4xl); font-weight: 800; max-width: 560px; margin-bottom: var(--sp-4); }
.cta-content p { opacity: 0.8; max-width: 460px; margin-bottom: var(--sp-8); line-height: 1.7; }
.cta-actions { display: flex; gap: var(--sp-4); flex-wrap: wrap; }
.cta-img-placeholder { width: 280px; height: 320px; background: rgba(255,255,255,0.1); border-radius: var(--r-2xl); }
@media (max-width: 767px) { .cta-inner { grid-template-columns: 1fr; } .cta-img-placeholder { display: none; } }
```

### 6.8 FAQ Section

```html
<section class="faq-section">
  <div class="container faq-inner">
    <div class="faq-header">
      <h2>Frequently asked questions</h2>
      <p>Everything you need to know about our job placement services. If you're looking for something else, just contact us.</p>
    </div>
    <div class="faq-list accordion">
      <details class="accordion-item faq-item">
        <summary class="accordion-trigger">
          How do international students get a job in the USA?
          <span class="acc-plus">+</span>
        </summary>
        <div class="accordion-body">
          <p>International students can get jobs through OPT/CPT authorization. Aivora Jobs specializes
             in helping F-1, H-1B, H-4 EAD candidates navigate the hiring process and land full-time roles.</p>
        </div>
      </details>
      <details class="accordion-item faq-item">
        <summary class="accordion-trigger">
          What is the best agency for IT and Non-IT job placement service for international students and job seekers?
          <span class="acc-plus">+</span>
        </summary>
        <div class="accordion-body">
          <p>Aivora Jobs is a trusted partner for both IT and Non-IT placement, with a proven track record
             of placing candidates at Fortune 500 companies and top startups across the USA.</p>
        </div>
      </details>
      <details class="accordion-item faq-item">
        <summary class="accordion-trigger">
          Do you offer job placement for OPT and CPT students?
          <span class="acc-plus">+</span>
        </summary>
        <div class="accordion-body">
          <p>Yes. We specialize in OPT and CPT placements and have successfully placed hundreds of
             students at leading US companies within their authorization windows.</p>
        </div>
      </details>
      <details class="accordion-item faq-item">
        <summary class="accordion-trigger">
          Can international students get H1B sponsorship jobs in the USA?
          <span class="acc-plus">+</span>
        </summary>
        <div class="accordion-body">
          <p>Yes. We work with employers who are open to H1B sponsorship and can connect you with
             opportunities that include visa sponsorship support.</p>
        </div>
      </details>
    </div>
  </div>
</section>
```

```css
.faq-section { padding: var(--sp-20) 0; background: var(--white); }
.faq-inner { display: grid; grid-template-columns: 1fr 1.5fr; gap: var(--sp-16); }
.faq-header h2 { font-size: var(--text-3xl); font-weight: 800; }
.faq-header p { color: var(--gray-600); margin-top: var(--sp-4); line-height: 1.6; }
.faq-item .accordion-trigger { color: var(--gray-800); font-size: var(--text-base); }
@media (max-width: 767px) { .faq-inner { grid-template-columns: 1fr; } }
```

### 6.9 Insights / Blog Tiles

```html
<section class="insights-section">
  <div class="container">
    <div class="insights-header">
      <h2>Insights That Empower Careers & Businesses</h2>
      <a href="insights.html" class="btn btn-sm btn-outline-dark">View All Insights →</a>
    </div>
    <div class="insights-grid">
      <article class="insight-card">
        <div class="insight-img insight-img--purple"></div>
        <div class="insight-body">
          <span class="insight-tag">Career</span>
          <span class="insight-date">January 12, 2026</span>
          <h3>STEM in the U.S.: Big Opportunities, Tough Realities</h3>
          <p>Where STEM careers start hiring talent and what you need to know.</p>
        </div>
      </article>
      <article class="insight-card">
        <div class="insight-img insight-img--green"></div>
        <div class="insight-body">
          <span class="insight-tag">Hiring</span>
          <span class="insight-date">January 10, 2026</span>
          <h3>The Companies Quietly Powering the U.S. Hiring Engine</h3>
          <p>Staffing firms forecast hiring talent and opportunities.</p>
        </div>
      </article>
      <article class="insight-card">
        <div class="insight-img insight-img--blue"></div>
        <div class="insight-body">
          <span class="insight-tag">OPT</span>
          <span class="insight-date">January 8, 2026</span>
          <h3>The Job Search Struggle International Students Face in the U.S.</h3>
          <p>U.S.-based issues find one and let's see what we can build.</p>
        </div>
      </article>
      <article class="insight-card">
        <div class="insight-img insight-img--yellow"></div>
        <div class="insight-body">
          <span class="insight-tag">OPT</span>
          <span class="insight-date">January 6, 2026</span>
          <h3>The 90-Day OPT Clock: A Career Defining Window</h3>
          <p>Your first job appears in these 90 days — get started.</p>
        </div>
      </article>
    </div>
  </div>
</section>
```

```css
.insights-section { padding: var(--sp-20) 0; background: var(--off-white); }
.insights-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: var(--sp-8); }
.insights-header h2 { font-size: var(--text-3xl); font-weight: 800; }
.insights-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: var(--sp-6); }
.insight-card { background: var(--white); border-radius: var(--r-xl); overflow: hidden; box-shadow: var(--shadow-sm); transition: transform var(--ease-base); }
.insight-card:hover { transform: translateY(-4px); }
.insight-img { height: 160px; }
.insight-img--purple { background: linear-gradient(135deg, #7C3AED, #4F46E5); }
.insight-img--green  { background: linear-gradient(135deg, #10B981, #059669); }
.insight-img--blue   { background: linear-gradient(135deg, #3B82F6, #1D4ED8); }
.insight-img--yellow { background: linear-gradient(135deg, #F59E0B, #D97706); }
.insight-body { padding: var(--sp-4); }
.insight-tag { font-size: var(--text-xs); font-weight: 700; color: var(--blue-primary); text-transform: uppercase; letter-spacing: 0.08em; }
.insight-date { font-size: var(--text-xs); color: var(--gray-400); margin-left: var(--sp-3); }
.insight-body h3 { font-size: var(--text-base); font-weight: 700; margin: var(--sp-2) 0 var(--sp-1); line-height: 1.4; }
.insight-body p { font-size: var(--text-xs); color: var(--gray-600); }
@media (max-width: 767px) { .insights-grid { grid-template-columns: 1fr; } }
@media (min-width: 768px) and (max-width: 1023px) { .insights-grid { grid-template-columns: repeat(2, 1fr); } }
```

---

## 7. Page-by-Page Content Specification

### Page 1: `index.html` — Homepage

**Hero:**
- Pill label: none (plain sky-blue gradient with floating cloud decorations)
- H1: `Connecting Talent with<br>Opportunity Across the USA`
- Subtitle: `Aivora Jobs is your trusted career partner — from ATS-optimized resumes and interview coaching to direct employer connections and visa-friendly placements across the United States.`
- CTA 1: `Get Started →`  (links to contact.html)
- CTA 2: `Learn More`  (links to about.html)
- Background: lighter sky blue: `linear-gradient(135deg, #1a6fd4 0%, #003DA5 60%, #001E6C 100%)`

**Section Order:**
1. Header
2. Hero (sky blue, full width, centered text, floating cloud blobs)
3. Partner logos marquee ("Candidates Placed in" — Amazon, Microsoft, Google, Meta, Goldman Sachs, PayPal, Visa, Mastercard, NVIDIA, Cognizant, TCS, Wipro)
4. **"So, What Is Aivora Jobs?"** — two-column: left = 4 bullet features, right = paragraph + icon
5. **"Why Job Seekers & Employers Choose Aivora"** — 2-col feature list with blue background
6. **Blue CTA band** — "Workforce Solution for Businesses and Job Seekers"
7. **6 Service Cards** — grid: Job Placement (purple), Recruitment & Staffing (blue), IT Training (cyan), Background Verification (green), Payroll & Taxes (yellow), Talent Acquisition (pink)
8. **Live Placement Updates** — 2 success story cards with company logos
9. **Stats** — `5+` Years, `380K+` Professionals Helped, `12+` Industries
10. **4-Step Process** — orange, yellow, green, cyan colored cards
11. **Awards & Certifications** — badge grid
12. **"Our Mission & Vision"** — split with circular illustration placeholder
13. **Insights preview** — 2 article tiles
14. CTA Banner
15. Footer

**Service card content:**
```
Job Placement      — Your Partner in Career Success Across the USA
Recruitment & Staffing — Technical Staffing Solutions That Scale Your Business
IT Training        — Training That Prepares Candidates for Real World Careers
Background Verification — Comprehensive Employee Background Check USA
Payroll & Taxes    — Payroll & Taxes Management After Placement
Talent Acquisition — Full-Cycle Talent Acquisition Solutions
```

---

### Page 2: `job-placement.html` — Job Placement

**Hero:**
- Pill: `JOB PLACEMENT`
- H1: `Turning Jobless Grads Into<br>Job-Ready Professionals`
- Subtitle: `Specialized job placement support for F-1, H-1B, H-4, GC, and USC candidates. From ATS-optimized resumes to recruiter-led job applications and interview coaching — we help job seekers launch their careers in the U.S. with full-time roles.`
- CTA 1: `Get Free Resume Score →`
- CTA 2: `Watch our Success`
- Hero visual: Before/After two figures (graduation gown → business suit) with labels

**Sections:**
1. Hero
2. Partner logos ("Candidates Placed in")
3. Stats bar: `230+ Partner Companies` | `45 days Avg. Time of Placement` | CTA: "Ready to Get Placed?"
4. Accordion (dark): "Complete Job Search Solution" — 4 items (Full-Time Job Placement, Resume Writing & Optimization, Interview Preparation & Coaching, Job Application Services)
5. Comparison cards: "Why Job Seekers Choose Aivora Jobs"
6. CTA Banner
7. Footer

---

### Page 3: `recruitment-staffing.html` — Recruitment & Staffing

**Hero:**
- Pill: `RECRUITMENT & STAFFING`
- H1: `Consider Us Your Behind-the-Scenes Hiring Partner`
- Subtitle: `We source, screen, and place top talent across IT, finance, healthcare, and more. From job posting to onboarding, Aivora handles recruitment end-to-end so your team can focus on growth.`
- CTA 1: `Start Hiring Now →`
- CTA 2: `Watch our Success`

**Stats:** `498+` Candidates Placed | `$470,000` Saved in Hiring Costs | `18 Days` Avg. Time to Hire | CTA: "Still Hiring?"

**Accordion items:** Transparent Process | Consistent Candidate Resources | Proactive Hiring Solutions | End-to-End Talent Pipeline

---

### Page 4: `background-verification.html` — Background Verification

**Hero:**
- Pill: `BACKGROUND VERIFICATION`
- H1: `Comprehensive Employee Background Check USA`
- Subtitle: `Protect your business with thorough employee background checks, employment verification, education screening, and criminal background check services. Trusted by companies across the USA.`
- CTA 1: `Start Background Consultation →`
- CTA 2: `Watch our Success`

**Stats:** `500K+` Verifications Completed | `99.9%` Accuracy Rate | `1000+` Clients Served | CTA: "Need a Check?"

**Accordion items:** Employment Verification | Education Verification | Criminal Background Check | Reference Verification

---

### Page 5: `it-training.html` — IT Training

**Hero:**
- Pill: `IT TRAINING`
- H1: `Not Just Training.<br>Job-Ready Transformation.`
- Subtitle: `We help you prepare for technical interviews step by step — covering concepts, practice questions, and mock sessions. Role-based training aligned to real job requirements.`
- CTA 1: `Consult About Skills →`
- CTA 2: `Watch our Success`

**Stats:** `3400+` Trained | `98%` Success Rate | `45+` Role Tracks | CTA: "Confused about role?"

**Accordion items:** Role-Based IT Training | Resume & Profile Building | Interview Preparation & Mock Sessions | Practical Projects & Real Exposure

---

### Page 6: `payroll-taxes.html` — Payroll & Taxes

**Hero:**
- Pill: `PAYROLL & TAXES`
- H1: `Your Offshore Accounting Team That Actually Feels In-House`
- Subtitle: `We manage payroll, tax filings, bookkeeping, and compliance so your business can scale without the overhead. Trusted by 100+ companies across the USA.`
- CTA 1: `Need an Accountant →`
- CTA 2: `Watch our Success`

**Stats:** `60%` Costs Saved | `99.9%` Data Security Compliance | `4 Days` Avg. Close Time | CTA: "Need an Accountant?"

**Accordion items:** Bookkeeping & Financial Records | Tax Preparation & Filing | Payroll Processing | Financial Reporting & Insights

---

### Page 7: `about.html` — About Us

**Hero:**
- Pill: `ABOUT AIVORA JOBS`
- H1: `Connecting Talent with<br>Opportunity Since 2021`
- Subtitle: `Aivora Jobs was founded with the belief that job seekers and companies both deserve better. We build bridges between top talent and leading employers across the USA.`
- CTA 1: `Join Our Team →`
- CTA 2: `Explore Services`
- Hero visual: circular illustration with diverse professional figures

**Sections:**
1. Hero
2. Intro text: "At Aivora Jobs, we know that behind every job search and every open role, there's a goal of building something and helping teams. What started as a mission to connect talented professionals with the right opportunities has grown into helping global talent succeed through amazing hiring, global talent placement, and career support."
3. Stats: `5+` Years | `5K+` Professionals | `360+` Employers | `12+` Industries
4. **"Our Commitment To Individuals and Companies"** — 4 commitment cards:
   - Careers, Not Just Jobs
   - Deadline-Heavy Deadlines (met every time)
   - Partnership Driven
   - Continuous Innovation
5. **"Our Journey of Building Trust in Recruitment"** — image + "The Making of Aivora Jobs" narrative
6. **"Meet the People Behind Aivora Jobs' Success"** — 4 team member photo cards (use placeholder names: Founder, Co-Founder, Head of Talent, Head of Technology)
7. **"Ready to Take the Next Step?"** — 3-col mini feature list + CTAs
8. FAQ accordion
9. Insights preview
10. CTA Banner
11. Footer

---

### Page 8: `contact.html` — Contact

**Hero:**
- Pill: `CONTACT US`
- H1: `Got Questions? Let's Talk`
- Subtitle: `Connect with people behind Aivora Jobs to discuss your need and discover how our services can support your goal.`
- CTA 1: `Connect Now →`
- CTA 2: `Explore Services`

**Contact Form Card** ("Let's Make Something Happen"):
```
Fields: Last Name | First Name
        Email address
        Phone number
        Enter your message...
        [Send] button (blue, full width)
Consent: "By submitting the form, you agree to receive emails, calls, or messages from the Aivora Jobs team regarding your inquiry."
```

**Contact Info (below form):**
- Visit Us: Tech Plaza, Suite 400, New York, NY 10001
- Email us on: service@aivorajobs.com
- Phone: +1 (212) 555-0198

**Partner logos:** Amazon, PayPal, Microsoft, Discover, Intel, Google, Meta, Goldman Sachs

**FAQ items (10+):**
1. How do international students get a job in the USA?
2. What is the best agency for IT and Non-IT job placement for international students?
3. Do you offer job placement for OPT and CPT students?
4. Can international students get H1B sponsorship jobs in the USA?
5. Do you follow fulltime jobs or contract jobs?
6. How much does the job placement service of Aivora Jobs cost?
7. Why should companies use a staffing agency instead of hiring in-house?
8. Can companies outsource talent acquisition to external partners?
9. Can one company handle recruitment, payroll, and compliance together?
10. Where is Aivora Jobs based?

**FAQ Answers (use abbreviated answers matching the page tone):**
- Q10 answer: "Aivora Jobs is based in New York, NY — Tech Plaza, Suite 400, New York, NY 10001. We serve clients and candidates across the entire United States."

---

### Page 9: `refer-earn.html` — Refer & Earn

**Hero:**
- Pill: `REFERRAL REWARDS PROGRAM`
- H1: `Refer Friends, Earn Rewards — Everyone Wins!`
- Subtitle: `Share Aivora Jobs with your network and earn real cash rewards every time someone you refer enrolls in our services.`
- CTA: `Start Earning →`

**3-Step Process:**
1. Refer a Friend — Share your unique referral link with anyone job hunting
2. They Enroll — Your friend signs up for any Aivora Jobs service
3. Earn Rewards — Receive your reward within 7 business days

**Tier Table:**

| Plan | Starter | Premium | Pro Plan | Elite Plan |
|---|---|---|---|---|
| Reward Per Referral | $200 | $310 | $400 | $400 |
| Unlimited Referrals | ✓ | ✓ | ✓ | ✓ |
| Priority Support | ✗ | ✓ | ✓ | ✓ |
| Bonus Milestones | ✗ | ✗ | ✓ | ✓ |
| Dedicated Manager | ✗ | ✗ | ✗ | ✓ |

**Stats:** `3750+` Active Referrers | `$2.4M+` Total Rewards Paid | `$200` Average Per Referral

---

### Page 10: `careers.html` — Careers

**Hero:**
- Pill: `WORKPLACE`
- H1: `Work With People Who Send Memes And Still Get Things Done`
- Subtitle: `At Aivora Jobs, culture isn't a slide in a pitch deck — it's how we actually work. Join a team that's remote-friendly, results-driven, and genuinely fun.`
- CTA 1: `Apply Now`
- CTA 2: `Explore More`

**Sections:**
1. "The Aivora Vibe" — culture description
2. Photo mosaic grid (8-9 team/culture placeholder images)
3. Stats: `98%` Retention Rate | `4.8/5` Team Culture Score | `38%` YoY Growth
4. **Job Listings** — filter tabs (All / Remote / Flex / Part Time):
   - US Recruiter — Remote — Full Time
   - HR Executive — Remote — Full Time
   - Head of Marketing — Remote — Full Time
   - Process Analyst — Remote — Full Time

---

### Page 11: `insights.html` — Insights

**Hero:**
- Pill: `INSIGHTS`
- H1: `Insights and Updates`
- Subtitle: `Career advice, hiring trends, and industry news — curated for job seekers and employers.`

**Article tiles (4 required — use same 4 from insights component above):**
1. STEM in the U.S.: Big Opportunities, Tough Realities
2. The Companies Quietly Powering the U.S. Hiring Engine
3. The Job Search Struggle International Students Face in the U.S.
4. The 90-Day OPT Clock: A Career Defining Window

**"Latest Blogs" grid:** repeat same 4 articles in a 2×2 or 3-column layout

---

## 8. JavaScript — `main.js`

```js
document.addEventListener('DOMContentLoaded', () => {
  initMobileNav();
  initMegaMenu();
  initAccordions();
  initStickyHeader();
  initScrollReveal();
  initLogoMarquee();
  initCountUpStats();
  initActivePage();
});

// 1. Mobile nav — hamburger opens overlay
function initMobileNav() {
  const burger = document.querySelector('.hamburger');
  const nav = document.querySelector('.main-nav');
  if (!burger) return;
  burger.addEventListener('click', () => {
    const open = burger.getAttribute('aria-expanded') === 'true';
    burger.setAttribute('aria-expanded', String(!open));
    nav.classList.toggle('is-open', !open);
    document.body.classList.toggle('nav-open', !open);
  });
}

// 2. Mega menu — hover on desktop, click on mobile
function initMegaMenu() {
  const trigger = document.querySelector('.has-mega');
  const menu = document.querySelector('.mega-menu');
  if (!trigger || !menu) return;
  trigger.addEventListener('mouseenter', () => menu.classList.add('is-open'));
  trigger.addEventListener('mouseleave', () => menu.classList.remove('is-open'));
  trigger.querySelector('button').addEventListener('click', () => menu.classList.toggle('is-open'));
}

// 3. Sticky header shadow
function initStickyHeader() {
  const header = document.querySelector('.site-header');
  window.addEventListener('scroll', () => {
    header.classList.toggle('is-scrolled', window.scrollY > 60);
  }, { passive: true });
}

// 4. Scroll reveal — fade-in-up
function initScrollReveal() {
  const els = document.querySelectorAll('[data-reveal]');
  const io = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('revealed'); io.unobserve(e.target); } });
  }, { threshold: 0.1 });
  els.forEach(el => io.observe(el));
}

// 5. Count-up animation for stat numbers
function initCountUpStats() {
  const stats = document.querySelectorAll('.stat-num');
  const io = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (!e.isIntersecting) return;
      const el = e.target;
      const raw = el.textContent;
      const num = parseFloat(raw.replace(/[^0-9.]/g, ''));
      const suffix = raw.replace(/[0-9.]/g, '');
      if (isNaN(num)) return;
      let start = 0; const dur = 1800;
      const step = (ts) => {
        if (!start) start = ts;
        const progress = Math.min((ts - start) / dur, 1);
        el.textContent = (Math.floor(progress * num * 10) / 10) + suffix;
        if (progress < 1) requestAnimationFrame(step);
      };
      requestAnimationFrame(step);
      io.unobserve(el);
    });
  }, { threshold: 0.5 });
  stats.forEach(s => io.observe(s));
}

// 6. Highlight active nav link
function initActivePage() {
  const page = location.pathname.split('/').pop() || 'index.html';
  document.querySelectorAll('.nav-link').forEach(link => {
    if (link.getAttribute('href') === page) link.classList.add('active');
  });
}
```

---

## 9. `components.js` — Header & Footer Injection

```js
// Insert shared header and footer to avoid copy-paste across 11 HTML files
const HEADER = `... (full header HTML from Section 4) ...`;
const FOOTER = `... (full footer HTML from Section 5) ...`;

document.addEventListener('DOMContentLoaded', () => {
  document.body.insertAdjacentHTML('afterbegin', HEADER);
  document.body.insertAdjacentHTML('beforeend', FOOTER);
  // run main.js functions that depend on header/footer existing
  if (typeof initMobileNav === 'function') {
    initMobileNav(); initMegaMenu(); initStickyHeader(); initActivePage();
  }
});
```

Each HTML page should include ONLY:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PAGE TITLE — Aivora Jobs</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="css/styles.css">
  <link rel="stylesheet" href="css/animations.css">
</head>
<body data-page="PAGE-SLUG">
  <!-- page-specific content here — NO header/footer needed, injected by components.js -->
  <main>
    <!-- hero, sections, etc. -->
  </main>
  <script src="js/components.js"></script>
  <script src="js/main.js"></script>
</body>
</html>
```

---

## 10. Responsive Breakpoints

```css
/* Mobile-first base: 320px+ */

@media (min-width: 480px) {
  /* 2-col grids unlock */
}

@media (min-width: 768px) {
  /* Nav: hamburger → full horizontal bar */
  /* Hero: 1-col → 2-col (text + illustration) */
  /* Stats: stacked → 3-col row */
  /* Service cards: 1-col → 2×3 grid */
  /* Mega menu: click → hover */
}

@media (min-width: 1024px) {
  /* Process cards: 2-col → 3-col */
  /* Blog/insights: 2-col → 4-col */
  /* FAQ: stacked → 2-col (header | list) */
  /* Hero title: text-4xl → text-5xl */
}

@media (min-width: 1280px) {
  /* Container capped at 1200px, centered */
}
```

---

## 11. `animations.css`

```css
/* Scroll reveal */
[data-reveal] { opacity: 0; transform: translateY(24px); transition: opacity 0.5s ease, transform 0.5s ease; }
[data-reveal].revealed { opacity: 1; transform: none; }

/* Staggered children */
[data-reveal-stagger] > * { opacity: 0; transform: translateY(16px); transition: opacity 0.4s ease, transform 0.4s ease; }
[data-reveal-stagger].revealed > *:nth-child(1) { transition-delay: 0ms; }
[data-reveal-stagger].revealed > *:nth-child(2) { transition-delay: 80ms; }
[data-reveal-stagger].revealed > *:nth-child(3) { transition-delay: 160ms; }
[data-reveal-stagger].revealed > *:nth-child(4) { transition-delay: 240ms; }
[data-reveal-stagger].revealed > * { opacity: 1; transform: none; }

/* Float */
@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50%       { transform: translateY(-20px) rotate(4deg); }
}

/* Marquee */
@keyframes marquee {
  from { transform: translateX(0); }
  to   { transform: translateX(-50%); }
}

/* Pulse for CTA buttons */
@keyframes pulse-ring {
  0%   { box-shadow: 0 0 0 0 rgba(255,255,255,0.4); }
  70%  { box-shadow: 0 0 0 12px rgba(255,255,255,0); }
  100% { box-shadow: 0 0 0 0 rgba(255,255,255,0); }
}
.btn-pulse { animation: pulse-ring 2s ease infinite; }
```

---

## 12. Build Order

Build in this exact order to avoid blocking dependencies:

| Step | File | Why first |
|---|---|---|
| 1 | `css/styles.css` | Every page depends on tokens & components |
| 2 | `css/animations.css` | Needed before any page loads |
| 3 | `js/components.js` | Header/footer must exist before JS runs |
| 4 | `js/main.js` | Interactivity depends on DOM from components |
| 5 | `index.html` | Most complex — establishes all visual patterns |
| 6 | `job-placement.html` | Most-used service page, template for others |
| 7 | `background-verification.html` | Same structure, quick |
| 8 | `recruitment-staffing.html` | Same structure, quick |
| 9 | `it-training.html` | Same structure, quick |
| 10 | `payroll-taxes.html` | Same structure, quick |
| 11 | `about.html` | Unique sections (team photos) |
| 12 | `contact.html` | Needs form validation |
| 13 | `refer-earn.html` | Needs tier table |
| 14 | `careers.html` | Needs job listing filter tabs |
| 15 | `insights.html` | Simplest — mostly article grid |

---

## 13. Verification Checklist

After building each page, verify:

- [ ] Header renders correctly with logo "A AIVORA JOBS" in white on blue bar
- [ ] "Book Free Call" button visible top-right
- [ ] SERVICES mega-menu opens on hover/click with all 6 services
- [ ] Hamburger replaces nav on mobile (<768px)
- [ ] Hero gradient matches deep blue (#003DA5 → #001E6C)
- [ ] Purple pill labels render on all service pages
- [ ] Accordion items expand/collapse with + icon rotation
- [ ] Comparison cards show red left / green right
- [ ] Process cards show 6 colored steps
- [ ] Partner logos marquee scrolls continuously
- [ ] Stats count-up animation triggers on scroll
- [ ] Contact form has all 5 fields + Send button
- [ ] Contact page shows: service@aivorajobs.com, +1 (212) 555-0198, Tech Plaza Suite 400, New York NY 10001
- [ ] CTA banner appears above footer on all pages
- [ ] Footer has 4 columns with correct Aivora links
- [ ] All pages pass mobile responsive test at 375px, 768px, 1024px, 1280px
- [ ] No NetBounce branding anywhere — all replaced with Aivora Jobs

---

## 14. Quick-Reference Color Usage

| Where | Color | CSS Var |
|---|---|---|
| Nav bar background | #003DA5 | `--blue-primary` |
| Hero gradient start | #1A56C4 | `--blue-mid` |
| Hero gradient end | #001E6C | (inline) |
| Service pill labels | #7C3AED | `--purple-accent` |
| Job Placement card | #7C3AED | `--purple-accent` |
| Recruitment card | #003DA5 | `--blue-primary` |
| IT Training card | #06B6D4 | `--cyan-accent` |
| Background Verification card | #10B981 | `--green-accent` |
| Payroll & Taxes card | #F59E0B | `--yellow-accent` |
| Talent Acquisition card | #EC4899 | `--pink-accent` |
| Struggle card bg | #FEF2F2 | (inline) |
| Advantage card bg | #F0FDF4 | (inline) |
| Process step 1 | #F97316 | `--orange-accent` |
| Process step 2 | #F59E0B | `--yellow-accent` |
| Process step 3 | #10B981 | `--green-accent` |
| Process step 4 | #06B6D4 | `--cyan-accent` |
| Process step 5 | #7C3AED | `--purple-accent` |
| Process step 6 | #3B82F6 | (inline) |
| Dark sections bg | #0D0D0D | `--dark` |
| Footer bg | #0D0D0D | `--dark` |
