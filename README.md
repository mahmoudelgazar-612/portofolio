<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mahmoud Elgazar — Creative Designer & Flutter Developer</title>
  <meta name="description" content="Multidisciplinary Creative Designer specializing in Educational Publishing, Brand Design, Digital Products, and Flutter Development." />
  <meta name="keywords" content="Educational Publishing Design, Flutter Developer, Brand Design, UI/UX, Book Design, Children's Illustration" />
  <meta property="og:title" content="Mahmoud Elgazar — Creative Designer & Flutter Developer" />
  <meta property="og:description" content="Designing Educational Experiences That Inspire Learning" />
  <meta property="og:type" content="website" />
  <link rel="preconnect" href="[fonts.googleapis.com](https://fonts.googleapis.com)" />
  <link rel="preconnect" href="[fonts.gstatic.com](https://fonts.gstatic.com)" crossorigin />
  <link href="[fonts.googleapis.com](https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800&family=Inter:wght@300;400;500;600&family=DM+Serif+Display:ital@0;1&display=swap)" rel="stylesheet" />

  <style>
    /* ============================================================
       CSS CUSTOM PROPERTIES — DESIGN TOKENS
    ============================================================ */
    :root {
      --bg-primary: #0a0a0f;
      --bg-secondary: #111118;
      --bg-card: #16161f;
      --bg-glass: rgba(22, 22, 31, 0.6);
      --accent-primary: #6c63ff;
      --accent-secondary: #ff6b9d;
      --accent-tertiary: #00d4aa;
      --text-primary: #f0f0f5;
      --text-secondary: #9090a8;
      --text-muted: #5a5a70;
      --border-subtle: rgba(255,255,255,0.06);
      --border-medium: rgba(255,255,255,0.12);
      --shadow-glow: 0 0 60px rgba(108, 99, 255, 0.15);
      --shadow-card: 0 20px 60px rgba(0,0,0,0.4);
      --gradient-hero: linear-gradient(135deg, #6c63ff 0%, #ff6b9d 50%, #00d4aa 100%);
      --gradient-subtle: linear-gradient(135deg, rgba(108,99,255,0.08) 0%, rgba(255,107,157,0.04) 100%);
      --radius-sm: 8px;
      --radius-md: 16px;
      --radius-lg: 24px;
      --radius-xl: 32px;
      --radius-full: 9999px;
      --transition-fast: 0.2s cubic-bezier(0.4, 0, 0.2, 1);
      --transition-smooth: 0.4s cubic-bezier(0.4, 0, 0.2, 1);
      --transition-spring: 0.6s cubic-bezier(0.34, 1.56, 0.64, 1);
      --font-display: 'Syne', sans-serif;
      --font-serif: 'DM Serif Display', serif;
      --font-body: 'Inter', sans-serif;
      --nav-height: 72px;
    }

    [data-theme="light"] {
      --bg-primary: #f8f8fc;
      --bg-secondary: #ffffff;
      --bg-card: #ffffff;
      --bg-glass: rgba(255, 255, 255, 0.75);
      --text-primary: #0a0a0f;
      --text-secondary: #4a4a5a;
      --text-muted: #8a8a9a;
      --border-subtle: rgba(0,0,0,0.06);
      --border-medium: rgba(0,0,0,0.10);
      --shadow-glow: 0 0 60px rgba(108, 99, 255, 0.10);
      --shadow-card: 0 20px 60px rgba(0,0,0,0.08);
      --gradient-subtle: linear-gradient(135deg, rgba(108,99,255,0.05) 0%, rgba(255,107,157,0.03) 100%);
    }

    /* ============================================================
       RESET & BASE
    ============================================================ */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    html {
      scroll-behavior: smooth;
      font-size: 16px;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    body {
      font-family: var(--font-body);
      background: var(--bg-primary);
      color: var(--text-primary);
      line-height: 1.6;
      overflow-x: hidden;
      transition: background var(--transition-smooth), color var(--transition-smooth);
    }

    img { max-width: 100%; display: block; }
    a { color: inherit; text-decoration: none; }
    button { cursor: pointer; border: none; background: none; font-family: inherit; }
    ul, ol { list-style: none; }

    ::selection { background: rgba(108, 99, 255, 0.3); color: var(--text-primary); }

    /* Scrollbar */
    ::-webkit-scrollbar { width: 4px; }
    ::-webkit-scrollbar-track { background: var(--bg-primary); }
    ::-webkit-scrollbar-thumb { background: var(--accent-primary); border-radius: 2px; }

    /* ============================================================
       UTILITY CLASSES
    ============================================================ */
    .container {
      width: 100%;
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 40px;
    }

    .section {
      padding: 120px 0;
    }

    .section-sm {
      padding: 80px 0;
    }

    .label {
      font-family: var(--font-display);
      font-size: 11px;
      font-weight: 600;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--accent-primary);
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }

    .label::before {
      content: '';
      width: 24px;
      height: 1px;
      background: var(--accent-primary);
    }

    .heading-xl {
      font-family: var(--font-display);
      font-size: clamp(48px, 6vw, 88px);
      font-weight: 800;
      line-height: 1.0;
      letter-spacing: -0.03em;
    }

    .heading-lg {
      font-family: var(--font-display);
      font-size: clamp(36px, 4vw, 64px);
      font-weight: 700;
      line-height: 1.05;
      letter-spacing: -0.02em;
    }

    .heading-md {
      font-family: var(--font-display);
      font-size: clamp(24px, 2.5vw, 40px);
      font-weight: 700;
      line-height: 1.15;
      letter-spacing: -0.02em;
    }

    .text-gradient {
      background: var(--gradient-hero);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .text-accent { color: var(--accent-primary); }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 14px 28px;
      border-radius: var(--radius-full);
      font-family: var(--font-display);
      font-size: 14px;
      font-weight: 600;
      letter-spacing: 0.02em;
      transition: all var(--transition-smooth);
      position: relative;
      overflow: hidden;
    }

    .btn::before {
      content: '';
      position: absolute;
      inset: 0;
      background: rgba(255,255,255,0.1);
      opacity: 0;
      transition: opacity var(--transition-fast);
    }

    .btn:hover::before { opacity: 1; }
    .btn:active { transform: scale(0.97); }

    .btn-primary {
      background: var(--accent-primary);
      color: #fff;
      box-shadow: 0 8px 32px rgba(108, 99, 255, 0.4);
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 12px 40px rgba(108, 99, 255, 0.5);
    }

    .btn-outline {
      border: 1px solid var(--border-medium);
      color: var(--text-primary);
      backdrop-filter: blur(8px);
    }

    .btn-outline:hover {
      border-color: var(--accent-primary);
      color: var(--accent-primary);
      transform: translateY(-2px);
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 6px 14px;
      border-radius: var(--radius-full);
      font-family: var(--font-display);
      font-size: 12px;
      font-weight: 600;
      background: rgba(108, 99, 255, 0.12);
      color: var(--accent-primary);
      border: 1px solid rgba(108, 99, 255, 0.2);
    }

    /* Reveal animation */
    .reveal {
      opacity: 0;
      transform: translateY(32px);
      transition: opacity 0.7s cubic-bezier(0.4, 0, 0.2, 1),
                  transform 0.7s cubic-bezier(0.4, 0, 0.2, 1);
    }

    .reveal.visible {
      opacity: 1;
      transform: translateY(0);
    }

    .reveal-delay-1 { transition-delay: 0.1s; }
    .reveal-delay-2 { transition-delay: 0.2s; }
    .reveal-delay-3 { transition-delay: 0.3s; }
    .reveal-delay-4 { transition-delay: 0.4s; }
    .reveal-delay-5 { transition-delay: 0.5s; }

    /* ============================================================
       NAVIGATION
    ============================================================ */
    .nav {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      z-index: 1000;
      height: var(--nav-height);
      display: flex;
      align-items: center;
      transition: all var(--transition-smooth);
    }

    .nav.scrolled {
      background: var(--bg-glass);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border-bottom: 1px solid var(--border-subtle);
      box-shadow: 0 4px 32px rgba(0,0,0,0.15);
    }

    .nav__inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      width: 100%;
    }

    .nav__logo {
      font-family: var(--font-display);
      font-size: 20px;
      font-weight: 800;
      letter-spacing: -0.02em;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .nav__logo-mark {
      width: 36px;
      height: 36px;
      border-radius: 10px;
      background: var(--gradient-hero);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 16px;
      font-weight: 800;
      color: white;
      flex-shrink: 0;
    }

    .nav__links {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .nav__link {
      font-family: var(--font-display);
      font-size: 14px;
      font-weight: 500;
      color: var(--text-secondary);
      padding: 8px 14px;
      border-radius: var(--radius-full);
      transition: all var(--transition-fast);
    }

    .nav__link:hover {
      color: var(--text-primary);
      background: var(--border-subtle);
    }

    .nav__link.active {
      color: var(--accent-primary);
    }

    .nav__actions {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .nav__theme-toggle {
      width: 40px;
      height: 40px;
      border-radius: var(--radius-full);
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 16px;
      transition: all var(--transition-fast);
      color: var(--text-secondary);
    }

    .nav__theme-toggle:hover {
      border-color: var(--accent-primary);
      color: var(--accent-primary);
      transform: rotate(20deg);
    }

    .nav__hamburger {
      display: none;
      flex-direction: column;
      gap: 5px;
      width: 40px;
      height: 40px;
      border-radius: var(--radius-sm);
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      align-items: center;
      justify-content: center;
    }

    .nav__hamburger span {
      width: 20px;
      height: 2px;
      background: var(--text-primary);
      border-radius: 2px;
      transition: all var(--transition-fast);
    }

    /* Mobile Menu */
    .mobile-menu {
      position: fixed;
      inset: 0;
      z-index: 999;
      background: var(--bg-primary);
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      gap: 24px;
      transform: translateX(100%);
      transition: transform var(--transition-smooth);
    }

    .mobile-menu.open {
      transform: translateX(0);
    }

    .mobile-menu .nav__link {
      font-size: 28px;
      font-weight: 700;
      padding: 12px 24px;
    }

    .mobile-menu__close {
      position: absolute;
      top: 24px;
      right: 24px;
      font-size: 24px;
      color: var(--text-secondary);
      width: 44px;
      height: 44px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* ============================================================
       HERO SECTION
    ============================================================ */
    .hero {
      min-height: 100vh;
      display: flex;
      align-items: center;
      position: relative;
      overflow: hidden;
      padding-top: var(--nav-height);
    }

    .hero__bg {
      position: absolute;
      inset: 0;
      z-index: 0;
    }

    .hero__orb {
      position: absolute;
      border-radius: 50%;
      filter: blur(80px);
      opacity: 0.15;
      animation: orbFloat 8s ease-in-out infinite;
    }

    .hero__orb--1 {
      width: 600px;
      height: 600px;
      background: var(--accent-primary);
      top: -100px;
      right: -100px;
      animation-delay: 0s;
    }

    .hero__orb--2 {
      width: 400px;
      height: 400px;
      background: var(--accent-secondary);
      bottom: -50px;
      left: -100px;
      animation-delay: -3s;
    }

    .hero__orb--3 {
      width: 300px;
      height: 300px;
      background: var(--accent-tertiary);
      top: 40%;
      left: 40%;
      animation-delay: -6s;
    }

    .hero__grid {
      position: absolute;
      inset: 0;
      background-image:
        linear-gradient(var(--border-subtle) 1px, transparent 1px),
        linear-gradient(90deg, var(--border-subtle) 1px, transparent 1px);
      background-size: 64px 64px;
      mask-image: radial-gradient(ellipse at 50% 50%, black 20%, transparent 70%);
    }

    @keyframes orbFloat {
      0%, 100% { transform: translate(0, 0) scale(1); }
      33% { transform: translate(30px, -20px) scale(1.05); }
      66% { transform: translate(-20px, 30px) scale(0.95); }
    }

    .hero__inner {
      position: relative;
      z-index: 1;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 80px;
      align-items: center;
      width: 100%;
    }

    .hero__content {
      display: flex;
      flex-direction: column;
      gap: 28px;
    }

    .hero__availability {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 8px 18px;
      border-radius: var(--radius-full);
      background: rgba(0, 212, 170, 0.08);
      border: 1px solid rgba(0, 212, 170, 0.2);
      font-family: var(--font-display);
      font-size: 13px;
      font-weight: 500;
      color: var(--accent-tertiary);
      width: fit-content;
      animation: fadeInDown 0.8s ease both;
    }

    .hero__availability-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent-tertiary);
      animation: pulse 2s ease-in-out infinite;
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; box-shadow: 0 0 0 0 rgba(0,212,170,0.4); }
      50% { opacity: 0.8; box-shadow: 0 0 0 6px rgba(0,212,170,0); }
    }

    @keyframes fadeInDown {
      from { opacity: 0; transform: translateY(-20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .hero__title {
      font-family: var(--font-display);
      font-size: clamp(44px, 5.5vw, 80px);
      font-weight: 800;
      line-height: 1.0;
      letter-spacing: -0.04em;
      animation: fadeInUp 0.9s ease 0.1s both;
    }

    .hero__title-serif {
      font-family: var(--font-serif);
      font-style: italic;
      font-weight: 400;
      color: var(--accent-primary);
      letter-spacing: -0.02em;
    }

    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(24px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .hero__subtitle {
      font-size: 17px;
      color: var(--text-secondary);
      line-height: 1.7;
      max-width: 520px;
      animation: fadeInUp 0.9s ease 0.2s both;
    }

    .hero__tags {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      animation: fadeInUp 0.9s ease 0.3s both;
    }

    .hero__tag {
      padding: 6px 14px;
      border-radius: var(--radius-full);
      font-family: var(--font-display);
      font-size: 12px;
      font-weight: 600;
      border: 1px solid var(--border-medium);
      color: var(--text-secondary);
      transition: all var(--transition-fast);
    }

    .hero__tag:hover {
      border-color: var(--accent-primary);
      color: var(--accent-primary);
      background: rgba(108, 99, 255, 0.06);
    }

    .hero__cta {
      display: flex;
      gap: 16px;
      flex-wrap: wrap;
      animation: fadeInUp 0.9s ease 0.4s both;
    }

    .hero__stats {
      display: flex;
      gap: 40px;
      animation: fadeInUp 0.9s ease 0.5s both;
      padding-top: 12px;
      border-top: 1px solid var(--border-subtle);
    }

    .hero__stat-number {
      font-family: var(--font-display);
      font-size: 32px;
      font-weight: 800;
      letter-spacing: -0.02em;
      background: var(--gradient-hero);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .hero__stat-label {
      font-size: 13px;
      color: var(--text-muted);
      font-weight: 400;
      margin-top: 2px;
    }

    /* Hero Visual */
    .hero__visual {
      display: flex;
      justify-content: center;
      align-items: center;
      animation: fadeInUp 1s ease 0.3s both;
    }

    .hero__avatar-wrapper {
      position: relative;
      width: 420px;
      height: 520px;
    }

    .hero__avatar-bg {
      position: absolute;
      inset: 0;
      border-radius: 40% 60% 60% 40% / 40% 40% 60% 60%;
      background: var(--gradient-hero);
      opacity: 0.15;
      animation: morphBlob 8s ease-in-out infinite;
    }

    @keyframes morphBlob {
      0%, 100% { border-radius: 40% 60% 60% 40% / 40% 40% 60% 60%; }
      25% { border-radius: 60% 40% 30% 70% / 60% 30% 70% 40%; }
      50% { border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%; }
      75% { border-radius: 50% 50% 30% 70% / 50% 70% 30% 50%; }
    }

    .hero__avatar-card {
      position: absolute;
      inset: 20px;
      border-radius: var(--radius-xl);
      background: var(--bg-card);
      border: 1px solid var(--border-medium);
      overflow: hidden;
      display: flex;
      align-items: flex-end;
      box-shadow: var(--shadow-card), var(--shadow-glow);
    }

    .hero__avatar-placeholder {
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 16px;
      background: var(--gradient-subtle);
      position: relative;
    }

    .hero__avatar-icon {
      width: 120px;
      height: 120px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--accent-primary), var(--accent-secondary));
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 48px;
      box-shadow: 0 20px 60px rgba(108,99,255,0.3);
    }

    .hero__avatar-name {
      font-family: var(--font-display);
      font-size: 22px;
      font-weight: 800;
      letter-spacing: -0.02em;
    }

    .hero__avatar-role {
      font-size: 14px;
      color: var(--text-secondary);
    }

    /* Floating cards */
    .hero__float-card {
      position: absolute;
      background: var(--bg-glass);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1px solid var(--border-medium);
      border-radius: var(--radius-md);
      padding: 14px 18px;
      display: flex;
      align-items: center;
      gap: 12px;
      box-shadow: var(--shadow-card);
      z-index: 10;
    }

    .hero__float-card--1 {
      top: 0;
      right: -20px;
      animation: floatCard1 5s ease-in-out infinite;
    }

    .hero__float-card--2 {
      bottom: 60px;
      left: -30px;
      animation: floatCard2 6s ease-in-out infinite;
    }

    .hero__float-card--3 {
      top: 50%;
      right: -40px;
      transform: translateY(-50%);
      animation: floatCard1 7s ease-in-out infinite reverse;
    }

    @keyframes floatCard1 {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-12px); }
    }

    @keyframes floatCard2 {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(12px); }
    }

    .float-card__icon {
      width: 36px;
      height: 36px;
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 18px;
      flex-shrink: 0;
    }

    .float-card__title {
      font-family: var(--font-display);
      font-size: 13px;
      font-weight: 700;
    }

    .float-card__sub {
      font-size: 11px;
      color: var(--text-muted);
      margin-top: 2px;
    }

    /* Scroll indicator */
    .hero__scroll {
      position: absolute;
      bottom: 40px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
      animation: fadeInUp 1s ease 0.8s both;
    }

    .hero__scroll-text {
      font-family: var(--font-display);
      font-size: 11px;
      font-weight: 600;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--text-muted);
    }

    .hero__scroll-line {
      width: 1px;
      height: 48px;
      background: linear-gradient(to bottom, var(--accent-primary), transparent);
      animation: scrollLine 2s ease-in-out infinite;
    }

    @keyframes scrollLine {
      0% { transform: scaleY(0); transform-origin: top; opacity: 1; }
      50% { transform: scaleY(1); transform-origin: top; opacity: 1; }
      100% { transform: scaleY(1); transform-origin: bottom; opacity: 0; }
    }

    /* ============================================================
       MARQUEE
    ============================================================ */
    .marquee-section {
      padding: 28px 0;
      border-top: 1px solid var(--border-subtle);
      border-bottom: 1px solid var(--border-subtle);
      overflow: hidden;
      background: var(--bg-secondary);
    }

    .marquee-track {
      display: flex;
      gap: 0;
      animation: marqueeScroll 30s linear infinite;
      width: max-content;
    }

    .marquee-section:hover .marquee-track {
      animation-play-state: paused;
    }

    @keyframes marqueeScroll {
      from { transform: translateX(0); }
      to { transform: translateX(-50%); }
    }

    .marquee-item {
      display: flex;
      align-items: center;
      gap: 16px;
      padding: 0 40px;
      white-space: nowrap;
      font-family: var(--font-display);
      font-size: 13px;
      font-weight: 600;
      letter-spacing: 0.08em;
      color: var(--text-muted);
      text-transform: uppercase;
    }

    .marquee-item-dot {
      width: 4px;
      height: 4px;
      border-radius: 50%;
      background: var(--accent-primary);
      flex-shrink: 0;
    }

    /* ============================================================
       WORK / PORTFOLIO
    ============================================================ */
    .work-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      gap: 40px;
      margin-bottom: 64px;
    }

    .work-filters {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .work-filter {
      padding: 8px 18px;
      border-radius: var(--radius-full);
      font-family: var(--font-display);
      font-size: 13px;
      font-weight: 600;
      border: 1px solid var(--border-medium);
      color: var(--text-secondary);
      cursor: pointer;
      transition: all var(--transition-fast);
    }

    .work-filter.active,
    .work-filter:hover {
      background: var(--accent-primary);
      border-color: var(--accent-primary);
      color: white;
    }

    .work-grid {
      display: grid;
      grid-template-columns: repeat(12, 1fr);
      gap: 24px;
    }

    .project-card {
      position: relative;
      border-radius: var(--radius-xl);
      overflow: hidden;
      cursor: pointer;
      transition: transform var(--transition-smooth);
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      group: true;
    }

    .project-card:hover {
      transform: translateY(-8px);
      box-shadow: var(--shadow-card), var(--shadow-glow);
      border-color: var(--border-medium);
    }

    .project-card--featured {
      grid-column: span 7;
      grid-row: span 2;
    }

    .project-card--tall {
      grid-column: span 5;
      grid-row: span 2;
    }

    .project-card--wide {
      grid-column: span 7;
    }

    .project-card--normal {
      grid-column: span 5;
    }

    .project-card--half {
      grid-column: span 6;
    }

    .project-card__media {
      width: 100%;
      aspect-ratio: 4/3;
      overflow: hidden;
      position: relative;
    }

    .project-card--featured .project-card__media,
    .project-card--tall .project-card__media {
      aspect-ratio: unset;
      height: 340px;
    }

    .project-card__thumb {
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 72px;
      transition: transform var(--transition-smooth);
      position: relative;
    }

    .project-card:hover .project-card__thumb {
      transform: scale(1.05);
    }

    .project-card__overlay {
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, rgba(0,0,0,0.8) 0%, transparent 60%);
      opacity: 0;
      transition: opacity var(--transition-smooth);
      display: flex;
      align-items: flex-end;
      padding: 24px;
    }

    .project-card:hover .project-card__overlay {
      opacity: 1;
    }

    .project-card__overlay-btn {
      padding: 10px 20px;
      border-radius: var(--radius-full);
      background: white;
      color: #0a0a0f;
      font-family: var(--font-display);
      font-size: 13px;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .project-card__body {
      padding: 24px;
    }

    .project-card__category {
      font-family: var(--font-display);
      font-size: 11px;
      font-weight: 600;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--accent-primary);
      margin-bottom: 8px;
    }

    .project-card__title {
      font-family: var(--font-display);
      font-size: 20px;
      font-weight: 700;
      letter-spacing: -0.01em;
      line-height: 1.2;
      margin-bottom: 8px;
    }

    .project-card__desc {
      font-size: 14px;
      color: var(--text-secondary);
      line-height: 1.6;
    }

    .project-card__footer {
      padding: 0 24px 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .project-card__tags {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
    }

    .project-card__tag {
      padding: 4px 10px;
      border-radius: var(--radius-full);
      font-family: var(--font-display);
      font-size: 11px;
      font-weight: 600;
      background: var(--border-subtle);
      color: var(--text-muted);
    }

    .project-card__arrow {
      width: 36px;
      height: 36px;
      border-radius: 50%;
      border: 1px solid var(--border-medium);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 14px;
      color: var(--text-muted);
      transition: all var(--transition-fast);
      flex-shrink: 0;
    }

    .project-card:hover .project-card__arrow {
      background: var(--accent-primary);
      border-color: var(--accent-primary);
      color: white;
      transform: rotate(45deg);
    }

    /* ============================================================
       ABOUT SECTION
    ============================================================ */
    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 80px;
      align-items: start;
    }

    .about__visual {
      position: relative;
    }

    .about__image-frame {
      border-radius: var(--radius-xl);
      overflow: hidden;
      background: var(--bg-card);
      border: 1px solid var(--border-medium);
      aspect-ratio: 3/4;
      max-height: 540px;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
    }

    .about__image-placeholder {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 20px;
      width: 100%;
      height: 100%;
      background: var(--gradient-subtle);
      font-size: 80px;
    }

    .about__experience-badge {
      position: absolute;
      bottom: -24px;
      right: -24px;
      width: 120px;
      height: 120px;
      border-radius: 50%;
      background: var(--accent-primary);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      box-shadow: 0 12px 40px rgba(108,99,255,0.4);
      border: 4px solid var(--bg-primary);
    }

    .about__experience-number {
      font-family: var(--font-display);
      font-size: 28px;
      font-weight: 800;
      color: white;
      line-height: 1;
    }

    .about__experience-label {
      font-family: var(--font-display);
      font-size: 11px;
      font-weight: 600;
      color: rgba(255,255,255,0.8);
      text-align: center;
      line-height: 1.2;
    }

    .about__content {
      display: flex;
      flex-direction: column;
      gap: 32px;
    }

    .about__intro {
      font-size: 17px;
      color: var(--text-secondary);
      line-height: 1.75;
    }

    .about__philosophy {
      padding: 28px;
      border-radius: var(--radius-lg);
      background: var(--gradient-subtle);
      border: 1px solid var(--border-subtle);
      border-left: 3px solid var(--accent-primary);
    }

    .about__philosophy-text {
      font-family: var(--font-serif);
      font-size: 20px;
      font-style: italic;
      line-height: 1.5;
      color: var(--text-primary);
    }

    .about__highlights {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
    }

    .about__highlight {
      padding: 20px;
      border-radius: var(--radius-md);
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      transition: all var(--transition-fast);
    }

    .about__highlight:hover {
      border-color: var(--accent-primary);
      background: rgba(108,99,255,0.04);
    }

    .about__highlight-icon {
      font-size: 24px;
      margin-bottom: 10px;
    }

    .about__highlight-title {
      font-family: var(--font-display);
      font-size: 15px;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .about__highlight-text {
      font-size: 13px;
      color: var(--text-muted);
      line-height: 1.5;
    }

    /* ============================================================
       SERVICES SECTION
    ============================================================ */
    .services-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
    }

    .service-card {
      padding: 32px;
      border-radius: var(--radius-xl);
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      transition: all var(--transition-smooth);
      position: relative;
      overflow: hidden;
      cursor: default;
    }

    .service-card::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 2px;
      background: var(--gradient-hero);
      opacity: 0;
      transition: opacity var(--transition-smooth);
    }

    .service-card:hover {
      border-color: var(--border-medium);
      transform: translateY(-6px);
      box-shadow: var(--shadow-card);
    }

    .service-card:hover::before {
      opacity: 1;
    }

    .service-card__icon {
      width: 56px;
      height: 56px;
      border-radius: var(--radius-md);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 26px;
      margin-bottom: 24px;
      transition: transform var(--transition-spring);
    }

    .service-card:hover .service-card__icon {
      transform: scale(1.1) rotate(-5deg);
    }

    .service-card__title {
      font-family: var(--font-display);
      font-size: 20px;
      font-weight: 700;
      margin-bottom: 12px;
      letter-spacing: -0.01em;
    }

    .service-card__desc {
      font-size: 14px;
      color: var(--text-secondary);
      line-height: 1.7;
      margin-bottom: 20px;
    }

    .service-card__list {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .service-card__list-item {
      font-size: 13px;
      color: var(--text-muted);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .service-card__list-item::before {
      content: '';
      width: 4px;
      height: 4px;
      border-radius: 50%;
      background: var(--accent-primary);
      flex-shrink: 0;
    }

    /* ============================================================
       SKILLS SECTION
    ============================================================ */
    .skills-section {
      background: var(--bg-secondary);
    }

    .skills-inner {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 80px;
      align-items: start;
    }

    .skills-content {
      display: flex;
      flex-direction: column;
      gap: 32px;
    }

    .skills-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 16px;
    }

    .skill-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
      padding: 20px 12px;
      border-radius: var(--radius-md);
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      text-align: center;
      transition: all var(--transition-smooth);
      cursor: default;
    }

    .skill-item:hover {
      border-color: var(--accent-primary);
      transform: translateY(-4px);
      box-shadow: 0 8px 32px rgba(108,99,255,0.1);
    }

    .skill-item__icon {
      font-size: 32px;
      transition: transform var(--transition-spring);
    }

    .skill-item:hover .skill-item__icon {
      transform: scale(1.15);
    }

    .skill-item__name {
      font-family: var(--font-display);
      font-size: 12px;
      font-weight: 700;
      color: var(--text-secondary);
    }

    /* ============================================================
       PROCESS SECTION
    ============================================================ */
    .process-steps {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 0;
      position: relative;
    }

    .process-steps::before {
      content: '';
      position: absolute;
      top: 48px;
      left: 8%;
      right: 8%;
      height: 1px;
      background: linear-gradient(to right, transparent, var(--border-medium), var(--border-medium), transparent);
      z-index: 0;
    }

    .process-step {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 16px;
      text-align: center;
      padding: 0 12px;
      position: relative;
      z-index: 1;
    }

    .process-step__number {
      width: 96px;
      height: 96px;
      border-radius: 50%;
      background: var(--bg-card);
      border: 2px solid var(--border-medium);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 2px;
      transition: all var(--transition-smooth);
      cursor: default;
    }

    .process-step:hover .process-step__number {
      background: var(--accent-primary);
      border-color: var(--accent-primary);
      box-shadow: 0 8px 32px rgba(108,99,255,0.3);
      transform: scale(1.1);
    }

    .process-step__num {
      font-family: var(--font-display);
      font-size: 11px;
      font-weight: 600;
      color: var(--text-muted);
      transition: color var(--transition-fast);
    }

    .process-step:hover .process-step__num {
      color: rgba(255,255,255,0.7);
    }

    .process-step__icon {
      font-size: 24px;
      transition: transform var(--transition-spring);
    }

    .process-step:hover .process-step__icon {
      transform: scale(1.1);
    }

    .process-step__title {
      font-family: var(--font-display);
      font-size: 15px;
      font-weight: 700;
    }

    .process-step__desc {
      font-size: 13px;
      color: var(--text-muted);
      line-height: 1.5;
    }

    /* ============================================================
       TESTIMONIALS
    ============================================================ */
    .testimonials-wrapper {
      position: relative;
      overflow: hidden;
    }

    .testimonials-track {
      display: flex;
      gap: 24px;
      transition: transform var(--transition-smooth);
    }

    .testimonial-card {
      min-width: calc(50% - 12px);
      padding: 40px;
      border-radius: var(--radius-xl);
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      display: flex;
      flex-direction: column;
      gap: 24px;
    }

    .testimonial-card__quote {
      font-family: var(--font-serif);
      font-size: 22px;
      font-style: italic;
      line-height: 1.55;
      color: var(--text-primary);
    }

    .testimonial-card__stars {
      font-size: 16px;
      letter-spacing: 2px;
      color: #fbbf24;
    }

    .testimonial-card__author {
      display: flex;
      align-items: center;
      gap: 16px;
      margin-top: auto;
    }

    .testimonial-card__avatar {
      width: 48px;
      height: 48px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 20px;
      font-weight: 700;
      color: white;
      flex-shrink: 0;
      font-family: var(--font-display);
    }

    .testimonial-card__name {
      font-family: var(--font-display);
      font-size: 16px;
      font-weight: 700;
    }

    .testimonial-card__role {
      font-size: 13px;
      color: var(--text-muted);
    }

    .testimonials-nav {
      display: flex;
      align-items: center;
      gap: 12px;
      justify-content: center;
      margin-top: 40px;
    }

    .testimonials-btn {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      border: 1px solid var(--border-medium);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 16px;
      color: var(--text-secondary);
      cursor: pointer;
      transition: all var(--transition-fast);
    }

    .testimonials-btn:hover {
      background: var(--accent-primary);
      border-color: var(--accent-primary);
      color: white;
    }

    .testimonials-dots {
      display: flex;
      gap: 8px;
    }

    .testimonials-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--border-medium);
      cursor: pointer;
      transition: all var(--transition-fast);
    }

    .testimonials-dot.active {
      width: 24px;
      border-radius: var(--radius-full);
      background: var(--accent-primary);
    }

    /* ============================================================
       BLOG SECTION
    ============================================================ */
    .blog-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
    }

    .blog-card {
      border-radius: var(--radius-xl);
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      overflow: hidden;
      transition: all var(--transition-smooth);
      cursor: pointer;
    }

    .blog-card:hover {
      transform: translateY(-6px);
      box-shadow: var(--shadow-card);
      border-color: var(--border-medium);
    }

    .blog-card__thumb {
      width: 100%;
      height: 200px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 56px;
      transition: transform var(--transition-smooth);
    }

    .blog-card:hover .blog-card__thumb {
      transform: scale(1.05);
    }

    .blog-card__body {
      padding: 24px;
    }

    .blog-card__category {
      font-family: var(--font-display);
      font-size: 11px;
      font-weight: 600;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--accent-primary);
      margin-bottom: 10px;
    }

    .blog-card__title {
      font-family: var(--font-display);
      font-size: 18px;
      font-weight: 700;
      line-height: 1.25;
      margin-bottom: 10px;
      letter-spacing: -0.01em;
    }

    .blog-card__excerpt {
      font-size: 14px;
      color: var(--text-secondary);
      line-height: 1.65;
      margin-bottom: 20px;
    }

    .blog-card__meta {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 12px;
      color: var(--text-muted);
    }

    .blog-card__read-more {
      font-family: var(--font-display);
      font-size: 12px;
      font-weight: 600;
      color: var(--accent-primary);
      display: flex;
      align-items: center;
      gap: 4px;
    }

    /* ============================================================
       CONTACT SECTION
    ============================================================ */
    .contact-section {
      background: var(--bg-secondary);
    }

    .contact-inner {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 80px;
      align-items: start;
    }

    .contact-info {
      display: flex;
      flex-direction: column;
      gap: 40px;
    }

    .contact-cta-title {
      font-family: var(--font-display);
      font-size: clamp(32px, 4vw, 56px);
      font-weight: 800;
      letter-spacing: -0.03em;
      line-height: 1.05;
    }

    .contact-links {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .contact-link {
      display: flex;
      align-items: center;
      gap: 16px;
      padding: 16px 20px;
      border-radius: var(--radius-md);
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      transition: all var(--transition-fast);
      color: var(--text-secondary);
      font-size: 15px;
    }

    .contact-link:hover {
      border-color: var(--accent-primary);
      color: var(--accent-primary);
      background: rgba(108,99,255,0.04);
      transform: translateX(6px);
    }

    .contact-link__icon {
      width: 40px;
      height: 40px;
      border-radius: var(--radius-sm);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 20px;
      flex-shrink: 0;
      background: var(--border-subtle);
    }

    .contact-link__label {
      font-family: var(--font-display);
      font-size: 14px;
      font-weight: 600;
      color: var(--text-primary);
      margin-bottom: 2px;
    }

    .contact-link__value {
      font-size: 13px;
      color: var(--text-muted);
    }

    /* Contact Form */
    .contact-form {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .form-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .form-group label {
      font-family: var(--font-display);
      font-size: 13px;
      font-weight: 600;
      color: var(--text-secondary);
    }

    .form-group input,
    .form-group textarea,
    .form-group select {
      padding: 14px 18px;
      border-radius: var(--radius-md);
      border: 1px solid var(--border-medium);
      background: var(--bg-card);
      color: var(--text-primary);
      font-family: var(--font-body);
      font-size: 15px;
      transition: all var(--transition-fast);
      outline: none;
      resize: vertical;
    }

    .form-group input:focus,
    .form-group textarea:focus,
    .form-group select:focus {
      border-color: var(--accent-primary);
      box-shadow: 0 0 0 3px rgba(108,99,255,0.12);
    }

    .form-group textarea {
      min-height: 140px;
    }

    /* ============================================================
       FOOTER
    ============================================================ */
    .footer {
      padding: 80px 0 40px;
      border-top: 1px solid var(--border-subtle);
    }

    .footer-inner {
      display: grid;
      grid-template-columns: 2fr 1fr 1fr 1fr;
      gap: 60px;
      margin-bottom: 60px;
    }

    .footer__brand {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .footer__tagline {
      font-size: 14px;
      color: var(--text-muted);
      line-height: 1.65;
      max-width: 280px;
    }

    .footer__social {
      display: flex;
      gap: 10px;
    }

    .footer__social-link {
      width: 40px;
      height: 40px;
      border-radius: var(--radius-sm);
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 16px;
      transition: all var(--transition-fast);
      color: var(--text-muted);
    }

    .footer__social-link:hover {
      background: var(--accent-primary);
      border-color: var(--accent-primary);
      color: white;
      transform: translateY(-3px);
    }

    .footer__col-title {
      font-family: var(--font-display);
      font-size: 14px;
      font-weight: 700;
      color: var(--text-primary);
      margin-bottom: 20px;
    }

    .footer__col-links {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .footer__col-link {
      font-size: 14px;
      color: var(--text-muted);
      transition: color var(--transition-fast);
    }

    .footer__col-link:hover {
      color: var(--accent-primary);
    }

    .footer__bottom {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-top: 40px;
      border-top: 1px solid var(--border-subtle);
      font-size: 13px;
      color: var(--text-muted);
    }

    /* ============================================================
       CURSOR (Desktop only)
    ============================================================ */
    .cursor {
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background: var(--accent-primary);
      position: fixed;
      top: 0;
      left: 0;
      pointer-events: none;
      z-index: 9999;
      transform: translate(-50%, -50%);
      transition: width 0.3s, height 0.3s, opacity 0.3s;
      mix-blend-mode: difference;
    }

    .cursor-follower {
      width: 36px;
      height: 36px;
      border-radius: 50%;
      border: 1px solid rgba(108,99,255,0.4);
      position: fixed;
      top: 0;
      left: 0;
      pointer-events: none;
      z-index: 9998;
      transform: translate(-50%, -50%);
      transition: transform 0.15s ease, width 0.3s, height 0.3s, opacity 0.3s;
    }

    .cursor.hover {
      width: 48px;
      height: 48px;
      opacity: 0.6;
    }

    .cursor-follower.hover {
      width: 64px;
      height: 64px;
      opacity: 0.3;
    }

    /* ============================================================
       SECTION DIVIDER
    ============================================================ */
    .section-divider {
      height: 1px;
      background: linear-gradient(to right, transparent, var(--border-medium), transparent);
    }

    /* ============================================================
       MODAL (Project Case Study)
    ============================================================ */
    .modal-overlay {
      position: fixed;
      inset: 0;
      z-index: 2000;
      background: rgba(0,0,0,0.85);
      backdrop-filter: blur(12px);
      display: flex;
      align-items: flex-start;
      justify-content: center;
      padding: 40px 24px;
      overflow-y: auto;
      opacity: 0;
      pointer-events: none;
      transition: opacity var(--transition-smooth);
    }

    .modal-overlay.open {
      opacity: 1;
      pointer-events: all;
    }

    .modal {
      width: 100%;
      max-width: 840px;
      background: var(--bg-card);
      border: 1px solid var(--border-medium);
      border-radius: var(--radius-xl);
      overflow: hidden;
      transform: translateY(24px) scale(0.97);
      transition: transform var(--transition-smooth);
    }

    .modal-overlay.open .modal {
      transform: translateY(0) scale(1);
    }

    .modal__header {
      position: relative;
      height: 280px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 80px;
    }

    .modal__close {
      position: absolute;
      top: 20px;
      right: 20px;
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background: rgba(0,0,0,0.4);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 18px;
      color: white;
      cursor: pointer;
      transition: background var(--transition-fast);
    }

    .modal__close:hover {
      background: rgba(255,255,255,0.2);
    }

    .modal__body {
      padding: 40px;
    }

    .modal__category {
      font-family: var(--font-display);
      font-size: 12px;
      font-weight: 600;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--accent-primary);
      margin-bottom: 12px;
    }

    .modal__title {
      font-family: var(--font-display);
      font-size: 36px;
      font-weight: 800;
      letter-spacing: -0.02em;
      line-height: 1.1;
      margin-bottom: 24px;
    }

    .modal__section-title {
      font-family: var(--font-display);
      font-size: 16px;
      font-weight: 700;
      color: var(--text-primary);
      margin: 28px 0 10px;
    }

    .modal__text {
      font-size: 15px;
      color: var(--text-secondary);
      line-height: 1.72;
    }

    .modal__impact-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 16px;
      margin-top: 32px;
    }

    .modal__impact-item {
      padding: 20px;
      border-radius: var(--radius-md);
      background: var(--bg-secondary);
      text-align: center;
    }

    .modal__impact-num {
      font-family: var(--font-display);
      font-size: 28px;
      font-weight: 800;
      background: var(--gradient-hero);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .modal__impact-label {
      font-size: 12px;
      color: var(--text-muted);
      margin-top: 4px;
    }

    /* ============================================================
       RESPONSIVE
    ============================================================ */
    @media (max-width: 1200px) {
      .work-grid {
        grid-template-columns: repeat(6, 1fr);
      }
      .project-card--featured { grid-column: span 6; }
      .project-card--tall { grid-column: span 6; grid-row: span 1; }
      .project-card--wide { grid-column: span 6; }
      .project-card--normal { grid-column: span 6; }
      .project-card--half { grid-column: span 6; }
    }

    @media (max-width: 1024px) {
      .container { padding: 0 24px; }
      .hero__inner { grid-template-columns: 1fr; gap: 60px; text-align: center; }
      .hero__subtitle { margin: 0 auto; }
      .hero__cta { justify-content: center; }
      .hero__stats { justify-content: center; }
      .hero__visual { display: none; }
      .about-grid { grid-template-columns: 1fr; gap: 48px; }
      .about__visual { max-width: 400px; }
      .contact-inner { grid-template-columns: 1fr; gap: 48px; }
      .footer-inner { grid-template-columns: 1fr 1fr; gap: 40px; }
      .skills-inner { grid-template-columns: 1fr; gap: 48px; }
      .process-steps { grid-template-columns: repeat(3, 1fr); gap: 32px; }
      .process-steps::before { display: none; }
    }

    @media (max-width: 768px) {
      .section { padding: 80px 0; }
      .nav__links { display: none; }
      .nav__hamburger { display: flex; }
      .services-grid { grid-template-columns: 1fr; }
      .blog-grid { grid-template-columns: 1fr; }
      .skills-grid { grid-template-columns: repeat(3, 1fr); }
      .work-header { flex-direction: column; align-items: flex-start; }
      .about-grid { grid-template-columns: 1fr; }
      .testimonial-card { min-width: calc(90vw - 48px); }
      .process-steps { grid-template-columns: repeat(2, 1fr); }
      .form-row { grid-template-columns: 1fr; }
      .footer-inner { grid-template-columns: 1fr; gap: 32px; }
      .footer__bottom { flex-direction: column; gap: 12px; text-align: center; }
      .modal__impact-grid { grid-template-columns: 1fr 1fr; }
      .cursor, .cursor-follower { display: none; }
    }

    @media (max-width: 480px) {
      .hero__title { font-size: 40px; }
      .skills-grid { grid-template-columns: repeat(2, 1fr); }
      .process-steps { grid-template-columns: 1fr 1fr; }
      .about__highlights { grid-template-columns: 1fr; }
      .modal__title { font-size: 28px; }
    }

    /* ============================================================
       THEME TRANSITION
    ============================================================ */
    .theme-transitioning * {
      transition: background-color 0.35s ease, border-color 0.35s ease, color 0.35s ease !important;
    }

    /* ============================================================
       LOADING SCREEN
    ============================================================ */
    .loading {
      position: fixed;
      inset: 0;
      z-index: 9999;
      background: var(--bg-primary);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 20px;
      transition: opacity 0.6s ease, visibility 0.6s ease;
    }

    .loading.done {
      opacity: 0;
      visibility: hidden;
    }

    .loading__logo {
      font-family: var(--font-display);
      font-size: 40px;
      font-weight: 800;
      background: var(--gradient-hero);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .loading__bar-track {
      width: 200px;
      height: 2px;
      background: var(--border-subtle);
      border-radius: var(--radius-full);
      overflow: hidden;
    }

    .loading__bar {
      height: 100%;
      background: var(--gradient-hero);
      border-radius: var(--radius-full);
      animation: loadBar 1.6s ease forwards;
    }

    @keyframes loadBar {
      from { width: 0; }
      to { width: 100%; }
    }
  </style>
</head>
<body>

  <!-- Loading Screen -->
  <div class="loading" id="loading">
    <div class="loading__logo">ME.</div>
    <div class="loading__bar-track">
      <div class="loading__bar"></div>
    </div>
  </div>

  <!-- Custom Cursor -->
  <div class="cursor" id="cursor"></div>
  <div class="cursor-follower" id="cursorFollower"></div>

  <!-- Mobile Menu -->
  <nav class="mobile-menu" id="mobileMenu">
    <button class="mobile-menu__close" id="mobileMenuClose">✕</button>
    <a class="nav__link" href="#work" onclick="closeMobileMenu()">Work</a>
    <a class="nav__link" href="#about" onclick="closeMobileMenu()">About</a>
    <a class="nav__link" href="#services" onclick="closeMobileMenu()">Services</a>
    <a class="nav__link" href="#skills" onclick="closeMobileMenu()">Skills</a>
    <a class="nav__link" href="#process" onclick="closeMobileMenu()">Process</a>
    <a class="nav__link" href="#contact" onclick="closeMobileMenu()">Contact</a>
  </nav>

  <!-- Navigation -->
  <nav class="nav" id="nav">
    <div class="container">
      <div class="nav__inner">
        <a href="#" class="nav__logo">
          <div class="nav__logo-mark">ME</div>
          <span>Mahmoud Elgazar</span>
        </a>

        <ul class="nav__links">
          <li><a class="nav__link" href="#work">Work</a></li>
          <li><a class="nav__link" href="#about">About</a></li>
          <li><a class="nav__link" href="#services">Services</a></li>
          <li><a class="nav__link" href="#skills">Skills</a></li>
          <li><a class="nav__link" href="#process">Process</a></li>
          <li><a class="nav__link" href="#contact">Contact</a></li>
        </ul>

        <div class="nav__actions">
          <button class="nav__theme-toggle" id="themeToggle" aria-label="Toggle theme">☀️</button>
          <a href="#contact" class="btn btn-primary" style="padding: 10px 20px; font-size: 13px;">Let's Talk</a>
          <button class="nav__hamburger" id="hamburger" aria-label="Open menu">
            <span></span><span></span><span></span>
          </button>
        </div>
      </div>
    </div>
  </nav>

  <!-- ============================================================
       HERO SECTION
  ============================================================ -->
  <section class="hero" id="hero">
    <div class="hero__bg">
      <div class="hero__grid"></div>
      <div class="hero__orb hero__orb--1"></div>
      <div class="hero__orb hero__orb--2"></div>
      <div class="hero__orb hero__orb--3"></div>
    </div>

    <div class="container">
      <div class="hero__inner">
        <div class="hero__content">
          <div class="hero__availability">
            <div class="hero__availability-dot"></div>
            Available for new projects
          </div>

          <h1 class="hero__title">
            Designing<br>
            <span class="hero__title-serif">Educational</span><br>
            Experiences<br>
            That <span class="text-gradient">Inspire</span>
          </h1>

          <p class="hero__subtitle">
            Multidisciplinary Creative Designer bridging Educational Publishing,
            Brand Design, Digital Products, and Flutter Development. Crafting
            learning materials that engage, inspire, and endure.
          </p>

          <div class="hero__tags">
            <span class="hero__tag">Educational Publishing</span>
            <span class="hero__tag">Branding & Identity</span>
            <span class="hero__tag">UI/UX Design</span>
            <span class="hero__tag">Flutter Dev</span>
            <span class="hero__tag">Children's Books</span>
          </div>

          <div class="hero__cta">
            <a href="#work" class="btn btn-primary">
              View Selected Work
              <span>→</span>
            </a>
            <a href="#contact" class="btn btn-outline">
              Start a Project
            </a>
          </div>

          <div class="hero__stats">
            <div>
              <div class="hero__stat-number" data-count="8">0</div>
              <div class="hero__stat-label">Years of Experience</div>
            </div>
            <div>
              <div class="hero__stat-number" data-count="120">0</div>
              <div class="hero__stat-label">Projects Delivered</div>
            </div>
            <div>
              <div class="hero__stat-number" data-count="45">0</div>
              <div class="hero__stat-label">Happy Clients</div>
            </div>
          </div>
        </div>

        <div class="hero__visual">
          <div class="hero__avatar-wrapper">
            <div class="hero__avatar-bg"></div>
            <div class="hero__avatar-card">
              <div class="hero__avatar-placeholder">
                <div class="hero__avatar-icon">✦</div>
                <div class="hero__avatar-name">Mahmoud Elgazar</div>
                <div class="hero__avatar-role">Creative Designer · Flutter Dev</div>
              </div>
            </div>

            <!-- Floating Cards -->
            <div class="hero__float-card hero__float-card--1">
              <div class="float-card__icon" style="background:rgba(108,99,255,0.12);">📚</div>
              <div>
                <div class="float-card__title">60+ Books Designed</div>
                <div class="float-card__sub">KG–Grade 12</div>
              </div>
            </div>

            <div class="hero__float-card hero__float-card--2">
              <div class="float-card__icon" style="background:rgba(255,107,157,0.12);">📱</div>
              <div>
                <div class="float-card__title">Flutter Apps</div>
                <div class="float-card__sub">Android · iOS · Web</div>
              </div>
            </div>

            <div class="hero__float-card hero__float-card--3">
              <div class="float-card__icon" style="background:rgba(0,212,170,0.12);">🏆</div>
              <div>
                <div class="float-card__title">Award-Winning</div>
                <div class="float-card__sub">Brand Designs</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="hero__scroll">
      <span class="hero__scroll-text">Scroll</span>
      <div class="hero__scroll-line"></div>
    </div>
  </section>

  <!-- ============================================================
       MARQUEE
  ============================================================ -->
  <div class="marquee-section">
    <div class="marquee-track" id="marqueeTrack">
      <!-- Items duplicated for seamless loop -->
      <div class="marquee-item"><div class="marquee-item-dot"></div>Educational Publishing</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Brand Identity</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Flutter Development</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>UI/UX Design</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Children's Books</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Book Cover Design</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Textbook Design</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Printable Materials</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Packaging Design</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Creative Direction</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Educational Publishing</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Brand Identity</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Flutter Development</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>UI/UX Design</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Children's Books</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Book Cover Design</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Textbook Design</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Printable Materials</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Packaging Design</div>
      <div class="marquee-item"><div class="marquee-item-dot"></div>Creative Direction</div>
    </div>
  </div>

  <!-- ============================================================
       WORK / PORTFOLIO SECTION
  ============================================================ -->
  <section class="section" id="work">
    <div class="container">
      <div class="work-header">
        <div>
          <div class="label reveal">Selected Work</div>
          <h2 class="heading-lg reveal reveal-delay-1" style="margin-top:16px;">
            Projects That<br><span class="text-gradient">Make Impact</span>
          </h2>
        </div>

        <div class="work-filters reveal reveal-delay-2">
          <button class="work-filter active" data-filter="all">All</button>
          <button class="work-filter" data-filter="educational">Educational</button>
          <button class="work-filter" data-filter="branding">Branding</button>
          <button class="work-filter" data-filter="uiux">UI/UX</button>
          <button class="work-filter" data-filter="flutter">Flutter</button>
        </div>
      </div>

      <div class="work-grid" id="workGrid">

        <!-- Project 1 – Featured -->
        <div class="project-card project-card--featured reveal"
             data-category="educational"
             data-project="0"
             onclick="openModal(0)">
          <div class="project-card__media">
            <div class="project-card__thumb" style="background:linear-gradient(135deg,#1a1a2e,#16213e,#0f3460);">📚</div>
            <div class="project-card__overlay">
              <div class="project-card__overlay-btn">View Case Study →</div>
            </div>
          </div>
          <div class="project-card__body">
            <div class="project-card__category">Educational Publishing</div>
            <h3 class="project-card__title">National Science Curriculum — Grade 5–9 Series</h3>
            <p class="project-card__desc">Full design system for a 12-volume science curriculum serving 200,000+ students across the MENA region.</p>
          </div>
          <div class="project-card__footer">
            <div class="project-card__tags">
              <span class="project-card__tag">InDesign</span>
              <span class="project-card__tag">Illustrator</span>
              <span class="project-card__tag">Textbook</span>
            </div>
            <div class="project-card__arrow">→</div>
          </div>
        </div>

        <!-- Project 2 -->
        <div class="project-card project-card--tall reveal reveal-delay-1"
             data-category="branding"
             data-project="1"
             onclick="openModal(1)">
          <div class="project-card__media">
            <div class="project-card__thumb" style="background:linear-gradient(135deg,#2d1b69,#553c9a,#b185db);">🎨</div>
            <div class="project-card__overlay">
              <div class="project-card__overlay-btn">View Case Study →</div>
            </div>
          </div>
          <div class="project-card__body">
            <div class="project-card__category">Branding & Identity</div>
            <h3 class="project-card__title">EduNova — EdTech Brand Identity</h3>
            <p class="project-card__desc">Complete brand identity for a leading EdTech startup serving K-12 students across the Arab world.</p>
          </div>
          <div class="project-card__footer">
            <div class="project-card__tags">
              <span class="project-card__tag">Illustrator</span>
              <span class="project-card__tag">Figma</span>
            </div>
            <div class="project-card__arrow">→</div>
          </div>
        </div>

        <!-- Project 3 -->
        <div class="project-card project-card--wide reveal reveal-delay-2"
             data-category="educational"
             data-project="2"
             onclick="openModal(2)">
          <div class="project-card__media">
            <div class="project-card__thumb" style="background:linear-gradient(135deg,#11998e,#38ef7d);">🌟</div>
            <div class="project-card__overlay">
              <div class="project-card__overlay-btn">View Case Study →</div>
            </div>
          </div>
          <div class="project-card__body">
            <div class="project-card__category">Children's Books</div>
            <h3 class="project-card__title">Starlight Stories — Illustrated Children's Series</h3>
            <p class="project-card__desc">10-volume illustrated storybook series blending Arabic cultural heritage with modern educational values.</p>
          </div>
          <div class="project-card__footer">
            <div class="project-card__tags">
              <span class="project-card__tag">Illustration</span>
              <span class="project-card__tag">InDesign</span>
            </div>
            <div class="project-card__arrow">→</div>
          </div>
        </div>

        <!-- Project 4 -->
        <div class="project-card project-card--normal reveal reveal-delay-3"
             data-category="flutter"
             data-project="3"
             onclick="openModal(3)">
          <div class="project-card__media">
            <div class="project-card__thumb" style="background:linear-gradient(135deg,#0052d4,#4364f7,#6fb1fc);">📱</div>
            <div class="project-card__overlay">
              <div class="project-card__overlay-btn">View Case Study →</div>
            </div>
          </div>
          <div class="project-card__body">
            <div class="project-card__category">Flutter Development</div>
            <h3 class="project-card__title">LearnPath — Student Learning App</h3>
            <p class="project-card__desc">Cross-platform learning app built with Flutter, serving K–12 students with adaptive learning paths.</p>
          </div>
          <div class="project-card__footer">
            <div class="project-card__tags">
              <span class="project-card__tag">Flutter</span>
              <span class="project-card__tag">Dart</span>
            </div>
            <div class="project-card__arrow">→</div>
          </div>
        </div>

        <!-- Project 5 -->
        <div class="project-card project-card--half reveal"
             data-category="uiux"
             data-project="4"
             onclick="openModal(4)">
          <div class="project-card__media">
            <div class="project-card__thumb" style="background:linear-gradient(135deg,#f7971e,#ffd200);">🖥️</div>
            <div class="project-card__overlay">
              <div class="project-card__overlay-btn">View Case Study →</div>
            </div>
          </div>
          <div class="project-card__body">
            <div class="project-card__category">UI/UX Design</div>
            <h3 class="project-card__title">EduDash — School Admin Platform</h3>
            <p class="project-card__desc">Comprehensive admin dashboard for school management with a focus on usability and accessibility.</p>
          </div>
          <div class="project-card__footer">
            <div class="project-card__tags">
              <span class="project-card__tag">Figma</span>
              <span class="project-card__tag">UI/UX</span>
            </div>
            <div class="project-card__arrow">→</div>
          </div>
        </div>

        <!-- Project 6 -->
        <div class="project-card project-card--half reveal reveal-delay-1"
             data-category="educational"
             data-project="5"
             onclick="openModal(5)">
          <div class="project-card__media">
            <div class="project-card__thumb" style="background:linear-gradient(135deg,#c94b4b,#4b134f);">📝</div>
            <div class="project-card__overlay">
              <div class="project-card__overlay-btn">View Case Study →</div>
            </div>
          </div>
          <div class="project-card__body">
            <div class="project-card__category">Printables & Materials</div>
            <h3 class="project-card__title">Activity Book Collection — KG Series</h3>
            <p class="project-card__desc">50+ activity book designs for kindergarten learners, combining playfulness with pedagogical rigor.</p>
          </div>
          <div class="project-card__footer">
            <div class="project-card__tags">
              <span class="project-card__tag">InDesign</span>
              <span class="project-card__tag">Illustrator</span>
            </div>
            <div class="project-card__arrow">→</div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <div class="section-divider"></div>

  <!-- ============================================================
       ABOUT SECTION
  ============================================================ -->
  <section class="section" id="about">
    <div class="container">
      <div class="about-grid">

        <div class="about__visual reveal">
          <div class="about__image-frame">
            <div class="about__image-placeholder">
              <div style="font-size:80px;">✦</div>
              <div style="font-family:var(--font-display);font-size:18px;font-weight:700;color:var(--text-secondary);">Mahmoud Elgazar</div>
            </div>
          </div>
          <div class="about__experience-badge">
            <div class="about__experience-number">8+</div>
            <div class="about__experience-label">Years<br>Creating</div>
          </div>
        </div>

        <div class="about__content">
          <div>
            <div class="label reveal">About Mahmoud</div>
            <h2 class="heading-md reveal reveal-delay-1" style="margin-top:16px;">
              Where Education Meets<br><span class="text-gradient">Design Excellence</span>
            </h2>
          </div>

          <p class="about__intro reveal reveal-delay-2">
            I'm a multidisciplinary creative designer with over 8 years of experience at the intersection of educational publishing, visual communication, and digital product development. My work spans from meticulously crafted KG–Grade 12 curricula to award-winning brand identities and cross-platform Flutter applications.
          </p>

          <div class="about__philosophy reveal reveal-delay-3">
            <div class="about__philosophy-text">
              "Great design in education isn't just beautiful — it's the invisible architecture that guides a child's curiosity toward discovery."
            </div>
          </div>

          <div class="about__highlights reveal reveal-delay-4">
            <div class="about__highlight">
              <div class="about__highlight-icon">📚</div>
              <div class="about__highlight-title">Educational Publishing</div>
              <div class="about__highlight-text">KG through Grade 12 across MENA, serving 500k+ learners</div>
            </div>
            <div class="about__highlight">
              <div class="about__highlight-icon">🎨</div>
              <div class="about__highlight-title">Brand Design</div>
              <div class="about__highlight-text">Visual identities for publishers, EdTech startups, and institutions</div>
            </div>
            <div class="about__highlight">
              <div class="about__highlight-icon">📱</div>
              <div class="about__highlight-title">Flutter Development</div>
              <div class="about__highlight-text">Cross-platform apps for Android, iOS, and web</div>
            </div>
            <div class="about__highlight">
              <div class="about__highlight-icon">🖥️</div>
              <div class="about__highlight-title">UI/UX Design</div>
              <div class="about__highlight-text">User-centered digital experiences for complex systems</div>
            </div>
          </div>

          <div class="reveal reveal-delay-5">
            <a href="#contact" class="btn btn-primary">Work With Me →</a>
          </div>
        </div>

      </div>
    </div>
  </section>

  <div class="section-divider"></div>

  <!-- ============================================================
       SERVICES SECTION
  ============================================================ -->
  <section class="section" id="services">
    <div class="container">
      <div style="text-align:center;margin-bottom:64px;">
        <div class="label reveal" style="justify-content:center;">What I Do</div>
        <h2 class="heading-lg reveal reveal-delay-1" style="margin-top:16px;">
          Services &amp; <span class="text-gradient">Expertise</span>
        </h2>
        <p class="reveal reveal-delay-2" style="font-size:17px;color:var(--text-secondary);max-width:520px;margin:16px auto 0;">
          A comprehensive suite of creative and technical services, from educational content design to production-ready applications.
        </p>
      </div>

      <div class="services-grid">

        <div class="service-card reveal">
          <div class="service-card__icon" style="background:rgba(108,99,255,0.12);">📚</div>
          <h3 class="service-card__title">Educational Publishing</h3>
          <p class="service-card__desc">End-to-end design for educational materials that are visually engaging, pedagogically sound, and print-ready.</p>
          <ul class="service-card__list">
            <li class="service-card__list-item">Textbooks &amp; Workbooks (KG–Grade 12)</li>
            <li class="service-card__list-item">Children's Storybooks &amp; Illustrations</li>
            <li class="service-card__list-item">Book Cover Design</li>
            <li class="service-card__list-item">Activity Books &amp; Printables</li>
            <li class="service-card__list-item">Educational Infographics</li>
          </ul>
        </div>

        <div class="service-card reveal reveal-delay-1">
          <div class="service-card__icon" style="background:rgba(255,107,157,0.12);">🎨</div>
          <h3 class="service-card__title">Branding &amp; Visual Identity</h3>
          <p class="service-card__desc">Strategic brand design that communicates authority, builds trust, and stands out in competitive markets.</p>
          <ul class="service-card__list">
            <li class="service-card__list-item">Logo &amp; Brand Identity Systems</li>
            <li class="service-card__list-item">Brand Guidelines &amp; Style Guides</li>
            <li class="service-card__list-item">Packaging &amp; Marketing Materials</li>
            <li class="service-card__list-item">Social Media Design Systems</li>
            <li class="service-card__list-item">Signage &amp; Environmental Design</li>
          </ul>
        </div>

        <div class="service-card reveal reveal-delay-2">
          <div class="service-card__icon" style="background:rgba(0,212,170,0.12);">🖥️</div>
          <h3 class="service-card__title">UI/UX Design</h3>
          <p class="service-card__desc">User-centered digital experiences that balance aesthetics with functionality and measurable outcomes.</p>
          <ul class="service-card__list">
            <li class="service-card__list-item">Mobile App Design</li>
            <li class="service-card__list-item">Web Platform Design</li>
            <li class="service-card__list-item">Design Systems &amp; Component Libraries</li>
            <li class="service-card__list-item">Prototyping &amp; Usability Testing</li>
            <li class="service-card__list-item">Accessibility-First Design</li>
          </ul>
        </div>

        <div class="service-card reveal reveal-delay-1">
          <div class="service-card__icon" style="background:rgba(108,99,255,0.12);">📱</div>
          <h3 class="service-card__title">Flutter Development</h3>
          <p class="service-card__desc">High-performance cross-platform apps from concept to App Store — designed and built by the same hand.</p>
          <ul class="service-card__list">
            <li class="service-card__list-item">Android &amp; iOS Apps</li>
            <li class="service-card__list-item">Flutter Web Applications</li>
            <li class="service-card__list-item">Educational App Development</li>
            <li class="service-card__list-item">Laravel Backend Integration</li>
            <li class="service-card__list-item">App Store Submission &amp; Maintenance</li>
          </ul>
        </div>

        <div class="service-card reveal reveal-delay-2">
          <div class="service-card__icon" style="background:rgba(255,107,157,0.12);">🎓</div>
          <h3 class="service-card__title">Creative Direction</h3>
          <p class="service-card__desc">Strategic creative leadership for publishers, institutions, and startups navigating complex visual challenges.</p>
          <ul class="service-card__list">
            <li class="service-card__list-item">Publishing Art Direction</li>
            <li class="service-card__list-item">Curriculum Visual Standards</li>
            <li class="service-card__list-item">Design Team Mentorship</li>
            <li class="service-card__list-item">Brand Audit &amp; Strategy</li>
            <li class="service-card__list-item">Content Design Consulting</li>
          </ul>
        </div>

        <div class="service-card reveal reveal-delay-3">
          <div class="service-card__icon" style="background:rgba(0,212,170,0.12);">✨</div>
          <h3 class="service-card__title">3D &amp; Illustration</h3>
          <p class="service-card__desc">Custom visual assets that bring educational content and brand narratives to life with depth and character.</p>
          <ul class="service-card__list">
            <li class="service-card__list-item">Educational Character Illustration</li>
            <li class="service-card__list-item">Blender 3D Modeling &amp; Renders</li>
            <li class="service-card__list-item">Icon &amp; Icon Set Design</li>
            <li class="service-card__list-item">Infographic Illustration</li>
            <li class="service-card__list-item">Custom Typefaces &amp; Lettering</li>
          </ul>
        </div>

      </div>
    </div>
  </section>

  <div class="section-divider"></div>

  <!-- ============================================================
       SKILLS SECTION
  ============================================================ -->
  <section class="section skills-section" id="skills">
    <div class="container">
      <div class="skills-inner">
        <div class="skills-content">
          <div>
            <div class="label reveal">Toolset</div>
            <h2 class="heading-lg reveal reveal-delay-1" style="margin-top:16px;">
              Tools &amp; <span class="text-gradient">Technologies</span>
            </h2>
          </div>
          <p class="reveal reveal-delay-2" style="font-size:17px;color:var(--text-secondary);line-height:1.7;">
            Mastery across the full creative and technical spectrum — from print design tools to modern development frameworks. Every tool chosen deliberately to serve the work.
          </p>
          <div class="reveal reveal-delay-3" style="display:flex;flex-direction:column;gap:16px;">
            <div style="padding:24px;border-radius:var(--radius-lg);background:var(--bg-card);border:1px solid var(--border-subtle);">
              <div style="font-family:var(--font-display);font-size:14px;font-weight:700;margin-bottom:8px;">Design Expertise</div>
              <div style="font-size:13px;color:var(--text-muted);line-height:1.7;">Educational publishing, brand systems, UI/UX, illustration, and creative direction — each with 5+ years of applied expertise.</div>
            </div>
            <div style="padding:24px;border-radius:var(--radius-lg);background:var(--bg-card);border:1px solid var(--border-subtle);">
              <div style="font-family:var(--font-display);font-size:14px;font-weight:700;margin-bottom:8px;">Development Fluency</div>
              <div style="font-size:13px;color:var(--text-muted);line-height:1.7;">Flutter and Dart for cross-platform mobile, Laravel for backend services, and VS Code as the primary development environment.</div>
            </div>
          </div>
        </div>

        <div>
          <div class="skills-grid reveal reveal-delay-2">
            <div class="skill-item"><div class="skill-item__icon">🎭</div><div class="skill-item__name">Illustrator</div></div>
            <div class="skill-item"><div class="skill-item__icon">🖼️</div><div class="skill-item__name">Photoshop</div></div>
            <div class="skill-item"><div class="skill-item__icon">📄</div><div class="skill-item__name">InDesign</div></div>
            <div class="skill-item"><div class="skill-item__icon">🎨</div><div class="skill-item__name">Figma</div></div>
            <div class="skill-item"><div class="skill-item__icon">💙</div><div class="skill-item__name">Flutter</div></div>
            <div class="skill-item"><div class="skill-item__icon">🎯</div><div class="skill-item__name">Dart</div></div>
            <div class="skill-item"><div class="skill-item__icon">⚡</div><div class="skill-item__name">Laravel</div></div>
            <div class="skill-item"><div class="skill-item__icon">💻</div><div class="skill-item__name">VS Code</div></div>
            <div class="skill-item"><div class="skill-item__icon">🔮</div><div class="skill-item__name">Blender</div></div>
            <div class="skill-item"><div class="skill-item__icon">🎪</div><div class="skill-item__name">UI/UX</div></div>
            <div class="skill-item"><div class="skill-item__icon">🏗️</div><div class="skill-item__name">Design Systems</div></div>
            <div class="skill-item"><div class="skill-item__icon">🌟</div><div class="skill-item__name">Creative Direction</div></div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <div class="section-divider"></div>

  <!-- ============================================================
       PROCESS SECTION
  ============================================================ -->
  <section class="section" id="process">
    <div class="container">
      <div style="text-align:center;margin-bottom:80px;">
        <div class="label reveal" style="justify-content:center;">How I Work</div>
        <h2 class="heading-lg reveal reveal-delay-1" style="margin-top:16px;">
          The Creative <span class="text-gradient">Process</span>
        </h2>
        <p class="reveal reveal-delay-2" style="font-size:17px;color:var(--text-secondary);max-width:480px;margin:16px auto 0;">
          A structured yet flexible workflow refined over 8 years of design and development practice.
        </p>
      </div>

      <div class="process-steps">
        <div class="process-step reveal">
          <div class="process-step__number">
            <div class="process-step__num">01</div>
            <div class="process-step__icon">🔍</div>
          </div>
          <div class="process-step__title">Discover</div>
          <div class="process-step__desc">Deep dive into your goals, audience, and context</div>
        </div>
        <div class="process-step reveal reveal-delay-1">
          <div class="process-step__number">
            <div class="process-step__num">02</div>
            <div class="process-step__icon">📊</div>
          </div>
          <div class="process-step__title">Research</div>
          <div class="process-step__desc">Competitive analysis and pedagogical insights</div>
        </div>
        <div class="process-step reveal reveal-delay-2">
          <div class="process-step__number">
            <div class="process-step__num">03</div>
            <div class="process-step__icon">💡</div>
          </div>
          <div class="process-step__title">Concept</div>
          <div class="process-step__desc">Ideation, moodboards, and creative directions</div>
        </div>
        <div class="process-step reveal reveal-delay-3">
          <div class="process-step__number">
            <div class="process-step__num">04</div>
            <div class="process-step__icon">✏️</div>
          </div>
          <div class="process-step__title">Design</div>
          <div class="process-step__desc">High-fidelity design with meticulous craft</div>
        </div>
        <div class="process-step reveal reveal-delay-4">
          <div class="process-step__number">
            <div class="process-step__num">05</div>
            <div class="process-step__icon">🔧</div>
          </div>
          <div class="process-step__title">Refine</div>
          <div class="process-step__desc">Iterative feedback cycles and polish</div>
        </div>
        <div class="process-step reveal reveal-delay-5">
          <div class="process-step__number">
            <div class="process-step__num">06</div>
            <div class="process-step__icon">🚀</div>
          </div>
          <div class="process-step__title">Deliver</div>
          <div class="process-step__desc">Print-ready files, production builds, or app launch</div>
        </div>
      </div>
    </div>
  </section>

  <div class="section-divider"></div>

  <!-- ============================================================
       TESTIMONIALS SECTION
  ============================================================ -->
  <section class="section" id="testimonials" style="background:var(--bg-secondary);">
    <div class="container">
      <div style="text-align:center;margin-bottom:64px;">
        <div class="label reveal" style="justify-content:center;">Client Voices</div>
        <h2 class="heading-lg reveal reveal-delay-1" style="margin-top:16px;">
          What Clients <span class="text-gradient">Say</span>
        </h2>
      </div>

      <div class="testimonials-wrapper reveal">
        <div class="testimonials-track" id="testimonialsTrack">

          <div class="testimonial-card">
            <div class="testimonial-card__stars">★★★★★</div>
            <p class="testimonial-card__quote">
              "Mahmoud transformed our entire curriculum series into something genuinely beautiful. His understanding of both pedagogy and design is rare — every page feels intentional and inviting for students."
            </p>
            <div class="testimonial-card__author">
              <div class="testimonial-card__avatar" style="background:linear-gradient(135deg,#6c63ff,#ff6b9d);">SA</div>
              <div>
                <div class="testimonial-card__name">Sara Al-Rashidi</div>
                <div class="testimonial-card__role">Publishing Director, Horizon Education Group</div>
              </div>
            </div>
          </div>

          <div class="testimonial-card">
            <div class="testimonial-card__stars">★★★★★</div>
            <p class="testimonial-card__quote">
              "The brand identity Mahmoud created for EduNova set us apart in a crowded market. His strategic thinking combined with stunning execution gave us a brand that truly reflects our mission."
            </p>
            <div class="testimonial-card__author">
              <div class="testimonial-card__avatar" style="background:linear-gradient(135deg,#11998e,#38ef7d);">KM</div>
              <div>
                <div class="testimonial-card__name">Khalid Mansour</div>
                <div class="testimonial-card__role">CEO, EduNova Technologies</div>
              </div>
            </div>
          </div>

          <div class="testimonial-card">
            <div class="testimonial-card__stars">★★★★★</div>
            <p class="testimonial-card__quote">
              "Working with Mahmoud on our Flutter app was seamless. He designed and built the entire product — from UI mockups to App Store submission. Truly a one-of-a-kind creative developer."
            </p>
            <div class="testimonial-card__author">
              <div class="testimonial-card__avatar" style="background:linear-gradient(135deg,#f7971e,#ffd200);">LH</div>
              <div>
                <div class="testimonial-card__name">Laila Hassan</div>
                <div class="testimonial-card__role">Product Manager, LearnPath</div>
              </div>
            </div>
          </div>

          <div class="testimonial-card">
            <div class="testimonial-card__stars">★★★★★</div>
            <p class="testimonial-card__quote">
              "Our children's book series exceeded every expectation. Mahmoud's illustrations are magical — warm, culturally authentic, and exactly what young readers connect with. The series sold out in three weeks."
            </p>
            <div class="testimonial-card__author">
              <div class="testimonial-card__avatar" style="background:linear-gradient(135deg,#c94b4b,#4b134f);">NF</div>
              <div>
                <div class="testimonial-card__name">Nadia Farouk</div>
                <div class="testimonial-card__role">Head of Content, Starlight Publishers</div>
              </div>
            </div>
          </div>

        </div>
      </div>

      <div class="testimonials-nav reveal">
        <button class="testimonials-btn" id="testimonialsPrev" aria-label="Previous testimonial">←</button>
        <div class="testimonials-dots" id="testimonialsDots">
          <div class="testimonials-dot active"></div>
          <div class="testimonials-dot"></div>
          <div class="testimonials-dot"></div>
        </div>
        <button class="testimonials-btn" id="testimonialsNext" aria-label="Next testimonial">→</button>
      </div>
    </div>
  </section>

  <div class="section-divider"></div>

  <!-- ============================================================
       BLOG / INSIGHTS SECTION
  ============================================================ -->
  <section class="section" id="insights">
    <div class="container">
      <div class="work-header">
        <div>
          <div class="label reveal">Insights</div>
          <h2 class="heading-lg reveal reveal-delay-1" style="margin-top:16px;">
            Articles &amp; <span class="text-gradient">Thinking</span>
          </h2>
        </div>
        <a href="#" class="btn btn-outline reveal reveal-delay-2">View All Articles</a>
      </div>

      <div class="blog-grid">

        <div class="blog-card reveal">
          <div class="blog-card__thumb" style="background:linear-gradient(135deg,#1a1a2e,#16213e);">📚</div>
          <div class="blog-card__body">
            <div class="blog-card__category">Educational Design</div>
            <h3 class="blog-card__title">Why Textbook Typography Shapes How Children Learn</h3>
            <p class="blog-card__excerpt">The typefaces, leading, and hierarchy inside a Grade 3 science book aren't arbitrary — they're learning architecture that shapes comprehension and engagement.</p>
            <div class="blog-card__meta">
              <span>8 min read · May 2026</span>
              <span class="blog-card__read-more">Read →</span>
            </div>
          </div>
        </div>

        <div class="blog-card reveal reveal-delay-1">
          <div class="blog-card__thumb" style="background:linear-gradient(135deg,#0052d4,#4364f7);">📱</div>
          <div class="blog-card__body">
            <div class="blog-card__category">Flutter Development</div>
            <h3 class="blog-card__title">Designing and Building Your Own App: A Designer's Guide to Flutter</h3>
            <p class="blog-card__excerpt">How I bridge the gap between Figma mockups and production Flutter code — and why designers who code have an unfair advantage.</p>
            <div class="blog-card__meta">
              <span>12 min read · April 2026</span>
              <span class="blog-card__read-more">Read →</span>
            </div>
          </div>
        </div>

        <div class="blog-card reveal reveal-delay-2">
          <div class="blog-card__thumb" style="background:linear-gradient(135deg,#2d1b69,#553c9a);">🎨</div>
          <div class="blog-card__body">
            <div class="blog-card__category">Brand Design</div>
            <h3 class="blog-card__title">Building Brand Systems for EdTech Startups That Actually Scale</h3>
            <p class="blog-card__excerpt">Most EdTech brands fail at scale because they were designed for one context. Here's how to build a visual identity that grows with your product.</p>
            <div class="blog-card__meta">
              <span>10 min read · March 2026</span>
              <span class="blog-card__read-more">Read →</span>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <div class="section-divider"></div>

  <!-- ============================================================
       CONTACT SECTION
  ============================================================ -->
  <section class="section contact-section" id="contact">
    <div class="container">
      <div class="contact-inner">

        <div class="contact-info">
          <div>
            <div class="label reveal">Get In Touch</div>
            <h2 class="contact-cta-title reveal reveal-delay-1" style="margin-top:16px;">
              Let's Build<br>Something<br><span class="text-gradient">Remarkable</span>
            </h2>
          </div>

          <p class="reveal reveal-delay-2" style="font-size:16px;color:var(--text-secondary);line-height:1.7;">
            Whether you're a publisher looking for a curriculum design partner, a startup building an EdTech brand, or a team that needs a Flutter developer who thinks in design — let's talk.
          </p>

          <div class="contact-links reveal reveal-delay-3">
            <a class="contact-link" href="mailto:mahmoud@elgazar.design">
              <div class="contact-link__icon">📧</div>
              <div>
                <div class="contact-link__label">Email</div>
                <div class="contact-link__value">mahmoud@elgazar.design</div>
              </div>
            </a>
            <a class="contact-link" href="[linkedin.com](https://linkedin.com/in/mahmoudelgazar)" target="_blank" rel="noopener">
              <div class="contact-link__icon">💼</div>
              <div>
                <div class="contact-link__label">LinkedIn</div>
                <div class="contact-link__value">/in/mahmoudelgazar</div>
              </div>
            </a>
            <a class="contact-link" href="[behance.net](https://behance.net/mahmoudelgazar)" target="_blank" rel="noopener">
              <div class="contact-link__icon">🎨</div>
              <div>
                <div class="contact-link__label">Behance</div>
                <div class="contact-link__value">behance.net/mahmoudelgazar</div>
              </div>
            </a>
            <a class="contact-link" href="[dribbble.com](https://dribbble.com/mahmoudelgazar)" target="_blank" rel="noopener">
              <div class="contact-link__icon">🏀</div>
              <div>
                <div class="contact-link__label">Dribbble</div>
                <div class="contact-link__value">dribbble.com/mahmoudelgazar</div>
              </div>
            </a>
            <a class="contact-link" href="[github.com](https://github.com/mahmoudelgazar)" target="_blank" rel="noopener">
              <div class="contact-link__icon">💻</div>
              <div>
                <div class="contact-link__label">GitHub</div>
                <div class="contact-link__value">github.com/mahmoudelgazar</div>
              </div>
            </a>
            <a class="contact-link" href="[wa.me](https://wa.me/1234567890)" target="_blank" rel="noopener">
              <div class="contact-link__icon">💬</div>
              <div>
                <div class="contact-link__label">WhatsApp</div>
                <div class="contact-link__value">Available for quick questions</div>
              </div>
            </a>
          </div>
        </div>

        <!-- Contact Form -->
        <div class="reveal reveal-delay-2">
          <form class="contact-form" id="contactForm">
            <div class="form-row">
              <div class="form-group">
                <label for="firstName">First Name</label>
                <input type="text" id="firstName" placeholder="Sara" required />
              </div>
              <div class="form-group">
                <label for="lastName">Last Name</label>
                <input type="text" id="lastName" placeholder="Al-Rashidi" required />
              </div>
            </div>
            <div class="form-group">
              <label for="email">Email</label>
              <input type="email" id="email" placeholder="sara@company.com" required />
            </div>
            <div class="form-group">
              <label for="service">I'm interested in</label>
              <select id="service">
                <option value="">Select a service…</option>
                <option>Educational Publishing Design</option>
                <option>Children's Books &amp; Illustration</option>
                <option>Branding &amp; Visual Identity</option>
                <option>UI/UX Design</option>
                <option>Flutter Development</option>
                <option>Creative Direction</option>
                <option>Something Else</option>
              </select>
            </div>
            <div class="form-group">
              <label for="message">Tell me about your project</label>
              <textarea id="message" placeholder="Describe your project, timeline, and goals…" required></textarea>
            </div>
            <button type="submit" class="btn btn-primary" style="width:100%;justify-content:center;padding:16px;">
              Send Message →
            </button>
          </form>
        </div>

      </div>
    </div>
  </section>

  <!-- ============================================================
       FOOTER
  ============================================================ -->
  <footer class="footer">
    <div class="container">
      <div class="footer-inner">

        <div class="footer__brand">
          <a href="#" class="nav__logo">
            <div class="nav__logo-mark">ME</div>
            <span>Mahmoud Elgazar</span>
          </a>
          <p class="footer__tagline">
            Multidisciplinary Creative Designer bridging educational publishing, brand design, and Flutter development.
          </p>
          <div class="footer__social">
            <a class="footer__social-link" href="[linkedin.com](https://linkedin.com/in/mahmoudelgazar)" target="_blank" rel="noopener" aria-label="LinkedIn">in</a>
            <a class="footer__social-link" href="[behance.net](https://behance.net/mahmoudelgazar)" target="_blank" rel="noopener" aria-label="Behance">Be</a>
            <a class="footer__social-link" href="[dribbble.com](https://dribbble.com/mahmoudelgazar)" target="_blank" rel="noopener" aria-label="Dribbble">Dr</a>
            <a class="footer__social-link" href="[github.com](https://github.com/mahmoudelgazar)" target="_blank" rel="noopener" aria-label="GitHub">GH</a>
          </div>
        </div>

        <div>
          <div class="footer__col-title">Work</div>
          <ul class="footer__col-links">
            <li><a class="footer__col-link" href="#work">Educational Books</a></li>
            <li><a class="footer__col-link" href="#work">Children's Stories</a></li>
            <li><a class="footer__col-link" href="#work">Branding</a></li>
            <li><a class="footer__col-link" href="#work">UI/UX Projects</a></li>
            <li><a class="footer__col-link" href="#work">Flutter Apps</a></li>
          </ul>
        </div>

        <div>
          <div class="footer__col-title">Services</div>
          <ul class="footer__col-links">
            <li><a class="footer__col-link" href="#services">Publishing Design</a></li>
            <li><a class="footer__col-link" href="#services">Brand Identity</a></li>
            <li><a class="footer__col-link" href="#services">App Development</a></li>
            <li><a class="footer__col-link" href="#services">Creative Direction</a></li>
            <li><a class="footer__col-link" href="#services">3D &amp; Illustration</a></li>
          </ul>
        </div>

        <div>
          <div class="footer__col-title">Connect</div>
          <ul class="footer__col-links">
            <li><a class="footer__col-link" href="mailto:mahmoud@elgazar.design">Email</a></li>
            <li><a class="footer__col-link" href="#contact">Start a Project</a></li>
            <li><a class="footer__col-link" href="#insights">Articles</a></li>
            <li><a class="footer__col-link" href="#process">Process</a></li>
          </ul>
        </div>

      </div>

      <div class="footer__bottom">
        <span>© 2026 Mahmoud Elgazar. All rights reserved.</span>
        <span>Designed &amp; built with care in 2026.</span>
      </div>
    </div>
  </footer>

  <!-- ============================================================
       PROJECT MODAL
  ============================================================ -->
  <div class="modal-overlay" id="modalOverlay" onclick="closeModalOnOverlay(event)">
    <div class="modal" id="modal">
      <div class="modal__header" id="modalHeader">
        <button class="modal__close" onclick="closeModal()" aria-label="Close modal">✕</button>
      </div>
      <div class="modal__body" id="modalBody"></div>
    </div>
  </div>

  <!-- ============================================================
       JAVASCRIPT
  ============================================================ -->
  <script>
    // ============================================================
    // PROJECTS DATA
    // ============================================================
    const projects = [
      {
        emoji: '📚',
        gradient: 'linear-gradient(135deg,#1a1a2e,#16213e,#0f3460)',
        category: 'Educational Publishing',
        title: 'National Science Curriculum — Grade 5–9 Series',
        challenge: 'A national publisher needed a consistent, engaging, and print-ready design system for a 12-volume science curriculum that would serve 200,000+ students across six countries in the MENA region — in both Arabic and English.',
        process: 'I began by auditing existing curriculum materials and interviewing classroom teachers to understand how students actually interact with textbooks. From there I developed a modular grid system using InDesign that accommodated both RTL Arabic and LTR English layouts within a single unified design language.',
        thinking: 'The core design philosophy was "clarity with character" — every visual element (margin size, heading hierarchy, callout styles, diagram language) was designed to reduce cognitive load while maintaining enough visual interest to keep students engaged across 400+ pages per volume.',
        outcome: 'A complete 12-volume design system with 40+ reusable InDesign paragraph and character styles, 200+ custom educational illustrations, full bilingual layout standards, and press-ready files for large-format print.',
        impact: { stat1: '200K+', label1: 'Students Reached', stat2: '12', label2: 'Volumes Designed', stat3: '6', label3: 'Countries Distributed' },
        tags: ['InDesign', 'Illustrator', 'Educational Design', 'Bilingual']
      },
      {
        emoji: '🎨',
        gradient: 'linear-gradient(135deg,#2d1b69,#553c9a,#b185db)',
        category: 'Branding & Identity',
        title: 'EduNova — EdTech Brand Identity',
        challenge: 'EduNova was entering a crowded EdTech market with an ambitious mission to personalize K–12 learning. They needed a brand identity that felt trustworthy to schools, exciting to students, and credible to investors — simultaneously.',
        process: 'I ran a brand discovery workshop with the founding team to surface their core values and differentiation. From competitive audits and mood-boarding, I developed three distinct brand directions before refining the chosen direction into a complete visual system.',
        thinking: 'The final mark combines a stylized letter "E" with a branching learning path — expressing growth, possibility, and personalization. The color palette pairs a confident deep indigo (trust, intellect) with a warm electric violet (energy, creativity). Typography pairs Syne for display with Inter for interface legibility.',
        outcome: 'Logo, wordmark, icon suite, full color system, typography scale, motion guidelines, and a 60-page brand book — plus all social, pitch deck, and web templates.',
        impact: { stat1: '3×', label1: 'Funding Round Closed', stat2: '60pg', label2: 'Brand Book', stat3: '98%', label3: 'Stakeholder Approval' },
        tags: ['Illustrator', 'Figma', 'Brand Strategy', 'Motion']
      },
      {
        emoji: '🌟',
        gradient: 'linear-gradient(135deg,#11998e,#38ef7d)',
        category: "Children's Books",
        title: 'Starlight Stories — Illustrated Children\'s Series',
        challenge: 'Starlight Publishers wanted a 10-volume storybook series that authentically represented Arabic cultural heritage while appealing to modern children aged 4–8 across the Arab world and diaspora communities.',
        process: "I developed a custom character family rooted in regional cultural references — architecture, textiles, landscapes — while keeping illustration styles accessible and warm. Each book was structured around a value theme (courage, kindness, curiosity) reinforced through both narrative and visual storytelling.",
        thinking: 'The illustration style deliberately blended flat geometric forms (inspired by Islamic geometric art) with soft organic shapes and a warm, joyful palette. Every spread was designed to work as a standalone piece while building a coherent visual world across all 10 volumes.',
        outcome: '10 fully illustrated children\'s books with 30 spreads each, bilingual Arabic/English layouts, custom display typeface for chapter headings, and print-ready files for both hard and softcover editions.',
        impact: { stat1: '10', label1: 'Volumes Published', stat2: 'Sold Out', label2: 'First Print Run', stat3: '3wks', label3: 'Time to Sell Out' },
        tags: ['Illustration', 'InDesign', "Children's Books", 'Bilingual']
      },
      {
        emoji: '📱',
        gradient: 'linear-gradient(135deg,#0052d4,#4364f7,#6fb1fc)',
        category: 'Flutter Development',
        title: 'LearnPath — Student Learning App',
        challenge: 'LearnPath needed a cross-platform learning app serving K–12 students with adaptive learning paths, progress tracking, and offline content access — designed and delivered within a 5-month window.',
        process: 'I handled both design and development. After wireframing and high-fidelity prototyping in Figma, I built the entire app in Flutter with a Laravel REST API backend. The adaptive learning algorithm was developed in close collaboration with the pedagogical team.',
        thinking: 'The UX was centered on reducing friction for young learners — clear progress indicators, micro-rewards, and zero-ambiguity navigation. The design system used large tap targets (minimum 48px), high contrast ratios (WCAG AA), and calm color transitions to prevent cognitive overload.',
        outcome: 'A fully functional cross-platform app (Android, iOS, Web) with 200+ learning modules, offline mode, gamified progress system, parent dashboard, and Arabic/English localization.',
        impact: { stat1: '4.8★', label1: 'App Store Rating', stat2: '15K+', label2: 'Active Users', stat3: '92%', label3: 'Lesson Completion Rate' },
        tags: ['Flutter', 'Dart', 'Figma', 'Laravel', 'UX']
      },
      {
        emoji: '🖥️',
        gradient: 'linear-gradient(135deg,#f7971e,#ffd200)',
        category: 'UI/UX Design',
        title: 'EduDash — School Administration Platform',
        challenge: 'A growing school network needed a unified admin platform to manage students, teachers, timetables, assessments, and parent communications — replacing five disconnected spreadsheet-based systems.',
        process: 'I conducted contextual inquiry sessions with school administrators and teachers across three campuses to map pain points and workflow gaps. From 40+ hours of observation and interviews, I synthesized a task hierarchy and information architecture before any visual design began.',
        thinking: 'The key insight was that admins needed "glanceable intelligence" — critical information visible at a glance, with drill-down paths that matched their mental models rather than database structures. I created a comprehensive design system with 180+ components fully documented in Figma.',
        outcome: 'A complete, developer-ready design system with responsive layouts for desktop and tablet, a Figma component library, interaction prototypes, and a handoff spec document.',
        impact: { stat1: '65%', label1: 'Admin Time Saved', stat2: '180+', label2: 'Components Designed', stat3: '3', label3: 'Campuses Deployed' },
        tags: ['Figma', 'UI/UX', 'Design Systems', 'Accessibility']
      },
      {
        emoji: '📝',
        gradient: 'linear-gradient(135deg,#c94b4b,#4b134f)',
        category: 'Printables & Materials',
        title: 'Activity Book Collection — KG Series',
        challenge: 'A curriculum development company needed a scalable system for producing high-quality activity books for kindergarten learners — 50+ titles per year — while maintaining consistent quality and fast turnaround times.',
        process: 'I designed a master template system in InDesign with 80+ reusable activity page layouts covering tracing, coloring, matching, cutting, and puzzle activities. Each template was built with parametric margins and flexible content zones to allow rapid customization.',
        thinking: 'Kindergarten activity books demand a very specific design language: large, round letterforms (easier for small hands to trace), high-contrast outlines for coloring, tactile visual cues, and playful but non-distracting illustration styles. Every design decision was tested against developmental appropriateness benchmarks.',
        outcome: '80+ master page templates, 50 unique activity books, a custom illustration library with 500+ child-friendly icons and characters, and full print documentation for various paper formats.',
        impact: { stat1: '50+', label1: 'Books Produced', stat2: '500+', label2: 'Custom Illustrations', stat3: '3×', label3: 'Faster Production' },
        tags: ['InDesign', 'Illustrator', 'KG Design', 'Print']
      }
    ];

    // ============================================================
    // LOADING SCREEN
    // ============================================================
    window.addEventListener('load', () => {
      setTimeout(() => {
        document.getElementById('loading').classList.add('done');
      }, 1800);
    });

    // ============================================================
    // CUSTOM CURSOR
    // ============================================================
    const cursor = document.getElementById('cursor');
    const cursorFollower = document.getElementById('cursorFollower');
    let mouseX = 0, mouseY = 0;
    let followerX = 0, followerY = 0;

    document.addEventListener('mousemove', (e) => {
      mouseX = e.clientX;
      mouseY = e.clientY;
      cursor.style.left = mouseX + 'px';
      cursor.style.top = mouseY + 'px';
    });

    function animateFollower() {
      followerX += (mouseX - followerX) * 0.12;
      followerY += (mouseY - followerY) * 0.12;
      cursorFollower.style.left = followerX + 'px';
      cursorFollower.style.top = followerY + 'px';
      requestAnimationFrame(animateFollower);
    }
    animateFollower();

    document.querySelectorAll('a, button, .project-card, .service-card, .skill-item, .blog-card').forEach(el => {
      el.addEventListener('mouseenter', () => {
        cursor.classList.add('hover');
        cursorFollower.classList.add('hover');
      });
      el.addEventListener('mouseleave', () => {
        cursor.classList.remove('hover');
        cursorFollower.classList.remove('hover');
      });
    });

    // ============================================================
    // NAVIGATION — SCROLL BEHAVIOR
    // ============================================================
    const nav = document.getElementById('nav');
    let lastScroll = 0;

    window.addEventListener('scroll', () => {
      const currentScroll = window.scrollY;
      if (currentScroll > 60) {
        nav.classList.add('scrolled');
      } else {
        nav.classList.remove('scrolled');
      }
      lastScroll = currentScroll;

      // Active nav link
      const sections = ['hero', 'work', 'about', 'services', 'skills', 'process', 'contact'];
      let current = '';
      sections.forEach(id => {
        const section = document.getElementById(id);
        if (section && window.scrollY >= section.offsetTop - 120) {
          current = id;
        }
      });
      document.querySelectorAll('.nav__link').forEach(link => {
        link.classList.remove('active');
        if (link.getAttribute('href') === `#${current}`) {
          link.classList.add('active');
        }
      });
    });

    // ============================================================
    // MOBILE MENU
    // ============================================================
    const hamburger = document.getElementById('hamburger');
    const mobileMenu = document.getElementById('mobileMenu');
    const mobileMenuClose = document.getElementById('mobileMenuClose');

    hamburger.addEventListener('click', () => {
      mobileMenu.classList.add('open');
      document.body.style.overflow = 'hidden';
    });

    function closeMobileMenu() {
      mobileMenu.classList.remove('open');
      document.body.style.overflow = '';
    }

    mobileMenuClose.addEventListener('click', closeMobileMenu);

    // ============================================================
    // THEME TOGGLE
    // ============================================================
    const themeToggle = document.getElementById('themeToggle');
    let isDark = true;

    themeToggle.addEventListener('click', () => {
      document.body.classList.add('theme-transitioning');
      isDark = !isDark;
      document.documentElement.setAttribute('data-theme', isDark ? 'dark' : 'light');
      themeToggle.textContent = isDark ? '☀️' : '🌙';
      setTimeout(() => document.body.classList.remove('theme-transitioning'), 400);
    });

    // ============================================================
    // SCROLL REVEAL
    // ============================================================
    const revealObserver = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
        }
      });
    }, { threshold: 0.1, rootMargin: '0px 0px -40px 0px' });

    document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));

    // ============================================================
    // COUNTER ANIMATION
    // ============================================================
    function animateCounter(el, target, suffix = '') {
      const duration = 1800;
      const start = performance.now();
      const update = (time) => {
        const elapsed = time - start;
        const progress = Math.min(elapsed / duration, 1);
        const eased = 1 - Math.pow(1 - progress, 3);
        el.textContent = Math.round(eased * target) + suffix;
        if (progress < 1) requestAnimationFrame(update);
        else el.textContent = target + suffix;
      };
      requestAnimationFrame(update);
    }

    const counterObserver = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          const el = entry.target;
          const target = parseInt(el.dataset.count);
          const suffix = el.dataset.suffix || '';
          animateCounter(el, target, suffix);
          counterObserver.unobserve(el);
        }
      });
    }, { threshold: 0.5 });

    document.querySelectorAll('[data-count]').forEach(el => counterObserver.observe(el));

    // ============================================================
    // PROJECT FILTERS
    // ============================================================
    const filterBtns = document.querySelectorAll('.work-filter');
    const projectCards = document.querySelectorAll('.project-card');

    filterBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        filterBtns.forEach(b => b.classList.remove('active'));
        btn.classList.add('active');

        const filter = btn.dataset.filter;
        projectCards.forEach(card => {
          const category = card.dataset.category;
          const matches = filter === 'all' || category === filter;
          card.style.transition = 'opacity 0.3s ease, transform 0.3s ease';
          if (matches) {
            card.style.opacity = '1';
            card.style.transform = '';
            card.style.pointerEvents = '';
          } else {
            card.style.opacity = '0.25';
            card.style.transform = 'scale(0.97)';
            card.style.pointerEvents = 'none';
          }
        });
      });
    });

    // ============================================================
    // MODAL
    // ============================================================
    function openModal(index) {
      const p = projects[index];
      const overlay = document.getElementById('modalOverlay');
      const header = document.getElementById('modalHeader');
      const body = document.getElementById('modalBody');

      header.style.background = p.gradient;
      header.querySelector('.modal__close') || null;
      // Re-inject emoji and close button
      header.innerHTML = `
        <span style="font-size:80px;position:relative;z-index:1;">${p.emoji}</span>
        <button class="modal__close" onclick="closeModal()" aria-label="Close modal">✕</button>
      `;

      body.innerHTML = `
        <div class="modal__category">${p.category}</div>
        <h2 class="modal__title">${p.title}</h2>

        <div class="modal__section-title">🎯 The Challenge</div>
        <p class="modal__text">${p.challenge}</p>

        <div class="modal__section-title">⚙️ Process &amp; Approach</div>
        <p class="modal__text">${p.process}</p>

        <div class="modal__section-title">💡 Design Thinking</div>
        <p class="modal__text">${p.thinking}</p>

        <div class="modal__section-title">✅ Final Outcome</div>
        <p class="modal__text">${p.outcome}</p>

        <div class="modal__impact-grid">
          <div class="modal__impact-item">
            <div class="modal__impact-num">${p.impact.stat1}</div>
            <div class="modal__impact-label">${p.impact.label1}</div>
          </div>
          <div class="modal__impact-item">
            <div class="modal__impact-num">${p.impact.stat2}</div>
            <div class="modal__impact-label">${p.impact.label2}</div>
          </div>
          <div class="modal__impact-item">
            <div class="modal__impact-num">${p.impact.stat3}</div>
            <div class="modal__impact-label">${p.impact.label3}</div>
          </div>
        </div>

        <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:28px;">
          ${p.tags.map(t => `<span class="badge">${t}</span>`).join('')}
        </div>
      `;

      overlay.classList.add('open');
      document.body.style.overflow = 'hidden';
    }

    function closeModal() {
      document.getElementById('modalOverlay').classList.remove('open');
      document.body.style.overflow = '';
    }

    function closeModalOnOverlay(e) {
      if (e.target === document.getElementById('modalOverlay')) closeModal();
    }

    document.addEventListener('keydown', e => {
      if (e.key === 'Escape') closeModal();
    });

    // ============================================================
    // TESTIMONIALS CAROUSEL
    // ============================================================
    const testimonialsTrack = document.getElementById('testimonialsTrack');
    const dots = document.querySelectorAll('.testimonials-dot');
    let currentSlide = 0;
    const totalSlides = 3; // positions: 0, 1, 2

    function goToSlide(index) {
      currentSlide = Math.max(0, Math.min(index, totalSlides - 1));
      const cardWidth = testimonialsTrack.querySelector('.testimonial-card').offsetWidth + 24;
      testimonialsTrack.style.transform = `translateX(-${currentSlide * cardWidth}px)`;
      dots.forEach((dot, i) => dot.classList.toggle('active', i === currentSlide));
    }

    document.getElementById('testimonialsNext').addEventListener('click', () => {
      goToSlide(currentSlide + 1 > totalSlides - 1 ? 0 : currentSlide + 1);
    });

    document.getElementById('testimonialsPrev').addEventListener('click', () => {
      goToSlide(currentSlide - 1 < 0 ? totalSlides - 1 : currentSlide - 1);
    });

    dots.forEach((dot, i) => dot.addEventListener('click', () => goToSlide(i)));

    // Auto-advance testimonials
    let testimonialTimer = setInterval(() => goToSlide(currentSlide + 1 > totalSlides - 1 ? 0 : currentSlide + 1), 5000);
    testimonialsTrack.addEventListener('mouseenter', () => clearInterval(testimonialTimer));
    testimonialsTrack.addEventListener('mouseleave', () => {
      testimonialTimer = setInterval(() => goToSlide(currentSlide + 1 > totalSlides - 1 ? 0 : currentSlide + 1), 5000);
    });

    // ============================================================
    // CONTACT FORM
    // ============================================================
    document.getElementById('contactForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const btn = e.target.querySelector('button[type="submit"]');
      btn.textContent = '✓ Message Sent!';
      btn.style.background = 'var(--accent-tertiary)';
      btn.disabled = true;
      setTimeout(() => {
        btn.textContent = 'Send Message →';
        btn.style.background = '';
        btn.disabled = false;
        e.target.reset();
      }, 4000);
    });

    // ============================================================
    // SMOOTH SCROLL FOR ANCHOR LINKS
    // ============================================================
    document.querySelectorAll('a[href^="#"]').forEach(a => {
      a.addEventListener('click', (e) => {
        const target = document.querySelector(a.getAttribute('href'));
        if (target) {
          e.preventDefault();
          target.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }
      });
    });
  </script>

</body>
</html>
