# LKPS.COM
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lord Krishna Public School – Bakhtwarpur, Sonipat</title>
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700;900&family=Lato:wght@300;400;700&family=Playfair+Display:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
<style>
  :root {
    --gold: #D4A017;
    --gold-light: #F0C040;
    --gold-dark: #8B6914;
    --saffron: #FF6B00;
    --saffron-light: #FF9A3C;
    --deep-blue: #0A1628;
    --mid-blue: #0D2244;
    --royal-blue: #1A3A6E;
    --sky: #2563A8;
    --lotus-pink: #E87D9B;
    --lotus-light: #F5A8BE;
    --cream: #FDF6E3;
    --white: #FFFFFF;
    --text-muted: rgba(255,255,255,0.65);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Lato', sans-serif;
    background: var(--deep-blue);
    color: var(--white);
    overflow-x: hidden;
  }

  /* ── CANVAS BG ── */
  #bg-canvas {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    z-index: 0;
    pointer-events: none;
  }

  /* ── NAV ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 18px 48px;
    background: rgba(10, 22, 40, 0.88);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(212, 160, 23, 0.2);
    transition: all 0.3s ease;
  }

  .nav-logo {
    display: flex;
    align-items: center;
    gap: 14px;
    text-decoration: none;
  }

  .nav-logo .logo-icon {
    width: 48px;
    height: 48px;
    background: radial-gradient(circle, #FFD700, #D4A017);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 24px;
    box-shadow: 0 0 20px rgba(212, 160, 23, 0.5);
    animation: pulse-glow 3s ease-in-out infinite;
  }

  @keyframes pulse-glow {
    0%, 100% { box-shadow: 0 0 20px rgba(212, 160, 23, 0.5); }
    50% { box-shadow: 0 0 40px rgba(212, 160, 23, 0.9), 0 0 60px rgba(255, 107, 0, 0.4); }
  }

  .nav-logo-text { line-height: 1.1; }
  .nav-logo-text h1 {
    font-family: 'Cinzel', serif;
    font-size: 14px;
    font-weight: 700;
    color: var(--gold-light);
    letter-spacing: 0.05em;
  }
  .nav-logo-text p {
    font-size: 10px;
    color: var(--text-muted);
    letter-spacing: 0.15em;
    text-transform: uppercase;
  }

  .nav-links {
    display: flex;
    gap: 36px;
    list-style: none;
  }

  .nav-links a {
    font-family: 'Lato', sans-serif;
    font-size: 13px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: rgba(255,255,255,0.8);
    text-decoration: none;
    position: relative;
    padding-bottom: 4px;
    transition: color 0.3s;
  }

  .nav-links a::after {
    content: '';
    position: absolute;
    bottom: 0; left: 0;
    width: 0; height: 1px;
    background: var(--gold-light);
    transition: width 0.3s ease;
  }

  .nav-links a:hover { color: var(--gold-light); }
  .nav-links a:hover::after { width: 100%; }

  .nav-cta {
    background: linear-gradient(135deg, var(--saffron), var(--gold));
    color: white !important;
    padding: 10px 24px !important;
    border-radius: 4px;
    font-weight: 700 !important;
  }
  .nav-cta::after { display: none !important; }
  .nav-cta:hover { transform: translateY(-1px); box-shadow: 0 4px 20px rgba(255,107,0,0.5); }

  /* ── HERO ── */
  .hero {
    position: relative;
    z-index: 1;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 120px 24px 80px;
    overflow: hidden;
  }

  .hero-particles {
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    pointer-events: none;
  }

  .particle {
    position: absolute;
    border-radius: 50%;
    animation: float-particle linear infinite;
  }

  @keyframes float-particle {
    0% { transform: translateY(100vh) rotate(0deg); opacity: 0; }
    10% { opacity: 1; }
    90% { opacity: 1; }
    100% { transform: translateY(-10vh) rotate(720deg); opacity: 0; }
  }

  .hero-content {
    position: relative;
    z-index: 2;
    max-width: 900px;
  }

  .hero-badge {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    background: rgba(212, 160, 23, 0.12);
    border: 1px solid rgba(212, 160, 23, 0.4);
    border-radius: 100px;
    padding: 8px 24px;
    font-size: 12px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold-light);
    margin-bottom: 32px;
    animation: fade-up 1s ease 0.2s both;
  }

  .hero-badge .dot {
    width: 6px; height: 6px;
    background: var(--saffron);
    border-radius: 50%;
    animation: blink 1.5s ease-in-out infinite;
  }

  @keyframes blink {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.2; }
  }

  .hero-title {
    font-family: 'Cinzel', serif;
    font-size: clamp(32px, 6vw, 72px);
    font-weight: 900;
    line-height: 1.05;
    margin-bottom: 16px;
    animation: fade-up 1s ease 0.4s both;
  }

  .hero-title .line1 {
    display: block;
    color: var(--white);
    text-shadow: 0 0 40px rgba(212,160,23,0.3);
  }

  .hero-title .line2 {
    display: block;
    background: linear-gradient(135deg, var(--gold-light), var(--saffron-light), var(--gold));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    animation: shimmer 4s ease infinite;
    background-size: 200% auto;
  }

  @keyframes shimmer {
    0% { background-position: 0% center; }
    50% { background-position: 100% center; }
    100% { background-position: 0% center; }
  }

  .hero-title .line3 {
    display: block;
    color: rgba(255,255,255,0.9);
  }

  .hero-location {
    font-size: 14px;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-bottom: 40px;
    animation: fade-up 1s ease 0.6s both;
  }

  .hero-location span {
    color: var(--saffron-light);
  }

  .hero-motto {
    font-family: 'Playfair Display', serif;
    font-style: italic;
    font-size: clamp(16px, 2.5vw, 22px);
    color: rgba(255,255,255,0.75);
    margin-bottom: 52px;
    animation: fade-up 1s ease 0.8s both;
    line-height: 1.6;
  }

  .hero-motto strong {
    color: var(--gold-light);
    font-style: normal;
  }

  .hero-cta-group {
    display: flex;
    gap: 20px;
    justify-content: center;
    flex-wrap: wrap;
    animation: fade-up 1s ease 1s both;
  }

  .btn-primary {
    padding: 16px 40px;
    background: linear-gradient(135deg, var(--saffron), #FF3D00);
    color: white;
    font-family: 'Cinzel', serif;
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    text-decoration: none;
    display: inline-block;
    transition: all 0.3s ease;
    box-shadow: 0 0 0 rgba(255,107,0,0);
    position: relative;
    overflow: hidden;
  }

  .btn-primary::before {
    content: '';
    position: absolute;
    top: 50%; left: 50%;
    width: 0; height: 0;
    background: rgba(255,255,255,0.15);
    border-radius: 50%;
    transform: translate(-50%, -50%);
    transition: width 0.5s ease, height 0.5s ease;
  }

  .btn-primary:hover::before { width: 300px; height: 300px; }
  .btn-primary:hover {
    transform: translateY(-3px);
    box-shadow: 0 10px 40px rgba(255,107,0,0.5);
  }

  .btn-secondary {
    padding: 16px 40px;
    background: transparent;
    color: var(--gold-light);
    font-family: 'Cinzel', serif;
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    border: 1px solid rgba(212,160,23,0.5);
    border-radius: 4px;
    cursor: pointer;
    text-decoration: none;
    display: inline-block;
    transition: all 0.3s ease;
  }

  .btn-secondary:hover {
    background: rgba(212,160,23,0.12);
    border-color: var(--gold-light);
    transform: translateY(-3px);
    box-shadow: 0 10px 30px rgba(212,160,23,0.2);
  }

  /* scroll indicator */
  .scroll-indicator {
    position: absolute;
    bottom: 40px;
    left: 50%;
    transform: translateX(-50%);
    animation: bounce 2s ease-in-out infinite;
    cursor: pointer;
  }

  .scroll-indicator span {
    display: block;
    width: 24px;
    height: 24px;
    border-right: 2px solid rgba(212,160,23,0.6);
    border-bottom: 2px solid rgba(212,160,23,0.6);
    transform: rotate(45deg);
    margin: -8px auto;
  }

  .scroll-indicator span:nth-child(2) { opacity: 0.6; }
  .scroll-indicator span:nth-child(3) { opacity: 0.3; }

  @keyframes bounce {
    0%, 100% { transform: translateX(-50%) translateY(0); }
    50% { transform: translateX(-50%) translateY(10px); }
  }

  /* ── SHARED SECTION STYLES ── */
  section {
    position: relative;
    z-index: 1;
    padding: 100px 48px;
  }

  .section-header {
    text-align: center;
    margin-bottom: 72px;
  }

  .section-tag {
    display: inline-block;
    font-size: 11px;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--saffron-light);
    margin-bottom: 16px;
  }

  .section-title {
    font-family: 'Cinzel', serif;
    font-size: clamp(26px, 4vw, 46px);
    font-weight: 700;
    line-height: 1.15;
    color: var(--white);
    margin-bottom: 20px;
  }

  .section-title span {
    background: linear-gradient(135deg, var(--gold-light), var(--saffron));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .section-divider {
    width: 60px;
    height: 2px;
    background: linear-gradient(to right, var(--saffron), var(--gold-light));
    margin: 0 auto 24px;
    border-radius: 2px;
  }

  .section-subtitle {
    font-size: 16px;
    color: var(--text-muted);
    max-width: 600px;
    margin: 0 auto;
    line-height: 1.8;
  }

  /* ── STATS STRIP ── */
  .stats-strip {
    background: rgba(212, 160, 23, 0.08);
    border-top: 1px solid rgba(212,160,23,0.15);
    border-bottom: 1px solid rgba(212,160,23,0.15);
    padding: 48px;
  }

  .stats-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 0;
    max-width: 1000px;
    margin: 0 auto;
  }

  .stat-item {
    text-align: center;
    padding: 24px;
    border-right: 1px solid rgba(255,255,255,0.08);
    opacity: 0;
    transform: translateY(20px);
    transition: all 0.6s ease;
  }

  .stat-item:last-child { border-right: none; }
  .stat-item.visible { opacity: 1; transform: translateY(0); }

  .stat-number {
    font-family: 'Cinzel', serif;
    font-size: 48px;
    font-weight: 900;
    background: linear-gradient(135deg, var(--gold-light), var(--saffron));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    line-height: 1;
    margin-bottom: 8px;
  }

  .stat-label {
    font-size: 12px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--text-muted);
  }

  /* ── ABOUT ── */
  .about-section {
    background: linear-gradient(135deg, rgba(10,22,40,0.95), rgba(13,34,68,0.95));
  }

  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    align-items: center;
    max-width: 1100px;
    margin: 0 auto;
  }

  .about-3d-box {
    perspective: 800px;
  }

  .about-card-3d {
    background: linear-gradient(135deg, rgba(26,58,110,0.7), rgba(13,34,68,0.9));
    border: 1px solid rgba(212,160,23,0.25);
    border-radius: 16px;
    padding: 48px;
    transform-style: preserve-3d;
    transform: rotateY(-8deg) rotateX(4deg);
    transition: transform 0.5s ease;
    box-shadow: 20px 20px 60px rgba(0,0,0,0.4), -4px -4px 20px rgba(212,160,23,0.1);
    position: relative;
    overflow: hidden;
  }

  .about-card-3d::before {
    content: '';
    position: absolute;
    top: -50%; left: -50%;
    width: 200%; height: 200%;
    background: conic-gradient(from 0deg, transparent, rgba(212,160,23,0.05), transparent);
    animation: spin 10s linear infinite;
  }

  @keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
  }

  .about-card-3d:hover {
    transform: rotateY(0deg) rotateX(0deg);
  }

  .about-icon-large {
    font-size: 64px;
    margin-bottom: 24px;
    display: block;
    text-align: center;
    filter: drop-shadow(0 0 20px rgba(212,160,23,0.5));
    animation: float 4s ease-in-out infinite;
  }

  @keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-12px); }
  }

  .about-content h2 {
    font-family: 'Cinzel', serif;
    font-size: 36px;
    font-weight: 700;
    margin-bottom: 24px;
    color: var(--white);
    line-height: 1.2;
  }

  .about-content h2 span {
    background: linear-gradient(135deg, var(--gold-light), var(--saffron));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .about-content p {
    color: var(--text-muted);
    line-height: 1.9;
    margin-bottom: 20px;
    font-size: 15px;
  }

  .about-features {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-top: 32px;
  }

  .feature-item {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 13px;
    color: rgba(255,255,255,0.8);
  }

  .feature-item .dot {
    width: 6px; height: 6px;
    background: var(--gold-light);
    border-radius: 50%;
    flex-shrink: 0;
  }

  /* ── ACADEMICS ── */
  .academics-section {
    background: rgba(5, 12, 25, 0.9);
  }

  .programs-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 28px;
    max-width: 1100px;
    margin: 0 auto;
  }

  .program-card {
    background: linear-gradient(135deg, rgba(26,58,110,0.4), rgba(10,22,40,0.8));
    border: 1px solid rgba(212,160,23,0.15);
    border-radius: 16px;
    padding: 40px 32px;
    text-align: center;
    cursor: pointer;
    transition: all 0.4s ease;
    position: relative;
    overflow: hidden;
    opacity: 0;
    transform: translateY(30px);
  }

  .program-card.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .program-card::before {
    content: '';
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 3px;
    background: linear-gradient(to right, var(--saffron), var(--gold-light));
    transform: scaleX(0);
    transition: transform 0.4s ease;
  }

  .program-card:hover {
    transform: translateY(-8px) scale(1.02);
    border-color: rgba(212,160,23,0.4);
    box-shadow: 0 24px 60px rgba(0,0,0,0.4), 0 0 40px rgba(212,160,23,0.1);
  }

  .program-card:hover::before { transform: scaleX(1); }

  .program-emoji {
    font-size: 48px;
    margin-bottom: 20px;
    display: block;
    filter: drop-shadow(0 4px 12px rgba(212,160,23,0.3));
  }

  .program-title {
    font-family: 'Cinzel', serif;
    font-size: 18px;
    font-weight: 700;
    color: var(--gold-light);
    margin-bottom: 12px;
  }

  .program-desc {
    font-size: 13px;
    color: var(--text-muted);
    line-height: 1.7;
    margin-bottom: 20px;
  }

  .program-tag {
    display: inline-block;
    background: rgba(212,160,23,0.12);
    border: 1px solid rgba(212,160,23,0.3);
    color: var(--gold-light);
    font-size: 11px;
    letter-spacing: 0.15em;
    padding: 5px 14px;
    border-radius: 100px;
  }

  /* ── FACILITIES ── */
  .facilities-section {
    background: linear-gradient(180deg, rgba(5,12,25,0.9), rgba(10,22,40,0.95));
  }

  .facilities-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
    max-width: 1100px;
    margin: 0 auto;
  }

  .facility-card {
    background: rgba(26,58,110,0.25);
    border: 1px solid rgba(255,255,255,0.06);
    border-radius: 12px;
    padding: 32px 20px;
    text-align: center;
    transition: all 0.35s ease;
    cursor: pointer;
  }

  .facility-card:hover {
    background: rgba(26,58,110,0.5);
    border-color: rgba(212,160,23,0.3);
    transform: translateY(-6px);
    box-shadow: 0 16px 40px rgba(0,0,0,0.3);
  }

  .facility-icon {
    font-size: 36px;
    margin-bottom: 14px;
    display: block;
  }

  .facility-name {
    font-family: 'Cinzel', serif;
    font-size: 13px;
    font-weight: 600;
    color: var(--white);
    letter-spacing: 0.05em;
  }

  /* ── TESTIMONIALS ── */
  .testimonials-section {
    background: linear-gradient(135deg, rgba(10,22,40,0.98), rgba(5,12,25,0.98));
    overflow: hidden;
  }

  .testimonials-track {
    display: flex;
    gap: 28px;
    animation: slide-track 30s linear infinite;
    width: max-content;
  }

  .testimonials-track:hover { animation-play-state: paused; }

  @keyframes slide-track {
    0% { transform: translateX(0); }
    100% { transform: translateX(-50%); }
  }

  .testimonial-card {
    background: rgba(26,58,110,0.35);
    border: 1px solid rgba(212,160,23,0.15);
    border-radius: 16px;
    padding: 36px 32px;
    width: 340px;
    flex-shrink: 0;
  }

  .testimonial-quote {
    font-size: 32px;
    color: var(--gold-light);
    line-height: 1;
    margin-bottom: 16px;
    font-family: 'Cinzel', serif;
    opacity: 0.6;
  }

  .testimonial-text {
    font-size: 14px;
    color: var(--text-muted);
    line-height: 1.8;
    margin-bottom: 24px;
    font-style: italic;
  }

  .testimonial-author {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .author-avatar {
    width: 42px;
    height: 42px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 16px;
    font-weight: 700;
    font-family: 'Cinzel', serif;
    background: linear-gradient(135deg, var(--royal-blue), var(--sky));
    border: 2px solid rgba(212,160,23,0.4);
    color: var(--gold-light);
    flex-shrink: 0;
  }

  .author-info p { font-size: 14px; font-weight: 700; color: var(--white); }
  .author-info span { font-size: 12px; color: var(--text-muted); }

  .stars { color: var(--gold-light); font-size: 13px; margin-bottom: 14px; }

  /* ── GALLERY ── */
  .gallery-section {
    background: rgba(5, 12, 25, 0.95);
  }

  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: 200px 200px;
    gap: 16px;
    max-width: 1100px;
    margin: 0 auto;
  }

  .gallery-item {
    border-radius: 12px;
    overflow: hidden;
    position: relative;
    cursor: pointer;
    transition: transform 0.4s ease;
  }

  .gallery-item:first-child {
    grid-row: 1 / 3;
  }

  .gallery-item:hover { transform: scale(1.03); z-index: 2; }

  .gallery-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    gap: 12px;
    font-size: 36px;
    transition: all 0.3s;
  }

  .gallery-item:nth-child(1) .gallery-placeholder { background: linear-gradient(135deg, #1a3a6e, #0a5c8a); }
  .gallery-item:nth-child(2) .gallery-placeholder { background: linear-gradient(135deg, #3d1a6e, #6e1a3d); }
  .gallery-item:nth-child(3) .gallery-placeholder { background: linear-gradient(135deg, #1a5c1a, #2d8c00); }
  .gallery-item:nth-child(4) .gallery-placeholder { background: linear-gradient(135deg, #6e3d00, #8c5c00); }
  .gallery-item:nth-child(5) .gallery-placeholder { background: linear-gradient(135deg, #1a1a6e, #003d8c); }

  .gallery-label {
    font-size: 13px;
    color: rgba(255,255,255,0.7);
    font-family: 'Lato', sans-serif;
    letter-spacing: 0.1em;
  }

  /* ── CONTACT ── */
  .contact-section {
    background: linear-gradient(180deg, rgba(10,22,40,0.97), rgba(5,12,25,1));
  }

  .contact-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    max-width: 1000px;
    margin: 0 auto;
  }

  .contact-info h3 {
    font-family: 'Cinzel', serif;
    font-size: 24px;
    color: var(--gold-light);
    margin-bottom: 32px;
  }

  .contact-item {
    display: flex;
    gap: 16px;
    margin-bottom: 24px;
    align-items: flex-start;
  }

  .contact-icon {
    font-size: 20px;
    width: 44px; height: 44px;
    background: rgba(212,160,23,0.1);
    border: 1px solid rgba(212,160,23,0.2);
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  .contact-detail p { font-size: 11px; text-transform: uppercase; letter-spacing: 0.15em; color: var(--saffron-light); margin-bottom: 4px; }
  .contact-detail span { font-size: 14px; color: rgba(255,255,255,0.85); line-height: 1.5; }

  .contact-form-wrap {
    background: rgba(26,58,110,0.25);
    border: 1px solid rgba(212,160,23,0.15);
    border-radius: 16px;
    padding: 40px;
  }

  .contact-form-wrap h3 {
    font-family: 'Cinzel', serif;
    font-size: 20px;
    color: var(--white);
    margin-bottom: 28px;
  }

  .form-group {
    margin-bottom: 20px;
  }

  .form-group label {
    display: block;
    font-size: 11px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-bottom: 8px;
  }

  .form-group input,
  .form-group select,
  .form-group textarea {
    width: 100%;
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 8px;
    padding: 12px 16px;
    color: var(--white);
    font-family: 'Lato', sans-serif;
    font-size: 14px;
    transition: border-color 0.3s, background 0.3s;
    outline: none;
    resize: none;
  }

  .form-group input:focus,
  .form-group select:focus,
  .form-group textarea:focus {
    border-color: rgba(212,160,23,0.5);
    background: rgba(212,160,23,0.05);
  }

  .form-group select option { background: var(--mid-blue); }

  .form-submit {
    width: 100%;
    padding: 14px;
    background: linear-gradient(135deg, var(--saffron), var(--gold));
    color: white;
    font-family: 'Cinzel', serif;
    font-size: 14px;
    font-weight: 700;
    letter-spacing: 0.1em;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.3s ease;
  }

  .form-submit:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 30px rgba(255,107,0,0.4);
  }

  /* ── FOOTER ── */
  footer {
    position: relative;
    z-index: 1;
    background: rgba(3, 7, 15, 1);
    border-top: 1px solid rgba(212,160,23,0.15);
    padding: 48px;
    text-align: center;
  }

  .footer-logo {
    font-family: 'Cinzel', serif;
    font-size: 22px;
    font-weight: 900;
    color: var(--gold-light);
    margin-bottom: 16px;
    letter-spacing: 0.05em;
  }

  .footer-sub {
    font-size: 12px;
    color: var(--text-muted);
    letter-spacing: 0.2em;
    text-transform: uppercase;
    margin-bottom: 32px;
  }

  .footer-links {
    display: flex;
    gap: 32px;
    justify-content: center;
    margin-bottom: 32px;
    flex-wrap: wrap;
  }

  .footer-links a {
    font-size: 12px;
    color: var(--text-muted);
    text-decoration: none;
    letter-spacing: 0.1em;
    transition: color 0.3s;
  }

  .footer-links a:hover { color: var(--gold-light); }

  .footer-bottom {
    font-size: 12px;
    color: rgba(255,255,255,0.25);
    border-top: 1px solid rgba(255,255,255,0.05);
    padding-top: 24px;
    margin-top: 16px;
  }

  /* ── ANIMATIONS ── */
  @keyframes fade-up {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* ── 3D KRISHNA SYMBOL ── */
  .krishna-symbol {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    pointer-events: none;
    z-index: 0;
    opacity: 0.03;
  }

  .krishna-symbol svg {
    width: 600px;
    height: 600px;
    animation: slow-spin 60s linear infinite;
  }

  @keyframes slow-spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
  }

  /* Mandala behind hero */
  .mandala-bg {
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    width: 700px; height: 700px;
    pointer-events: none;
    opacity: 0.06;
    animation: slow-spin 80s linear infinite;
  }

  /* Lotus decoration */
  .lotus-ring {
    position: absolute;
    bottom: -120px;
    right: -120px;
    width: 400px;
    height: 400px;
    opacity: 0.07;
    animation: slow-spin 50s linear infinite reverse;
  }

  /* Responsive */
  @media (max-width: 900px) {
    nav { padding: 16px 24px; }
    .nav-links { display: none; }
    section { padding: 72px 24px; }
    .about-grid, .contact-grid { grid-template-columns: 1fr; gap: 40px; }
    .stats-grid { grid-template-columns: repeat(2, 1fr); }
    .programs-grid { grid-template-columns: repeat(2, 1fr); }
    .facilities-grid { grid-template-columns: repeat(2, 1fr); }
    .gallery-grid { grid-template-columns: 1fr 1fr; }
    .gallery-item:first-child { grid-row: auto; }
  }
</style>
</head>
<body>

<!-- ANIMATED CANVAS BACKGROUND -->
<canvas id="bg-canvas"></canvas>

<!-- NAV -->
<nav id="navbar">
  <a href="#" class="nav-logo">
    <img src="data:image/jpeg;base64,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" alt="Lord Krishna Public School Logo" style="width:48px;height:48px;object-fit:contain;border-radius:50%;box-shadow:0 0 20px rgba(212,160,23,0.5);animation:pulse-glow 3s ease-in-out infinite;">
    <div class="nav-logo-text">
      <h1>Lord Krishna Public School</h1>
      <p>Bakhtwarpur · Sonipat · Haryana</p>
    </div>
  </a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#academics">Academics</a></li>
    <li><a href="#facilities">Facilities</a></li>
    <li><a href="#gallery">Gallery</a></li>
    <li><a href="#contact" class="nav-cta">Admissions</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero" id="home">

  <!-- Mandala background -->
  <svg class="mandala-bg" viewBox="0 0 500 500" fill="none" xmlns="http://www.w3.org/2000/svg">
    <g stroke="gold" stroke-width="0.5">
      <circle cx="250" cy="250" r="240"/>
      <circle cx="250" cy="250" r="200"/>
      <circle cx="250" cy="250" r="160"/>
      <circle cx="250" cy="250" r="120"/>
      <circle cx="250" cy="250" r="80"/>
      <circle cx="250" cy="250" r="40"/>
      <!-- petals -->
      <ellipse cx="250" cy="130" rx="20" ry="50"/>
      <ellipse cx="250" cy="130" rx="20" ry="50" transform="rotate(30 250 250)"/>
      <ellipse cx="250" cy="130" rx="20" ry="50" transform="rotate(60 250 250)"/>
      <ellipse cx="250" cy="130" rx="20" ry="50" transform="rotate(90 250 250)"/>
      <ellipse cx="250" cy="130" rx="20" ry="50" transform="rotate(120 250 250)"/>
      <ellipse cx="250" cy="130" rx="20" ry="50" transform="rotate(150 250 250)"/>
      <ellipse cx="250" cy="130" rx="20" ry="50" transform="rotate(180 250 250)"/>
      <ellipse cx="250" cy="130" rx="20" ry="50" transform="rotate(210 250 250)"/>
      <ellipse cx="250" cy="130" rx="20" ry="50" transform="rotate(240 250 250)"/>
      <ellipse cx="250" cy="130" rx="20" ry="50" transform="rotate(270 250 250)"/>
      <ellipse cx="250" cy="130" rx="20" ry="50" transform="rotate(300 250 250)"/>
      <ellipse cx="250" cy="130" rx="20" ry="50" transform="rotate(330 250 250)"/>
      <!-- outer petals -->
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(0 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(22.5 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(45 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(67.5 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(90 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(112.5 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(135 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(157.5 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(180 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(202.5 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(225 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(247.5 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(270 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(292.5 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(315 250 250)"/>
      <ellipse cx="250" cy="80" rx="14" ry="35" transform="rotate(337.5 250 250)"/>
    </g>
  </svg>

  <!-- Floating particles -->
  <div class="hero-particles" id="particles-container"></div>

  <div class="hero-content">
    <div class="hero-badge">
      <span class="dot"></span>
      Estd. · Excellence in Education · Haryana
    </div>

    <h1 class="hero-title">
      <span class="line1">Lord Krishna</span>
      <span class="line2">Public School</span>
      <span class="line3">Bakhtwarpur</span>
    </h1>

    <p class="hero-location">
      <span>★</span> &nbsp; Bakhtwarpur, Sonipat, Haryana &nbsp; <span>★</span>
    </p>

    <p class="hero-motto">
      <strong>"ज्ञानेन तु तद् अज्ञानं येषाम् नाशितम् आत्मनः"</strong><br>
      Knowledge illuminates the soul and dispels all darkness
    </p>

    <div class="hero-cta-group">
      <a href="#contact" class="btn-primary">Apply for Admissions</a>
      <a href="#about" class="btn-secondary">Discover More</a>
    </div>
  </div>

  <div class="scroll-indicator" onclick="document.querySelector('#stats').scrollIntoView({behavior:'smooth'})">
    <span></span><span></span><span></span>
  </div>
</section>

<!-- STATS -->
<div class="stats-strip" id="stats">
  <div class="stats-grid">
    <div class="stat-item">
      <div class="stat-number" data-target="15">0</div>
      <div class="stat-label">Years of Excellence</div>
    </div>
    <div class="stat-item">
      <div class="stat-number" data-target="1200">0</div>
      <div class="stat-label">Students Enrolled</div>
    </div>
    <div class="stat-item">
      <div class="stat-number" data-target="60">0</div>
      <div class="stat-label">Expert Faculty</div>
    </div>
    <div class="stat-item">
      <div class="stat-number" data-target="98">0</div>
      <div class="stat-label">% Pass Rate</div>
    </div>
  </div>
</div>

<!-- ABOUT -->
<section class="about-section" id="about">
  <div class="about-grid">
    <div class="about-3d-box">
      <div class="about-card-3d" id="about3d">
        <span class="about-icon-large">🏫</span>
        <div style="text-align:center; position: relative; z-index: 1;">
          <p style="font-family:'Cinzel',serif; font-size:20px; color: var(--gold-light); margin-bottom: 16px; font-weight:700;">Our School</p>
          <p style="font-size: 13px; color: var(--text-muted); line-height: 1.8; margin-bottom: 20px;">A nurturing environment where ancient Indian wisdom meets modern education, fostering holistic development of every child.</p>
          <div style="display: flex; justify-content: center; gap: 32px; margin-top: 24px;">
            <div style="text-align:center;">
              <div style="font-family:'Cinzel',serif; font-size: 28px; font-weight:900; color:var(--gold-light);">I–X</div>
              <div style="font-size: 11px; color: var(--text-muted); letter-spacing: 0.1em;">Classes</div>
            </div>
            <div style="width: 1px; background: rgba(255,255,255,0.1);"></div>
            <div style="text-align:center;">
              <div style="font-family:'Cinzel',serif; font-size: 28px; font-weight:900; color:var(--saffron-light);">CBSE</div>
              <div style="font-size: 11px; color: var(--text-muted); letter-spacing: 0.1em;">Affiliated</div>
            </div>
            <div style="width: 1px; background: rgba(255,255,255,0.1);"></div>
            <div style="text-align:center;">
              <div style="font-family:'Cinzel',serif; font-size: 28px; font-weight:900; color:var(--lotus-light);">A+</div>
              <div style="font-size: 11px; color: var(--text-muted); letter-spacing: 0.1em;">Grade</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="about-content">
      <h2>Rooted in <span>Values</span>,<br>Driven by <span>Vision</span></h2>
      <p>Lord Krishna Public School, Bakhtwarpur stands as a beacon of holistic education in the heart of Sonipat district. We believe that true education shapes character, builds confidence, and prepares students to face the world with wisdom and integrity.</p>
      <p>Our institution is dedicated to combining the time-honoured values of our rich Indian heritage with the rigours of modern academic excellence — nurturing tomorrow's leaders today.</p>
      <div class="about-features">
        <div class="feature-item"><span class="dot"></span> CBSE Curriculum</div>
        <div class="feature-item"><span class="dot"></span> Smart Classrooms</div>
        <div class="feature-item"><span class="dot"></span> Cultural Programs</div>
        <div class="feature-item"><span class="dot"></span> Sports Complex</div>
        <div class="feature-item"><span class="dot"></span> Science Labs</div>
        <div class="feature-item"><span class="dot"></span> Computer Lab</div>
        <div class="feature-item"><span class="dot"></span> Library</div>
        <div class="feature-item"><span class="dot"></span> Safe Transport</div>
      </div>
    </div>
  </div>
</section>

<!-- ACADEMICS -->
<section class="academics-section" id="academics">
  <div class="section-header">
    <div class="section-tag">Academic Programs</div>
    <h2 class="section-title">Shaping <span>Bright Futures</span></h2>
    <div class="section-divider"></div>
    <p class="section-subtitle">Our CBSE-aligned curriculum provides a strong foundation from primary through secondary school, blending academics, arts, and life skills.</p>
  </div>

  <div class="programs-grid">
    <div class="program-card">
      <span class="program-emoji">🌱</span>
      <div class="program-title">Pre-Primary</div>
      <div class="program-desc">Nursery, KG & LKG — Play-based learning with phonics, numeracy, and creative arts to spark curiosity from day one.</div>
      <span class="program-tag">Age 3–5</span>
    </div>
    <div class="program-card">
      <span class="program-emoji">📚</span>
      <div class="program-title">Primary School</div>
      <div class="program-desc">Classes I–V — Activity-based education building core skills in language, math, science, and social studies.</div>
      <span class="program-tag">Class I – V</span>
    </div>
    <div class="program-card">
      <span class="program-emoji">🔬</span>
      <div class="program-title">Middle School</div>
      <div class="program-desc">Classes VI–VIII — Deeper subject exploration, critical thinking, lab work, and personality development programs.</div>
      <span class="program-tag">Class VI – VIII</span>
    </div>
    <div class="program-card">
      <span class="program-emoji">🏆</span>
      <div class="program-title">Secondary</div>
      <div class="program-desc">Classes IX–X (CBSE) — Board examination preparation with rigorous academics and comprehensive student support.</div>
      <span class="program-tag">Class IX – X</span>
    </div>
    <div class="program-card">
      <span class="program-emoji">🎨</span>
      <div class="program-title">Arts & Culture</div>
      <div class="program-desc">Classical dance, music, painting, yoga, and Sanskrit to connect students with our vibrant cultural heritage.</div>
      <span class="program-tag">Co-Curricular</span>
    </div>
    <div class="program-card">
      <span class="program-emoji">⚽</span>
      <div class="program-title">Sports Academy</div>
      <div class="program-desc">Cricket, football, kabaddi, athletics and indoor games developing teamwork, discipline, and physical fitness.</div>
      <span class="program-tag">Sports & Fitness</span>
    </div>
  </div>
</section>

<!-- FACILITIES -->
<section class="facilities-section" id="facilities">
  <div class="section-header">
    <div class="section-tag">Infrastructure</div>
    <h2 class="section-title">World-Class <span>Facilities</span></h2>
    <div class="section-divider"></div>
    <p class="section-subtitle">Modern infrastructure designed to inspire learning, encourage exploration, and ensure the safety and well-being of every student.</p>
  </div>

  <div class="facilities-grid">
    <div class="facility-card">
      <span class="facility-icon">🖥️</span>
      <div class="facility-name">Smart Classrooms</div>
    </div>
    <div class="facility-card">
      <span class="facility-icon">🔭</span>
      <div class="facility-name">Science Labs</div>
    </div>
    <div class="facility-card">
      <span class="facility-icon">💻</span>
      <div class="facility-name">Computer Lab</div>
    </div>
    <div class="facility-card">
      <span class="facility-icon">📖</span>
      <div class="facility-name">Library</div>
    </div>
    <div class="facility-card">
      <span class="facility-icon">🏟️</span>
      <div class="facility-name">Sports Ground</div>
    </div>
    <div class="facility-card">
      <span class="facility-icon">🎭</span>
      <div class="facility-name">Auditorium</div>
    </div>
    <div class="facility-card">
      <span class="facility-icon">🚌</span>
      <div class="facility-name">Safe Transport</div>
    </div>
    <div class="facility-card">
      <span class="facility-icon">🍱</span>
      <div class="facility-name">Canteen</div>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<section class="testimonials-section" id="testimonials">
  <div class="section-header">
    <div class="section-tag">Parents & Alumni</div>
    <h2 class="section-title">Voices of <span>Our Community</span></h2>
    <div class="section-divider"></div>
  </div>

  <div style="overflow: hidden; width: 100%;">
    <div class="testimonials-track" id="testimonials-track">
      <!-- Rendered by JS -->
    </div>
  </div>
</section>

<!-- GALLERY -->
<section class="gallery-section" id="gallery">
  <div class="section-header">
    <div class="section-tag">Campus Life</div>
    <h2 class="section-title">Life at <span>LKPS</span></h2>
    <div class="section-divider"></div>
  </div>

  <div class="gallery-grid">
    <div class="gallery-item">
      <div class="gallery-placeholder">
        <span>🏫</span>
        <span class="gallery-label">School Campus</span>
      </div>
    </div>
    <div class="gallery-item">
      <div class="gallery-placeholder">
        <span>🔬</span>
        <span class="gallery-label">Science Lab</span>
      </div>
    </div>
    <div class="gallery-item">
      <div class="gallery-placeholder">
        <span>🎨</span>
        <span class="gallery-label">Art & Culture</span>
      </div>
    </div>
    <div class="gallery-item">
      <div class="gallery-placeholder">
        <span>⚽</span>
        <span class="gallery-label">Sports Events</span>
      </div>
    </div>
    <div class="gallery-item">
      <div class="gallery-placeholder">
        <span>🏆</span>
        <span class="gallery-label">Annual Day</span>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="contact-section" id="contact">
  <div class="section-header">
    <div class="section-tag">Get in Touch</div>
    <h2 class="section-title">Begin Your <span>Journey</span></h2>
    <div class="section-divider"></div>
    <p class="section-subtitle">Take the first step toward your child's bright future. Enquire about admissions today.</p>
  </div>

  <div class="contact-grid">
    <div class="contact-info">
      <h3>Contact Us</h3>

      <div class="contact-item">
        <div class="contact-icon">📍</div>
        <div class="contact-detail">
          <p>Address</p>
          <span>Lord Krishna Public School<br>Bakhtwarpur, Sonipat<br>Haryana – 131001</span>
        </div>
      </div>

      <div class="contact-item">
        <div class="contact-icon">📞</div>
        <div class="contact-detail">
          <p>Phone</p>
          <span>+91 90500 05030<br>+91 94660 35909</span>
        </div>
      </div>

      <div class="contact-item">
        <div class="contact-icon">📧</div>
        <div class="contact-detail">
          <p>Email</p>
          <span>info@lkpsbakhtwarpur.edu.in<br>admissions@lkpsbakhtwarpur.edu.in</span>
        </div>
      </div>

      <div class="contact-item">
        <div class="contact-icon">⏰</div>
        <div class="contact-detail">
          <p>School Hours</p>
          <span>Monday – Saturday<br>8:00 AM – 2:30 PM</span>
        </div>
      </div>

      <div style="margin-top: 36px; padding: 24px; background: rgba(212,160,23,0.08); border: 1px solid rgba(212,160,23,0.2); border-radius: 12px;">
        <p style="font-family:'Cinzel',serif; font-size: 15px; color: var(--gold-light); margin-bottom: 10px;">Admissions Open 2025–26</p>
        <p style="font-size: 13px; color: var(--text-muted); line-height: 1.7;">Seats are limited. Apply early to secure your child's place in one of Sonipat's most trusted institutions.</p>
      </div>
    </div>

    <div class="contact-form-wrap">
      <h3>Admission Enquiry</h3>
      <div class="form-group">
        <label>Parent / Guardian Name</label>
        <input type="text" placeholder="Enter your full name">
      </div>
      <div class="form-group">
        <label>Student Name</label>
        <input type="text" placeholder="Student's full name">
      </div>
      <div class="form-group">
        <label>Mobile Number</label>
        <input type="tel" placeholder="+91 XXXXX XXXXX">
      </div>
      <div class="form-group">
        <label>Class Seeking Admission In</label>
        <select>
          <option value="">Select Class</option>
          <option>Nursery / LKG / UKG</option>
          <option>Class I</option>
          <option>Class II</option>
          <option>Class III</option>
          <option>Class IV</option>
          <option>Class V</option>
          <option>Class VI</option>
          <option>Class VII</option>
          <option>Class VIII</option>
          <option>Class IX</option>
          <option>Class X</option>
        </select>
      </div>
      <div class="form-group">
        <label>Message (Optional)</label>
        <textarea rows="3" placeholder="Any questions or special requirements..."></textarea>
      </div>
      <button class="form-submit" onclick="handleSubmit(this)">Submit Enquiry ✦</button>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo" style="display:flex;align-items:center;justify-content:center;gap:12px;"><img src="data:image/jpeg;base64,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" alt="LKPS Logo" style="width:44px;height:44px;object-fit:contain;border-radius:50%;"> Lord Krishna Public School</div>
  <div class="footer-sub">Bakhtwarpur · Sonipat · Haryana · India</div>
  <div class="footer-links">
    <a href="#home">Home</a>
    <a href="#about">About Us</a>
    <a href="#academics">Academics</a>
    <a href="#facilities">Facilities</a>
    <a href="#gallery">Gallery</a>
    <a href="#contact">Contact</a>
  </div>
  <div class="footer-bottom">
    © 2025 Lord Krishna Public School, Bakhtwarpur, Sonipat. All Rights Reserved.<br>
    <span style="color:rgba(212,160,23,0.4); font-family:'Cinzel',serif; font-size: 13px; display:block; margin-top: 8px;">
      "यत्र विद्या तत्र देवाः" — Where there is knowledge, there are the divine
    </span>
  </div>
</footer>

<script>
// ─── CANVAS ANIMATED BACKGROUND ───────────────────────────────────────────
const canvas = document.getElementById('bg-canvas');
const ctx = canvas.getContext('2d');

function resizeCanvas() {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
}
resizeCanvas();
window.addEventListener('resize', resizeCanvas);

// Stars
const stars = Array.from({length: 200}, () => ({
  x: Math.random() * canvas.width,
  y: Math.random() * canvas.height,
  r: Math.random() * 1.4 + 0.2,
  a: Math.random(),
  speed: Math.random() * 0.003 + 0.001,
  phase: Math.random() * Math.PI * 2
}));

// Mandala lines (rotating)
let angle = 0;

// Floating orbs
const orbs = Array.from({length: 6}, (_, i) => ({
  x: Math.random() * canvas.width,
  y: Math.random() * canvas.height,
  r: Math.random() * 80 + 40,
  dx: (Math.random() - 0.5) * 0.4,
  dy: (Math.random() - 0.5) * 0.4,
  hue: i % 2 === 0 ? 45 : 30
}));

function drawFrame() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  // Base gradient
  const grad = ctx.createRadialGradient(
    canvas.width/2, canvas.height/2, 0,
    canvas.width/2, canvas.height/2, canvas.width * 0.8
  );
  grad.addColorStop(0, 'rgba(13,34,68,0.98)');
  grad.addColorStop(0.5, 'rgba(10,22,40,0.99)');
  grad.addColorStop(1, 'rgba(3,7,15,1)');
  ctx.fillStyle = grad;
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  // Subtle radial glow center
  const glow = ctx.createRadialGradient(
    canvas.width/2, canvas.height/2, 0,
    canvas.width/2, canvas.height/2, 300
  );
  glow.addColorStop(0, 'rgba(212,160,23,0.04)');
  glow.addColorStop(1, 'transparent');
  ctx.fillStyle = glow;
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  // Floating orbs
  orbs.forEach(orb => {
    orb.x += orb.dx;
    orb.y += orb.dy;
    if (orb.x < -200 || orb.x > canvas.width + 200) orb.dx *= -1;
    if (orb.y < -200 || orb.y > canvas.height + 200) orb.dy *= -1;

    const og = ctx.createRadialGradient(orb.x, orb.y, 0, orb.x, orb.y, orb.r);
    og.addColorStop(0, `hsla(${orb.hue}, 80%, 50%, 0.06)`);
    og.addColorStop(1, 'transparent');
    ctx.fillStyle = og;
    ctx.beginPath();
    ctx.arc(orb.x, orb.y, orb.r, 0, Math.PI * 2);
    ctx.fill();
  });

  // Stars
  const t = Date.now() * 0.001;
  stars.forEach(s => {
    const alpha = 0.2 + 0.6 * (0.5 + 0.5 * Math.sin(t * s.speed * 300 + s.phase));
    ctx.fillStyle = `rgba(255,245,200,${alpha * s.a})`;
    ctx.beginPath();
    ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
    ctx.fill();
  });

  // Rotating mandala lines (very faint)
  angle += 0.001;
  ctx.save();
  ctx.translate(canvas.width/2, canvas.height/2);
  ctx.rotate(angle);
  ctx.strokeStyle = 'rgba(212,160,23,0.025)';
  ctx.lineWidth = 0.5;
  for (let i = 0; i < 16; i++) {
    ctx.rotate(Math.PI * 2 / 16);
    ctx.beginPath();
    ctx.moveTo(0, 80);
    ctx.lineTo(0, 280);
    ctx.stroke();
  }
  ctx.restore();

  // Counter-rotating outer ring
  ctx.save();
  ctx.translate(canvas.width/2, canvas.height/2);
  ctx.rotate(-angle * 0.7);
  ctx.strokeStyle = 'rgba(255,107,0,0.018)';
  ctx.lineWidth = 0.5;
  for (let i = 0; i < 24; i++) {
    ctx.rotate(Math.PI * 2 / 24);
    ctx.beginPath();
    ctx.moveTo(0, 200);
    ctx.lineTo(0, 380);
    ctx.stroke();
  }
  ctx.restore();

  requestAnimationFrame(drawFrame);
}
drawFrame();

// ─── PARTICLES IN HERO ────────────────────────────────────────────────────
const container = document.getElementById('particles-container');
const colors = ['rgba(212,160,23,', 'rgba(255,107,0,', 'rgba(232,125,155,'];
for (let i = 0; i < 30; i++) {
  const p = document.createElement('div');
  p.className = 'particle';
  const size = Math.random() * 4 + 1;
  const color = colors[Math.floor(Math.random() * colors.length)];
  p.style.cssText = `
    width: ${size}px; height: ${size}px;
    left: ${Math.random() * 100}%;
    background: ${color}${Math.random() * 0.7 + 0.2})`;
  p.style.animationDuration = `${Math.random() * 10 + 8}s`;
  p.style.animationDelay = `${Math.random() * 8}s`;
  container.appendChild(p);
}

// ─── SCROLL ANIMATIONS ────────────────────────────────────────────────────
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) e.target.classList.add('visible');
  });
}, { threshold: 0.1 });

document.querySelectorAll('.stat-item, .program-card').forEach(el => observer.observe(el));

// Stagger program cards
document.querySelectorAll('.program-card').forEach((card, i) => {
  card.style.transitionDelay = `${i * 0.08}s`;
});

// ─── COUNTER ANIMATION ────────────────────────────────────────────────────
const counterObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      const nums = entry.target.querySelectorAll('.stat-number');
      nums.forEach(el => {
        const target = parseInt(el.dataset.target);
        let current = 0;
        const step = target / 60;
        const timer = setInterval(() => {
          current = Math.min(current + step, target);
          el.textContent = Math.round(current) + (el.dataset.target == '98' ? '%' : '+');
          if (current >= target) clearInterval(timer);
        }, 25);
      });
      counterObserver.unobserve(entry.target);
    }
  });
}, { threshold: 0.3 });

counterObserver.observe(document.getElementById('stats'));

// ─── 3D CARD MOUSEMOVE ────────────────────────────────────────────────────
const card3d = document.getElementById('about3d');
const box3d = card3d.parentElement;
box3d.addEventListener('mousemove', (e) => {
  const rect = box3d.getBoundingClientRect();
  const cx = rect.left + rect.width / 2;
  const cy = rect.top + rect.height / 2;
  const rx = (e.clientY - cy) / rect.height * 12;
  const ry = -(e.clientX - cx) / rect.width * 12;
  card3d.style.transform = `rotateX(${rx}deg) rotateY(${ry}deg)`;
});
box3d.addEventListener('mouseleave', () => {
  card3d.style.transform = 'rotateY(-8deg) rotateX(4deg)';
});

// ─── TESTIMONIALS ─────────────────────────────────────────────────────────
const testimonials = [
  { name: 'Ramesh Sharma', role: 'Parent of Priya (Class VII)', text: 'The school has transformed my daughter completely. The teachers are dedicated, the environment is nurturing, and the cultural values instilled are truly commendable.' },
  { name: 'Sunita Devi', role: 'Parent of Rohan (Class IX)', text: 'Lord Krishna Public School offers excellent education with great discipline. My son has shown tremendous improvement since joining. Highly recommended for any parent in Sonipat.' },
  { name: 'Vikram Yadav', role: 'Alumni 2019', text: 'I owe my success to LKPS. The foundation I received here helped me crack my 10th boards with 94%. The teachers go above and beyond for every student.' },
  { name: 'Anita Singh', role: 'Parent of Meera (Class V)', text: 'Wonderful school with amazing co-curricular activities. My daughter loves coming to school every day. The cultural programs are truly special and connect children to their roots.' },
  { name: 'Deepak Kumar', role: 'Parent of Arjun (Class VIII)', text: 'Excellent management, caring faculty, and a safe learning environment. The smart classroom technology really engages the children. Very happy with our choice.' },
  { name: 'Geeta Rani', role: 'Parent of Shreya (Class III)', text: 'The dedication of the staff here is unmatched. Even the youngest children receive personalized attention. Our daughter has blossomed into a confident little learner.' }
];

const track = document.getElementById('testimonials-track');
[...testimonials, ...testimonials].forEach(t => {
  const initials = t.name.split(' ').map(w => w[0]).join('');
  const card = document.createElement('div');
  card.className = 'testimonial-card';
  card.innerHTML = `
    <div class="stars">★★★★★</div>
    <div class="testimonial-quote">"</div>
    <p class="testimonial-text">${t.text}</p>
    <div class="testimonial-author">
      <div class="author-avatar">${initials}</div>
      <div class="author-info">
        <p>${t.name}</p>
        <span>${t.role}</span>
      </div>
    </div>
  `;
  track.appendChild(card);
});

// ─── FORM SUBMISSION ──────────────────────────────────────────────────────
function handleSubmit(btn) {
  btn.textContent = '✓ Enquiry Submitted!';
  btn.style.background = 'linear-gradient(135deg, #2ea850, #1a7a3c)';
  setTimeout(() => {
    btn.textContent = 'Submit Enquiry ✦';
    btn.style.background = '';
  }, 3000);
}

// ─── NAV SCROLL EFFECT ────────────────────────────────────────────────────
window.addEventListener('scroll', () => {
  const nav = document.getElementById('navbar');
  if (window.scrollY > 60) {
    nav.style.padding = '12px 48px';
    nav.style.background = 'rgba(5,10,20,0.96)';
  } else {
    nav.style.padding = '18px 48px';
    nav.style.background = 'rgba(10,22,40,0.88)';
  }
});
</script>
</body>
</html>
