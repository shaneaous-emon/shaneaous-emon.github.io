<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>@goldunhand · Druidry Tarot &amp; Spellwork</title>
  <meta
    name="description"
    content="Rooted in Celtic &amp; Druidic lore, natural cycles, and ethical intention, offering tarot consultations, themed spreads, and bespoke spellwork with QRIS issued upon order on X."
  />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,600&family=DM+Sans:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap"
    rel="stylesheet"
  />
  <style>
    :root {
      --bg-parchment: #F6F2E9;
      --surface-cream: #FBF9F4;
      --surface-moss: #EDE6D6;
      --surface-linen: #E4DBC7;
      --border-hairline: #D3C9B2;
      --forest: #1E3A2B;
      --forest-hover: #15291E;
      --ink: #19281F;
      --ink-muted: #46574C;
      --gold: #8E6D31;
      --burgundy: #6E2A35;
      --burgundy-hover: #572029;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      background-color: var(--bg-parchment);
      color: var(--ink);
      font-family: 'DM Sans', -apple-system, BlinkMacSystemFont, sans-serif;
      line-height: 1.65;
      -webkit-font-smoothing: antialiased;
    }

    h1, h2, h3, h4, .font-serif {
      font-family: 'Cormorant Garamond', Georgia, serif;
    }

    .font-mono-num {
      font-family: 'JetBrains Mono', monospace;
      font-variant-numeric: tabular-nums;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .container {
      width: 100%;
      max-width: 1180px;
      margin: 0 auto;
      padding: 0 1.25rem;
    }

    /* Sticky Navbar */
    .navbar {
      position: sticky;
      top: 0;
      z-index: 40;
      background-color: rgba(246, 242, 233, 0.94);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border-hairline);
    }

    .nav-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 4.25rem;
      gap: 1rem;
    }

    .brand-wordmark {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-size: 1.55rem;
      font-weight: 600;
      letter-spacing: 0.02em;
      color: var(--forest);
    }

    .nav-links {
      display: none;
      align-items: center;
      gap: 1.75rem;
      font-size: 0.92rem;
      color: var(--ink-muted);
    }

    .nav-links a:hover {
      color: var(--forest);
    }

    .nav-actions {
      display: none;
      align-items: center;
      gap: 0.75rem;
    }

    .mobile-toggle {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 2.5rem;
      height: 2.5rem;
      border: 1px solid var(--border-hairline);
      background: var(--surface-cream);
      color: var(--forest);
      border-radius: 0.375rem;
      cursor: pointer;
    }

    .mobile-drawer {
      display: none;
      border-top: 1px solid var(--border-hairline);
      background: var(--surface-cream);
      padding: 1rem 1.25rem 1.25rem;
    }

    .mobile-drawer.open {
      display: block;
    }

    .mobile-drawer a {
      display: block;
      padding: 0.55rem 0;
      color: var(--ink);
      border-bottom: 1px solid rgba(211, 201, 178, 0.45);
    }

    @media (min-width: 860px) {
      .nav-links, .nav-actions {
        display: flex;
      }
      .mobile-toggle, .mobile-drawer {
        display: none !important;
      }
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.45rem;
      padding: 0.72rem 1.35rem;
      font-size: 0.92rem;
      font-weight: 500;
      border-radius: 0.375rem;
      border: 1px solid transparent;
      cursor: pointer;
      transition: background-color 0.18s ease, border-color 0.18s ease, color 0.18s ease;
      white-space: nowrap;
    }

    .btn-primary {
      background-color: var(--forest);
      color: var(--surface-cream);
    }

    .btn-primary:hover {
      background-color: var(--forest-hover);
    }

    .btn-secondary {
      background-color: var(--surface-cream);
      color: var(--forest);
      border-color: var(--border-hairline);
    }

    .btn-secondary:hover {
      background-color: var(--surface-moss);
      border-color: var(--gold);
    }

    .btn-burgundy {
      background-color: var(--burgundy);
      color: var(--surface-cream);
    }

    .btn-burgundy:hover {
      background-color: var(--burgundy-hover);
    }

    .btn-sm {
      padding: 0.5rem 0.95rem;
      font-size: 0.85rem;
    }

    /* Typography helpers */
    .kicker {
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      color: var(--gold);
      font-weight: 600;
      margin: 0 0 0.55rem;
    }

    .section-heading {
      font-size: clamp(2rem, 4vw, 2.85rem);
      font-weight: 500;
      line-height: 1.12;
      color: var(--forest);
      margin: 0 0 0.85rem;
    }

    .section-intro {
      color: var(--ink-muted);
      font-size: 1rem;
      margin: 0;
      max-width: 62ch;
    }

    .section-pad {
      padding: 4.75rem 0;
    }

    .section-divider {
      border: 0;
      border-top: 1px solid var(--border-hairline);
      margin: 0;
    }

    /* Awen motif */
    .awen-divider {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 1rem;
      margin: 2.25rem 0 0;
      color: var(--gold);
    }

    .awen-divider::before,
    .awen-divider::after {
      content: "";
      flex: 1;
      height: 1px;
      background: var(--border-hairline);
    }

    /* Hero */
    .hero-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 2.5rem;
      align-items: center;
      padding: 3.5rem 0 2.5rem;
    }

    @media (min-width: 900px) {
      .hero-grid {
        grid-template-columns: 1.15fr 0.85fr;
        padding: 4.5rem 0 3rem;
      }
    }

    .hero-title {
      font-size: clamp(2.4rem, 5vw, 3.7rem);
      font-weight: 500;
      line-height: 1.07;
      color: var(--forest);
      margin: 0 0 1.15rem;
    }

    .hero-sub {
      font-size: 1.05rem;
      color: var(--ink-muted);
      margin: 0 0 1.75rem;
      max-width: 58ch;
    }

    .hero-ctas {
      display: flex;
      flex-wrap: wrap;
      gap: 0.85rem;
    }

    .media-frame {
      position: relative;
      border: 1px solid var(--border-hairline);
      background-color: var(--surface-moss);
      border-radius: 0.5rem;
      overflow: hidden;
    }

    .media-frame img {
      display: block;
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .hero-frame {
      aspect-ratio: 16 / 11;
    }

    .card-frame {
      aspect-ratio: 4 / 3;
    }

    .media-caption {
      font-size: 0.8rem;
      color: var(--ink-muted);
      padding: 0.65rem 0.9rem;
      background: var(--surface-cream);
      border-top: 1px solid var(--border-hairline);
    }

    /* Grounding Strip */
    .grounding-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1rem;
      margin-top: 1.5rem;
    }

    .grounding-item {
      background: var(--surface-cream);
      border: 1px solid var(--border-hairline);
      border-radius: 0.45rem;
      padding: 1.15rem 1.25rem;
    }

    .grounding-label {
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.09em;
      color: var(--gold);
      font-weight: 600;
    }

    .grounding-title {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-size: 1.3rem;
      font-weight: 600;
      color: var(--forest);
      margin: 0.2rem 0 0.4rem;
    }

    .grounding-copy {
      margin: 0;
      font-size: 0.9rem;
      color: var(--ink-muted);
    }

    /* Section Headers */
    .section-top {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: flex-end;
      gap: 1rem;
      margin-bottom: 2.25rem;
    }

    .right-note {
      font-size: 0.86rem;
      color: var(--ink-muted);
      border-left: 2px solid var(--gold);
      padding-left: 0.75rem;
    }

    /* Readings Columns */
    .readings-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 1.75rem;
    }

    @media (min-width: 900px) {
      .readings-grid {
        grid-template-columns: 1fr 1fr;
      }
    }

    .panel {
      background: var(--surface-cream);
      border: 1px solid var(--border-hairline);
      border-radius: 0.5rem;
      padding: 1.75rem;
      display: flex;
      flex-direction: column;
    }

    .panel-kicker {
      font-size: 0.76rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--burgundy);
      font-weight: 600;
    }

    .panel-title {
      font-size: 1.75rem;
      color: var(--forest);
      margin: 0.25rem 0 0.5rem;
    }

    .panel-desc {
      color: var(--ink-muted);
      font-size: 0.94rem;
      margin: 0 0 1.35rem;
    }

    .offering-row {
      border-top: 1px solid var(--border-hairline);
      padding: 1.05rem 0;
      display: flex;
      flex-direction: column;
      gap: 0.5rem;
    }

    .offering-top {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 1rem;
    }

    .offering-name {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-size: 1.35rem;
      font-weight: 600;
      color: var(--forest);
      margin: 0;
    }

    .price-tag {
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.88rem;
      font-weight: 500;
      color: var(--forest);
      background: var(--surface-moss);
      border: 1px solid var(--border-hairline);
      padding: 0.22rem 0.55rem;
      border-radius: 0.3rem;
      white-space: nowrap;
    }

    .offering-meta {
      font-size: 0.82rem;
      color: var(--gold);
      font-weight: 500;
    }

    .offering-copy {
      margin: 0;
      font-size: 0.91rem;
      color: var(--ink-muted);
    }

    .panel-footer-note {
      margin-top: auto;
      padding-top: 1.15rem;
      border-top: 1px solid var(--border-hairline);
      font-size: 0.85rem;
      color: var(--ink-muted);
    }

    /* Featured Highlight Banner */
    .featured-banner {
      background: var(--surface-moss);
      border: 1px solid var(--border-hairline);
      border-radius: 0.5rem;
      padding: 1.25rem 1.5rem;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      margin-bottom: 2rem;
    }

    /* Filter Tabs */
    .filter-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 1.75rem;
    }

    .tab-btn {
      padding: 0.5rem 0.95rem;
      font-size: 0.87rem;
      border-radius: 0.35rem;
      border: 1px solid var(--border-hairline);
      background: var(--surface-cream);
      color: var(--ink-muted);
      cursor: pointer;
      transition: all 0.16s ease;
    }

    .tab-btn:hover {
      color: var(--forest);
      border-color: var(--gold);
    }

    .tab-btn.active {
      background: var(--forest);
      color: var(--surface-cream);
      border-color: var(--forest);
    }

    /* Cards Grid */
    .cards-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 1.35rem;
    }

    @media (min-width: 760px) {
      .cards-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .card-featured {
      grid-column: 1 / -1;
    }

    .service-card {
      background: var(--surface-cream);
      border: 1px solid var(--border-hairline);
      border-radius: 0.5rem;
      padding: 1.5rem;
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
    }

    .card-eyebrow {
      font-size: 0.78rem;
      color: var(--gold);
      font-weight: 600;
      letter-spacing: 0.05em;
    }

    .card-header-line {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 1rem;
    }

    .card-title {
      font-size: 1.55rem;
      color: var(--forest);
      margin: 0;
      font-weight: 600;
    }

    .card-summary {
      margin: 0;
      font-size: 0.94rem;
      color: var(--ink-muted);
    }

    .card-best-for {
      margin: 0;
      font-size: 0.87rem;
      color: var(--ink);
    }

    /* Accordion */
    .accordion-trigger {
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0.65rem 0.85rem;
      background: var(--surface-moss);
      border: 1px solid var(--border-hairline);
      border-radius: 0.35rem;
      color: var(--forest);
      font-size: 0.88rem;
      font-weight: 500;
      cursor: pointer;
      text-align: left;
    }

    .accordion-panel {
      display: none;
      padding: 0.8rem 0.95rem;
      background: var(--bg-parchment);
      border: 1px solid var(--border-hairline);
      border-top: 0;
      border-radius: 0 0 0.35rem 0.35rem;
      font-size: 0.87rem;
      color: var(--ink-muted);
    }

    .accordion-panel.open {
      display: block;
    }

    .positions-list {
      margin: 0;
      padding-left: 1.15rem;
    }

    .positions-list li {
      margin-bottom: 0.35rem;
    }

    .card-footer {
      margin-top: auto;
      padding-top: 0.85rem;
      border-top: 1px solid var(--border-hairline);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
    }

    .card-footer-note {
      font-size: 0.83rem;
      color: var(--ink-muted);
    }

    /* Spellwork Layout */
    .spell-top-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 1.75rem;
      margin-bottom: 2rem;
      align-items: center;
    }

    @media (min-width: 860px) {
      .spell-top-grid {
        grid-template-columns: 1.15fr 0.85fr;
      }
    }

    .highlights-row {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 0.85rem;
      margin-top: 1.25rem;
    }

    .highlight-box {
      background: var(--surface-cream);
      border: 1px solid var(--border-hairline);
      border-radius: 0.4rem;
      padding: 0.85rem 1rem;
      font-size: 0.88rem;
      color: var(--ink-muted);
    }

    .highlight-box strong {
      display: block;
      color: var(--forest);
      margin-bottom: 0.2rem;
    }

    .meta-spec {
      font-size: 0.84rem;
      color: var(--ink-muted);
      background: var(--bg-parchment);
      border-left: 2px solid var(--burgundy);
      padding: 0.5rem 0.75rem;
    }

    /* Ethos Section */
    .ethos-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 2rem;
      margin-bottom: 2.25rem;
    }

    @media (min-width: 860px) {
      .ethos-grid {
        grid-template-columns: 0.9fr 1.1fr;
        align-items: start;
      }
    }

    .practitioner-card {
      background: var(--surface-moss);
      border: 1px solid var(--border-hairline);
      border-radius: 0.5rem;
      padding: 1.35rem 1.5rem;
      margin-bottom: 1.25rem;
    }

    .principles-list {
      display: grid;
      gap: 0.85rem;
    }

    .principle-item {
      background: var(--surface-cream);
      border: 1px solid var(--border-hairline);
      border-radius: 0.45rem;
      padding: 1rem 1.2rem;
    }

    .principle-item h4 {
      margin: 0 0 0.25rem;
      font-size: 1.25rem;
      color: var(--forest);
    }

    .principle-item p {
      margin: 0;
      font-size: 0.92rem;
      color: var(--ink-muted);
    }

    .faq-item {
      border: 1px solid var(--border-hairline);
      border-radius: 0.45rem;
      background: var(--surface-cream);
      margin-bottom: 0.75rem;
      overflow: hidden;
    }

    .faq-btn {
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      padding: 1rem 1.2rem;
      background: transparent;
      border: 0;
      color: var(--forest);
      font-weight: 500;
      font-size: 0.96rem;
      text-align: left;
      cursor: pointer;
    }

    .faq-body {
      display: none;
      padding: 0 1.2rem 1.1rem;
      color: var(--ink-muted);
      font-size: 0.93rem;
    }

    .faq-body.open {
      display: block;
    }

    /* Order Section */
    .order-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 1.75rem;
      align-items: start;
    }

    @media (min-width: 900px) {
      .order-grid {
        grid-template-columns: 1.15fr 0.85fr;
      }
    }

    .field-group {
      margin-bottom: 1.1rem;
    }

    .field-label {
      display: block;
      font-size: 0.88rem;
      font-weight: 500;
      color: var(--forest);
      margin-bottom: 0.38rem;
    }

    .input-control, .select-control, .textarea-control {
      width: 100%;
      padding: 0.7rem 0.85rem;
      border: 1px solid var(--border-hairline);
      border-radius: 0.375rem;
      background: var(--bg-parchment);
      color: var(--ink);
      font-family: inherit;
      font-size: 0.94rem;
    }

    .input-control:focus, .select-control:focus, .textarea-control:focus {
      outline: 2px solid rgba(30, 58, 43, 0.25);
      border-color: var(--forest);
    }

    .textarea-control:disabled {
      background: var(--surface-linen);
      color: var(--ink-muted);
      cursor: not-allowed;
    }

    .error-text {
      color: var(--burgundy);
      font-size: 0.82rem;
      margin-top: 0.3rem;
      min-height: 1.1rem;
    }

    .summary-box {
      background: var(--surface-moss);
      border: 1px solid var(--border-hairline);
      border-radius: 0.4rem;
      padding: 0.9rem 1rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 1.15rem;
    }

    .checkbox-row {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      margin-top: 0.55rem;
      font-size: 0.9rem;
      color: var(--ink);
      cursor: pointer;
    }

    .form-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.7rem;
      margin-top: 1.25rem;
    }

    .steps-list {
      list-style: none;
      padding: 0;
      margin: 1rem 0 1.25rem;
      display: grid;
      gap: 0.65rem;
    }

    .steps-list li {
      display: flex;
      gap: 0.7rem;
      font-size: 0.91rem;
      color: var(--ink-muted);
    }

    .step-num {
      font-family: 'JetBrains Mono', monospace;
      color: var(--gold);
      font-weight: 500;
    }

    .ref-box {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      background: var(--bg-parchment);
      border: 1px solid var(--border-hairline);
      border-radius: 0.375rem;
      padding: 0.7rem 0.9rem;
      margin-bottom: 1rem;
    }

    .dm-reveal {
      display: none;
      margin-top: 1.5rem;
      background: var(--surface-cream);
      border: 1px solid var(--gold);
      border-radius: 0.5rem;
      padding: 1.35rem;
    }

    .dm-reveal.open {
      display: block;
    }

    .dm-textarea {
      width: 100%;
      min-height: 11.5rem;
      padding: 0.85rem;
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.86rem;
      line-height: 1.55;
      background: var(--bg-parchment);
      color: var(--ink);
      border: 1px solid var(--border-hairline);
      border-radius: 0.375rem;
      margin: 0.65rem 0 0.9rem;
    }

    .status-toast {
      font-size: 0.85rem;
      color: var(--forest);
      font-weight: 500;
      min-height: 1.25rem;
      margin-top: 0.45rem;
    }

    /* Footer */
    footer {
      border-top: 1px solid var(--border-hairline);
      background: var(--surface-moss);
      padding: 2.25rem 0;
      margin-top: 2rem;
    }

    .footer-inner {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1.25rem;
    }

    .footer-links {
      display: flex;
      flex-wrap: wrap;
      gap: 1.25rem;
      font-size: 0.9rem;
      color: var(--ink-muted);
    }

    .footer-links a:hover {
      color: var(--forest);
    }
  </style>
</head>
<body>
  <!-- Sticky Navbar -->
  <header class="navbar">
    <div class="container nav-inner">
      <a href="#hero" class="brand-wordmark">@goldunhand</a>

      <nav class="nav-links" aria-label="Primary">
        <a href="#readings">Readings</a>
        <a href="#spreads">Spreads</a>
        <a href="#spellwork">Spellwork</a>
        <a href="#ethos">Ethos</a>
        <a href="#book">Order</a>
      </nav>

      <div class="nav-actions">
        <a href="#book" class="btn btn-primary btn-sm">Order via X</a>
      </div>

      <button
        type="button"
        class="mobile-toggle"
        id="mobileMenuBtn"
        aria-expanded="false"
        aria-controls="mobileDrawer"
        aria-label="Toggle navigation menu"
      >
        Menu
      </button>
    </div>

    <div class="mobile-drawer" id="mobileDrawer">
      <a href="#readings" class="mobile-link">Readings</a>
      <a href="#spreads" class="mobile-link">Spreads</a>
      <a href="#spellwork" class="mobile-link">Spellwork</a>
      <a href="#ethos" class="mobile-link">Ethos</a>
      <a href="#book" class="mobile-link">Order</a>
      <div style="margin-top: 0.85rem;">
        <a href="#book" class="btn btn-primary btn-sm mobile-link" style="width: 100%;">Order via X</a>
      </div>
    </div>
  </header>

  <main>
    <!-- Hero Section -->
    <section id="hero" class="container">
      <div class="hero-grid">
        <div>
          <p class="kicker">@goldunhand on X · Celtic &amp; Druidic Practice</p>
          <h1 class="hero-title">Walk the Grove in Balance: Druidry Tarot &amp; Spellwork</h1>
          <p class="hero-sub">
            Rooted in Celtic &amp; Druidic lore, natural cycles, and ethical intention. Guided by a previously ordained Ovate in Druidry and a Swynwraig (Welsh witchcraft practitioner), offering tarot consultations, themed spreads, and bespoke spellwork exclusively via X (@goldunhand) with QRIS provided upon order.
          </p>
          <div class="hero-ctas">
            <a href="#readings" class="btn btn-primary">Explore Readings &amp; Spellwork</a>
            <a href="#book" class="btn btn-secondary">Order via X (@goldunhand)</a>
          </div>
        </div>

        <div class="media-frame hero-frame">
          <svg viewBox="0 0 800 550" width="100%" height="100%" role="img" aria-label="Dark oak Druidry tarot reading table with botanical cards, moss, dried oak leaves, brass talisman, beeswax taper candle, soft forest window light">
            <defs>
              <linearGradient id="oakGrad" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0%" stop-color="#27382D" />
                <stop offset="100%" stop-color="#152119" />
              </linearGradient>
              <radialGradient id="candleGlow" cx="0.72" cy="0.34" r="0.35">
                <stop offset="0%" stop-color="#E5BE73" stop-opacity="0.45" />
                <stop offset="100%" stop-color="#152119" stop-opacity="0" />
              </radialGradient>
            </defs>
            <rect width="800" height="550" fill="url(#oakGrad)" />
            <rect width="800" height="550" fill="url(#candleGlow)" />
            <!-- Linen cloth -->
            <rect x="110" y="135" width="580" height="295" rx="8" fill="#EDE6D6" fill-opacity="0.92" stroke="#8E6D31" stroke-width="1.5" />
            <!-- Three tarot cards -->
            <rect x="180" y="185" width="115" height="190" rx="6" fill="#FBF9F4" stroke="#1E3A2B" stroke-width="2" />
            <rect x="342" y="170" width="115" height="190" rx="6" fill="#FBF9F4" stroke="#8E6D31" stroke-width="2" />
            <rect x="504" y="185" width="115" height="190" rx="6" fill="#FBF9F4" stroke="#6E2A35" stroke-width="2" />
            <!-- Awen lines on center card -->
            <path d="M400 315 Q372 260 364 218 M400 315 Q400 252 400 205 M400 315 Q428 260 436 218" fill="none" stroke="#1E3A2B" stroke-width="3" stroke-linecap="round" />
            <!-- Candle -->
            <rect x="655" y="140" width="22" height="115" rx="4" fill="#D8B36A" />
            <ellipse cx="666" cy="128" rx="9" ry="18" fill="#F5D99B" />
            <!-- Moss accents -->
            <ellipse cx="145" cy="410" rx="65" ry="26" fill="#3B5A44" opacity="0.85" />
            <ellipse cx="670" cy="415" rx="75" ry="24" fill="#2E4936" opacity="0.85" />
            <text x="400" y="485" text-anchor="middle" fill="#EDE6D6" font-family="Cormorant Garamond, Georgia, serif" font-size="24" letter-spacing="3">LAND · SEA · SKY</text>
          </svg>
          <div class="media-caption">Oak grove table · Botanical cards, beeswax taper, and brass talisman</div>
        </div>
      </div>

      <!-- 4-Column Grounding Strip -->
      <div class="grounding-grid">
        <div class="grounding-item">
          <div class="grounding-label">The Three Realms</div>
          <div class="grounding-title">Land, Sea &amp; Sky</div>
          <p class="grounding-copy">Pembacaan membumi yang menyelaraskan realitas, emosi, dan arah batin.</p>
        </div>
        <div class="grounding-item">
          <div class="grounding-label">Card Policy</div>
          <div class="grounding-title">Tanpa Limit Kartu</div>
          <p class="grounding-copy">Kartu ditarik secukupnya hingga pesan benar-benar utuh dan jelas.</p>
        </div>
        <div class="grounding-item">
          <div class="grounding-label">Ethical Standard</div>
          <div class="grounding-title">Free Will &amp; Awen</div>
          <p class="grounding-copy">Menghormati kehendak bebas tanpa paksaan, manipulasi, atau ketakutan.</p>
        </div>
        <div class="grounding-item">
          <div class="grounding-label">Booking &amp; Payment</div>
          <div class="grounding-title">QRIS via X DM</div>
          <p class="grounding-copy">Mulai dari IDR 10k; kode QRIS dikirim langsung saat order di X (@goldunhand).</p>
        </div>
      </div>

      <div class="awen-divider" aria-hidden="true">
        <svg width="36" height="22" viewBox="0 0 36 22" fill="none">
          <path d="M18 20 Q10 12 6 4 M18 20 Q18 11 18 2 M18 20 Q26 12 30 4" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
        </svg>
      </div>
    </section>

    <!-- Section 01: General Reading Menu -->
    <section id="readings" class="section-pad">
      <div class="container">
        <div class="section-top">
          <div>
            <p class="kicker">01. General Reading Menu</p>
            <h2 class="section-heading">Short Sessions for Quick Solutions</h2>
            <p class="section-intro">Buat sesi lebih 'pendek', interactive/non-interactive buat cari solusi cepat.</p>
          </div>
          <div class="right-note">Seluruh sesi ditangani langsung oleh @goldunhand (hanya di X)</div>
        </div>

        <div class="readings-grid">
          <!-- Column A -->
          <div class="panel">
            <span class="panel-kicker">Non-Interactive Reading · Written Insight</span>
            <h3 class="panel-title">Quick Clarity Pulls</h3>
            <p class="panel-desc">Tidak ada limit kartu keluar, dijawab dengan penjelasan detil. Cocok ketika kamu butuh sudut pandang jernih tanpa perlu menjadwalkan live chat.</p>

            <div class="offering-row">
              <div class="offering-top">
                <h4 class="offering-name">Yes / No / Maybe</h4>
                <span class="price-tag">IDR 10k</span>
              </div>
              <div class="offering-meta">1 Fokus Pertanyaan Biner</div>
              <p class="offering-copy">Jawaban ringkas namun tetap dibaca menyeluruh tanpa limit kartu keluar, disertai alasan di balik energi jawabannya.</p>
              <div>
                <button type="button" class="btn btn-secondary btn-sm select-service-btn" data-service-id="reading-ynm">Select</button>
              </div>
            </div>

            <div class="offering-row">
              <div class="offering-top">
                <h4 class="offering-name">1 Pertanyaan</h4>
                <span class="price-tag">IDR 20k</span>
              </div>
              <div class="offering-meta">Full Written Reading</div>
              <p class="offering-copy">Tidak ada limit kartu keluar, dijawab dengan penjelasan detil lewat pesan tertulis atau rangkuman terstruktur.</p>
              <div>
                <button type="button" class="btn btn-secondary btn-sm select-service-btn" data-service-id="reading-1q">Select</button>
              </div>
            </div>

            <p class="panel-footer-note">Estimasi pengerjaan 12-24 jam sejak pembayaran QRIS terkonfirmasi di X DM.</p>
          </div>

          <!-- Column B -->
          <div class="panel">
            <span class="panel-kicker">Interactive Reading · Live Dialogue</span>
            <h3 class="panel-title">Timed Two-Way Consultation</h3>
            <p class="panel-desc">Bebas tanya beda topik, dibaca pertahap, bisa curhat panjang. Ideal untuk mengurai masalah berlapis sambil berdiskusi langsung lewat X DM.</p>

            <div class="offering-row">
              <div class="offering-top">
                <h4 class="offering-name">Interactive Session: 15 Menit</h4>
                <span class="price-tag">IDR 25k</span>
              </div>
              <div class="offering-meta">15 menit · Live X DM</div>
              <p class="offering-copy">Sesi cepat dua arah untuk klarifikasi masalah mendesak atau tindak lanjut satu topik utama.</p>
              <div>
                <button type="button" class="btn btn-secondary btn-sm select-service-btn" data-service-id="reading-15m">Select</button>
              </div>
            </div>

            <div class="offering-row">
              <div class="offering-top">
                <h4 class="offering-name">Interactive Session: 30 Menit</h4>
                <span class="price-tag">IDR 50k</span>
              </div>
              <div class="offering-meta">30 menit · Multi-Topik</div>
              <p class="offering-copy">Bebas tanya beda topik, dibaca pertahap dengan ruang dialog yang nyaman untuk menggali akar situasi.</p>
              <div>
                <button type="button" class="btn btn-secondary btn-sm select-service-btn" data-service-id="reading-30m">Select</button>
              </div>
            </div>

            <div class="offering-row">
              <div class="offering-top">
                <h4 class="offering-name">Interactive Session: 45 Menit</h4>
                <span class="price-tag">IDR 70k</span>
              </div>
              <div class="offering-meta">45 menit · Deep Dive</div>
              <p class="offering-copy">Cocok untuk membahas beberapa cabang persoalan sekaligus dengan ritme pembacaan pertahap yang tenang.</p>
              <div>
                <button type="button" class="btn btn-secondary btn-sm select-service-btn" data-service-id="reading-45m">Select</button>
              </div>
            </div>

            <div class="offering-row">
              <div class="offering-top">
                <h4 class="offering-name">Interactive Session: 60 Menit</h4>
                <span class="price-tag">IDR 90k</span>
              </div>
              <div class="offering-meta">60 menit · Extended Consultation</div>
              <p class="offering-copy">Bebas tanya beda topik, dibaca pertahap, bisa curhat panjang hingga menyusun langkah praktis yang membumi.</p>
              <div>
                <button type="button" class="btn btn-secondary btn-sm select-service-btn" data-service-id="reading-60m">Select</button>
              </div>
            </div>

            <p class="panel-footer-note">Jadwal sesi live X DM disepakati segera setelah konfirmasi order dan QRIS.</p>
          </div>
        </div>
      </div>
    </section>

    <hr class="section-divider" />

    <!-- Section 02: Themed & Special Tarot Spreads -->
    <section id="spreads" class="section-pad">
      <div class="container">
        <div class="section-top">
          <div>
            <p class="kicker">02. Themed &amp; Special Tarot Spreads</p>
            <h2 class="section-heading">Structured Spreads, Even Without Telling a Story</h2>
            <p class="section-intro">
              "Spread spesial buat yang malas mikir mau tanya apa, sudah disiapin mau bahas apa aja tanpa cerita." Ready-to-go curated spread topics untuk klien yang menginginkan wawasan terstruktur tanpa harus merangkai pertanyaan panjang atau membuka latar belakang pribadi.
            </p>
          </div>
          <div class="media-frame card-frame" style="max-width: 310px;">
            <svg viewBox="0 0 400 300" width="100%" height="100%" role="img" aria-label="Overhead view of a five-card botanical tarot spread on warm cream parchment and olive linen">
              <rect width="400" height="300" fill="#E4DBC7" />
              <rect x="35" y="105" width="58" height="92" rx="4" fill="#FBF9F4" stroke="#1E3A2B" stroke-width="1.5" />
              <rect x="103" y="88" width="58" height="92" rx="4" fill="#FBF9F4" stroke="#8E6D31" stroke-width="1.5" />
              <rect x="171" y="74" width="58" height="92" rx="4" fill="#FBF9F4" stroke="#1E3A2B" stroke-width="2" />
              <rect x="239" y="88" width="58" height="92" rx="4" fill="#FBF9F4" stroke="#8E6D31" stroke-width="1.5" />
              <rect x="307" y="105" width="58" height="92" rx="4" fill="#FBF9F4" stroke="#6E2A35" stroke-width="1.5" />
              <circle cx="80" cy="238" r="14" fill="#8C83A8" opacity="0.55" />
              <ellipse cx="322" cy="238" rx="22" ry="11" fill="#8A887B" opacity="0.7" />
            </svg>
          </div>
        </div>

        <div class="featured-banner">
          <div>
            <div class="card-eyebrow">Curated Spread Library · Featured</div>
            <strong style="font-family: 'Cormorant Garamond', Georgia, serif; font-size: 1.45rem; color: var(--forest);">
              The Quiet Grove: Special Spread · <span class="font-mono-num">IDR 35k</span>
            </strong>
          </div>
          <button type="button" class="btn btn-burgundy btn-sm select-service-btn" data-service-id="spread-quiet-grove">
            Book Special Spread
          </button>
        </div>

        <!-- Filter Tabs -->
        <div class="filter-tabs" role="tablist" aria-label="Spread categories">
          <button type="button" class="tab-btn active" data-spread-filter="all">All Spreads</button>
          <button type="button" class="tab-btn" data-spread-filter="special">Special (Tanpa Cerita)</button>
          <button type="button" class="tab-btn" data-spread-filter="realms">Three Realms</button>
          <button type="button" class="tab-btn" data-spread-filter="cycles">Cycles &amp; Career</button>
          <button type="button" class="tab-btn" data-spread-filter="hearth">Hearth &amp; Bonds</button>
        </div>

        <div class="cards-grid" id="spreadsGrid">
          <!-- 1 -->
          <article class="service-card card-featured" data-spread-cat="special">
            <div class="card-eyebrow">01. Special Spread · 5 Cards + Clarifiers · Tanpa Cerita Ready</div>
            <div class="card-header-line">
              <h3 class="card-title">The Quiet Grove: Special Spread</h3>
              <span class="price-tag">IDR 35k</span>
            </div>
            <p class="card-summary">Spread spesial buat yang malas mikir mau tanya apa, sudah disiapin mau bahas apa aja tanpa cerita. Cukup kirim nama atau inisial dan pilih tema umum.</p>
            <p class="card-best-for"><strong>Best for:</strong> Saat pikiran penuh, bingung menyusun pertanyaan, atau ingin dibaca tanpa bercerita panjang.</p>
            <div>
              <button type="button" class="accordion-trigger" aria-expanded="false">
                <span>Inspect Card Positions (5 Cards)</span>
                <span>+</span>
              </button>
              <div class="accordion-panel">
                <ol class="positions-list">
                  <li>01. Current Weather: Energi utama yang sedang mengelilingimu saat ini</li>
                  <li>02. Unseen Root: Hal tersembunyi di bawah permukaan yang memengaruhi langkahmu</li>
                  <li>03. Gentle Warning: Kebiasaan atau pola yang perlu disadari dengan welas asih</li>
                  <li>04. Gift of the Grove: Dukungan dan peluang alami yang bisa segera dimanfaatkan</li>
                  <li>05. Grounded Step: Satu tindakan nyata untuk menjaga keseimbangan beberapa hari ke depan</li>
                </ol>
              </div>
            </div>
            <div class="card-footer">
              <span class="card-footer-note">Custom theme adjustments available</span>
              <button type="button" class="btn btn-primary btn-sm select-service-btn" data-service-id="spread-quiet-grove">Select Spread</button>
            </div>
          </article>

          <!-- 2 -->
          <article class="service-card" data-spread-cat="realms special">
            <div class="card-eyebrow">02. Themed Spread · 6 Cards · Three Realms · Tanpa Cerita Ready</div>
            <div class="card-header-line">
              <h3 class="card-title">Three Realms Balance (Land, Sea &amp; Sky)</h3>
              <span class="price-tag">IDR 45k</span>
            </div>
            <p class="card-summary">Pembacaan berbasis kosmologi Druidry untuk memetakan keselarasan antara kenyataan fisik (Land), arus emosi (Sea), dan kejernihan batin (Sky).</p>
            <p class="card-best-for"><strong>Best for:</strong> Mencari keseimbangan hidup menyeluruh saat terasa terpecah antara tanggung jawab dan perasaan.</p>
            <div>
              <button type="button" class="accordion-trigger" aria-expanded="false">
                <span>Inspect Card Positions (6 Cards)</span>
                <span>+</span>
              </button>
              <div class="accordion-panel">
                <ol class="positions-list">
                  <li>01. Land (Root): Kondisi materi, rutinitas tubuh, pekerjaan, dan pijakan praktis</li>
                  <li>02. Sea (Tide): Arus emosi, relasi terdekat, dan intuisi yang sedang bergerak</li>
                  <li>03. Sky (Awen): Perspektif jernih, inspirasi kreatif, dan arah nilai hidup</li>
                  <li>04. Where the Realms Cross: Titik gesekan atau pertemuan ketiga alam saat ini</li>
                  <li>05. Returning to Center: Jangkar harian untuk menyelaraskan Land, Sea, and Sky</li>
                  <li>06. Horizon Note: Arah perkembangan alami dalam 1 siklus bulan ke depan</li>
                </ol>
              </div>
            </div>
            <div class="card-footer">
              <span class="card-footer-note">Custom theme adjustments available</span>
              <button type="button" class="btn btn-primary btn-sm select-service-btn" data-service-id="spread-realms">Select Spread</button>
            </div>
          </article>

          <!-- 3 -->
          <article class="service-card" data-spread-cat="cycles">
            <div class="card-eyebrow">03. Themed Spread · 5 Cards · Decision Compass</div>
            <div class="card-header-line">
              <h3 class="card-title">Awen Crossroads &amp; Creative Clarity</h3>
              <span class="price-tag">IDR 40k</span>
            </div>
            <p class="card-summary">Disusun untuk kamu yang berdiri di persimpangan karier, proyek kreatif, atau keputusan penting tanpa memaksakan takdir.</p>
            <p class="card-best-for"><strong>Best for:</strong> Membandingkan dua jalur pilihan secara objektif dengan tetap menghormati kehendak bebas.</p>
            <div>
              <button type="button" class="accordion-trigger" aria-expanded="false">
                <span>Inspect Card Positions (5 Cards)</span>
                <span>+</span>
              </button>
              <div class="accordion-panel">
                <ol class="positions-list">
                  <li>01. The Threshold: Inti keputusan yang sesungguhnya sedang kamu hadapi</li>
                  <li>02. Path of Oak: Dinamika dan pelajaran jika memilih jalur pertama</li>
                  <li>03. Path of Birch: Dinamika dan pelajaran jika memilih jalur kedua</li>
                  <li>04. Breath of Awen: Sumber inspirasi atau keahlianmu yang belum dimaksimalkan</li>
                  <li>05. Sovereign Choice: Nasihat untuk melangkah mantap atas dasar pilihan sendiri</li>
                </ol>
              </div>
            </div>
            <div class="card-footer">
              <span class="card-footer-note">Custom theme adjustments available</span>
              <button type="button" class="btn btn-primary btn-sm select-service-btn" data-service-id="spread-awen">Select Spread</button>
            </div>
          </article>

          <!-- 4 -->
          <article class="service-card" data-spread-cat="cycles special">
            <div class="card-eyebrow">04. Themed Spread · 7 Cards · Cycle Mapping · Tanpa Cerita Ready</div>
            <div class="card-header-line">
              <h3 class="card-title">Wheel of the Turning Season</h3>
              <span class="price-tag">IDR 55k</span>
            </div>
            <p class="card-summary">Peta siklus musim atau ulang tahun untuk melihat apa yang siap dipanen, apa yang perlu dikomposkan, dan benih apa yang layak ditanam.</p>
            <p class="card-best-for"><strong>Best for:</strong> Refleksi pergantian bulan, ulang tahun, atau memulai fase hidup baru.</p>
            <div>
              <button type="button" class="accordion-trigger" aria-expanded="false">
                <span>Inspect Card Positions (7 Cards)</span>
                <span>+</span>
              </button>
              <div class="accordion-panel">
                <ol class="positions-list">
                  <li>01. Seed Beneath Frost: Potensi tenang yang mulai bertunas</li>
                  <li>02. What to Harvest: Buah kerja keras yang patut dirayakan sekarang</li>
                  <li>03. What to Compost: Beban lama yang boleh dilepas kembali ke tanah</li>
                  <li>04. Hearth Sustenance: Hal yang menjaga energimu tetap hangat</li>
                  <li>05. Wild Wind: Perubahan tak terduga yang mengajak beradaptasi</li>
                  <li>06. Guiding Lantern: Nilai utama yang menjadi kompas fase ini</li>
                  <li>07. Blessing of the Cycle: Pesan penutup untuk langkah berikutnya</li>
                </ol>
              </div>
            </div>
            <div class="card-footer">
              <span class="card-footer-note">Custom theme adjustments available</span>
              <button type="button" class="btn btn-primary btn-sm select-service-btn" data-service-id="spread-wheel">Select Spread</button>
            </div>
          </article>

          <!-- 5 -->
          <article class="service-card" data-spread-cat="hearth">
            <div class="card-eyebrow">05. Themed Spread · 5 Cards · Mutual Dynamics</div>
            <div class="card-header-line">
              <h3 class="card-title">Hearth &amp; Bond (Ethical Relationship Mirror)</h3>
              <span class="price-tag">IDR 45k</span>
            </div>
            <p class="card-summary">Mengurai dinamika hubungan (pasangan, sahabat, atau keluarga) secara etis, berfokus pada komunikasi sehat, batas diri, dan ruang tumbuh bersama.</p>
            <p class="card-best-for"><strong>Best for:</strong> Memahami pola relasi secara adil tanpa mengintip privasi atau memaksa kehendak pihak lain.</p>
            <div>
              <button type="button" class="accordion-trigger" aria-expanded="false">
                <span>Inspect Card Positions (5 Cards)</span>
                <span>+</span>
              </button>
              <div class="accordion-panel">
                <ol class="positions-list">
                  <li>01. Your Hearth: Posisi batin dan kebutuhanmu sendiri dalam relasi ini</li>
                  <li>02. The Shared Bridge: Ruang temu yang nyata antara kedua belah pihak</li>
                  <li>03. Unspoken Mist: Kesalahpahaman atau ketakutan yang menghambat kejelasan</li>
                  <li>04. Healthy Boundary: Batasan lembut namun tegas yang menyehatkan ikatan</li>
                  <li>05. Natural Course: Arah perkembangan hubungan bila dirawat dengan sadar</li>
                </ol>
              </div>
            </div>
            <div class="card-footer">
              <span class="card-footer-note">Custom theme adjustments available</span>
              <button type="button" class="btn btn-primary btn-sm select-service-btn" data-service-id="spread-hearth">Select Spread</button>
            </div>
          </article>
        </div>
      </div>
    </section>

    <hr class="section-divider" />

    <!-- Section 03: Bespoke Spellwork -->
    <section id="spellwork" class="section-pad">
      <div class="container">
        <div class="spell-top-grid">
          <div>
            <p class="kicker">03. Bespoke Spellwork &amp; Ritual Craft</p>
            <h2 class="section-heading">Nature-Attuned Intentions Rooted in Ethical Craft</h2>
            <p class="section-intro">
              Setiap ritual dirangkai menggunakan bahan botani alami, lilin lebah murni, dan doa selaras alam Three Realms (Land, Sea, Sky). Pekerjaan niat dilakukan untuk mendukung kejernihan, perlindungan batin, dan langkah nyata dengan senantiasa menghormati kehendak bebas.
            </p>
            <div class="highlights-row">
              <div class="highlight-box">
                <strong>Botanical Craft</strong>
                Herba kering, kayu ek, garam laut, dan beeswax alami.
              </div>
              <div class="highlight-box">
                <strong>Free-Will Safe</strong>
                Tanpa paksaan kehendak, pelet, atau niat merugikan.
              </div>
              <div class="highlight-box">
                <strong>Private Log</strong>
                Dokumentasi foto altar dan panduan grounding dikirim privat via X DM.
              </div>
            </div>
          </div>

          <div class="media-frame card-frame">
            <svg viewBox="0 0 400 300" width="100%" height="100%" role="img" aria-label="Herbal spellwork altar on moss-toned limestone with dried rosemary and sage bundles, hand-dipped beeswax candles, amber glass vial, and oak acorns">
              <rect width="400" height="300" fill="#2A3A2F" />
              <rect x="42" y="55" width="316" height="195" rx="6" fill="#EDE6D6" />
              <rect x="85" y="95" width="20" height="90" rx="3" fill="#D5AE64" />
              <ellipse cx="95" cy="87" rx="7" ry="12" fill="#F5D99B" />
              <rect x="190" y="135" width="34" height="58" rx="6" fill="#8A4B1E" />
              <ellipse cx="285" cy="155" rx="44" ry="14" transform="rotate(-18 285 155)" fill="#58735B" />
              <circle cx="145" cy="212" r="10" fill="#6B4C2A" />
              <circle cx="172" cy="216" r="8" fill="#6B4C2A" />
            </svg>
            <div class="media-caption">Limestone altar · Beeswax tapers, amber vial, and dried botanicals</div>
          </div>
        </div>

        <div class="cards-grid">
          <article class="service-card">
            <div class="card-eyebrow">01. Land &amp; Sea · Boundary &amp; Renewal · Land &amp; Sea Cleansing · 1-2 Hari</div>
            <div class="card-header-line">
              <h3 class="card-title">Cleansing &amp; Hearth Shielding</h3>
              <span class="price-tag">IDR 75k</span>
            </div>
            <p class="card-summary">Ritual pembersihan energi jenuh dan penguatan batas diri (warding) setelah periode melelahkan, konflik, atau perpindahan tempat tinggal.</p>
            <div class="meta-spec"><strong>Botanicals:</strong> Rosemary, cedar, sea salt, and beeswax taper</div>
            <div class="meta-spec"><strong>Deliverable:</strong> Photo ritual log + simple grounding aftercare guide sent via X DM</div>
            <div class="card-footer">
              <span class="card-footer-note">Private X DM documentation</span>
              <button type="button" class="btn btn-primary btn-sm select-service-btn" data-service-id="spell-cleansing">Request Working</button>
            </div>
          </article>

          <article class="service-card">
            <div class="card-eyebrow">02. Sky &amp; Awen · Insight &amp; Flow · Sky &amp; Awen · Focused Petition</div>
            <div class="card-header-line">
              <h3 class="card-title">Awen Clarity &amp; Road-Opening</h3>
              <span class="price-tag">IDR 95k</span>
            </div>
            <p class="card-summary">Membuka kebuntuan kreatif, menjernihkan pikiran sebelum wawancara atau proyek besar, dan mengundang alur kerja yang tenang namun terarah.</p>
            <div class="meta-spec"><strong>Botanicals:</strong> Chamomile, bay laurel, mugwort, and carved ogham sigil</div>
            <div class="meta-spec"><strong>Deliverable:</strong> Ritual performed at aligned dawn/twilight window + full notes</div>
            <div class="card-footer">
              <span class="card-footer-note">Private X DM documentation</span>
              <button type="button" class="btn btn-primary btn-sm select-service-btn" data-service-id="spell-awen">Request Working</button>
            </div>
          </article>

          <article class="service-card">
            <div class="card-eyebrow">03. Land · Sustenance &amp; Fair Harvest · Land Realm · Steady Growth</div>
            <div class="card-header-line">
              <h3 class="card-title">Prosperity &amp; Rooted Abundance</h3>
              <span class="price-tag">IDR 110k</span>
            </div>
            <p class="card-summary">Pekerjaan niat yang membumi untuk kelancaran rezeki, peluang kerja yang adil, dan kestabilan finansial selaras dengan usaha nyata klien.</p>
            <div class="meta-spec"><strong>Botanicals:</strong> Oak acorn, cinnamon bark, basil, and green beeswax seal</div>
            <div class="meta-spec"><strong>Deliverable:</strong> Dedicated grove altar working + practical intention anchor</div>
            <div class="card-footer">
              <span class="card-footer-note">Private X DM documentation</span>
              <button type="button" class="btn btn-primary btn-sm select-service-btn" data-service-id="spell-prosperity">Request Working</button>
            </div>
          </article>

          <article class="service-card">
            <div class="card-eyebrow">04. Custom · Pre-Checked via Tarot · Three Realms · Tailored Working</div>
            <div class="card-header-line">
              <h3 class="card-title">Custom Druidry Spellwork Consultation</h3>
              <span class="price-tag">Starts IDR 150k</span>
            </div>
            <p class="card-summary">Ritual khusus sesuai hajat pribadi, selalu diawali pengecekan etis dan keselarasan kehendak bebas (tanpa pelet, paksaan, atau celaka).</p>
            <div class="meta-spec"><strong>Botanicals:</strong> Curated seasonal botanicals &amp; personal sigil craft</div>
            <div class="meta-spec"><strong>Deliverable:</strong> Includes short tarot alignment check prior to ritual crafting</div>
            <div class="card-footer">
              <span class="card-footer-note">Ethical alignment check included</span>
              <button type="button" class="btn btn-primary btn-sm select-service-btn" data-service-id="spell-custom">Request Working</button>
            </div>
          </article>
        </div>
      </div>
    </section>

    <hr class="section-divider" />

    <!-- Section 04: Ethos, Practitioner & FAQ -->
    <section id="ethos" class="section-pad">
      <div class="container">
        <div class="section-top">
          <div>
            <p class="kicker">04. Druidic Ethos &amp; Practice Guidelines</p>
            <h2 class="section-heading">Honoring the Three Realms, Awen, and Free Will</h2>
            <p class="section-intro">
              Dalam tradisi Druidry, tarot bukan alat untuk merampas kendali hidupmu, melainkan lentera untuk membaca arus musim. Ketika kita memahami pijakan Land, aliran Sea, dan keluasan Sky, inspirasi jernih (Awen) muncul secara alami.
            </p>
          </div>
        </div>

        <div class="ethos-grid">
          <div>
            <div class="media-frame card-frame" style="margin-bottom: 1.25rem;">
              <svg viewBox="0 0 400 300" width="100%" height="100%" role="img" aria-label="Ancient mossy Celtic oak grove beside a misty stream at dawn symbolizing Land, Sea, and Sky">
                <defs>
                  <linearGradient id="mistSky" x1="0" y1="0" x2="0" y2="1">
                    <stop offset="0%" stop-color="#C8D2C6" />
                    <stop offset="65%" stop-color="#EDE6D6" />
                    <stop offset="100%" stop-color="#536C5A" />
                  </linearGradient>
                </defs>
                <rect width="400" height="300" fill="url(#mistSky)" />
                <path d="M0 215 Q130 190 260 225 T400 210 L400 300 L0 300 Z" fill="#3B5543" />
                <path d="M60 300 Q145 255 215 245 T360 300 Z" fill="#8EA7A2" opacity="0.65" />
                <path d="M110 235 Q105 140 85 75 M110 235 Q125 150 155 95" stroke="#2D3D31" stroke-width="14" fill="none" stroke-linecap="round" />
                <path d="M295 235 Q292 150 315 80" stroke="#2D3D31" stroke-width="12" fill="none" stroke-linecap="round" />
              </svg>
              <div class="media-caption">Dawn mist over oak roots and stream · Land, Sea, and Sky</div>
            </div>

            <div class="practitioner-card">
              <div class="kicker" style="margin-bottom: 0.35rem;">About the Practitioner</div>
              <p style="margin: 0; font-size: 0.94rem; color: var(--ink);">
                I am a previously ordained Ovate in Druidry and a Swynwraig, a Welsh witchcraft practitioner. Both traditions shape every consultation and working with quiet reverence for land, lineage, seasonal timing, and practical discernment.
              </p>
            </div>

            <div class="principles-list">
              <div class="principle-item">
                <h4>Land, Sea &amp; Sky Alignment</h4>
                <p>Setiap konsultasi memadukan saran praktis yang membumi (Land) dengan kepekaan emosi (Sea) dan kejernihan perspektif (Sky).</p>
              </div>
              <div class="principle-item">
                <h4>Awen: Flowing Truth &amp; Clarity</h4>
                <p>Penyampaian bacaan selalu jujur, hangat, dan tidak menakut-nakuti klien dengan ramalan fatalistik.</p>
              </div>
              <div class="principle-item">
                <h4>Sovereign Free Will &amp; Privacy</h4>
                <p>Keputusan akhir sepenuhnya berada di tanganmu. Tidak ada paksaan spiritual maupun penyalahgunaan privasi.</p>
              </div>
            </div>
          </div>

          <div>
            <h3 class="font-serif" style="font-size: 1.85rem; color: var(--forest); margin: 0 0 1rem;">Frequently Asked Questions</h3>

            <div class="faq-item">
              <button type="button" class="faq-btn" aria-expanded="false">
                <span>Bagaimana alur pemesanan dan kapan kode QRIS dikirimkan?</span>
                <span>+</span>
              </button>
              <div class="faq-body">
                Kode QRIS hanya diberikan setelah kamu melakukan order. Isi formulir pesanan di bawah, salin format DM yang dihasilkan, lalu kirimkan ke @goldunhand di X (tidak ada media sosial atau saluran lain di luar X). Setelah order diterima, kode QRIS akan dikirimkan langsung melalui X DM. Untuk Non-Interactive &amp; Special Spread, hasil bacaan dikirim dalam 12-24 jam setelah pembayaran terkonfirmasi; untuk Interactive Session, slot waktu live X DM langsung disepakati.
              </div>
            </div>

            <div class="faq-item">
              <button type="button" class="faq-btn" aria-expanded="false">
                <span>Apakah benar boleh memesan Special Spread tanpa cerita latar belakang?</span>
                <span>+</span>
              </button>
              <div class="faq-body">
                Benar. Special Spread memang dirancang khusus bagi kamu yang lelah merangkai pertanyaan atau enggan bercerita panjang. Cukup cantumkan nama panggilan atau inisial serta centang opsi "Tanpa Cerita" di formulir pemesanan, lalu pembacaan tetap dilakukan menyeluruh menggunakan struktur posisi kartu yang sudah disiapkan.
              </div>
            </div>

            <div class="faq-item">
              <button type="button" class="faq-btn" aria-expanded="false">
                <span>Apa batasan etika dalam Tarot Consultation &amp; Spellwork di sini?</span>
                <span>+</span>
              </button>
              <div class="faq-body">
                Praktik ini berpegang teguh pada hukum keseimbangan alam dan kehendak bebas (free will). Kami tidak melayani spellwork yang bersifat memaksa kehendak orang lain (love-binding atau pelet), mencelakai pihak lain, maupun menggantikan diagnosis medis, hukum, dan kesehatan mental profesional.
              </div>
            </div>

            <div class="faq-item">
              <button type="button" class="faq-btn" aria-expanded="false">
                <span>Apakah seluruh curhatan, foto kartu, dan detail spellwork dirahasiakan?</span>
                <span>+</span>
              </button>
              <div class="faq-body">
                Sepenuhnya rahasia. Semua percakapan di X DM, nama, catatan pribadi, serta dokumentasi altar spellwork hanya dibagikan secara privat kepada klien yang bersangkutan dan tidak pernah dipublikasikan tanpa izin tertulis.
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <hr class="section-divider" />

    <!-- Section 05: Order & QRIS Confirmation -->
    <section id="book" class="section-pad">
      <div class="container">
        <div class="section-top">
          <div>
            <p class="kicker">05. Order &amp; QRIS Confirmation</p>
            <h2 class="section-heading">Prepare Your Order for X DM (@goldunhand)</h2>
            <p class="section-intro">
              Pilih layanan di bawah atau langsung klik dari menu di atas. Pemesanan hanya dilayani melalui X ke @goldunhand (tidak ada media sosial atau platform lain). Kode QRIS akan diberikan langsung melalui DM setelah order diterima.
            </p>
          </div>
        </div>

        <div class="order-grid">
          <!-- Left Column: Order Form -->
          <form id="orderForm" class="panel" novalidate>
            <div class="field-group">
              <span class="field-label">Filter Kategori Layanan</span>
              <div class="filter-tabs" style="margin-bottom: 0;" role="tablist" aria-label="Order categories">
                <button type="button" class="tab-btn active" data-order-cat="all">All</button>
                <button type="button" class="tab-btn" data-order-cat="readings">Readings</button>
                <button type="button" class="tab-btn" data-order-cat="spreads">Spreads</button>
                <button type="button" class="tab-btn" data-order-cat="spellwork">Spellwork</button>
              </div>
            </div>

            <div class="field-group">
              <label for="serviceSelect" class="field-label">Pilih Layanan</label>
              <select id="serviceSelect" class="select-control"></select>
            </div>

            <div class="summary-box">
              <div>
                <div style="font-size: 0.78rem; color: var(--ink-muted);">Tarif Layanan</div>
                <div id="summaryTitle" style="font-weight: 600; color: var(--forest);">Yes / No / Maybe</div>
              </div>
              <div id="summaryPrice" class="price-tag">IDR 10.000</div>
            </div>

            <div class="field-group">
              <label for="clientName" class="field-label">Nama Panggilan / Inisial</label>
              <input
                type="text"
                id="clientName"
                class="input-control"
                placeholder="Contoh: Arga / R.A."
                autocomplete="name"
              />
              <div id="nameError" class="error-text" aria-live="polite"></div>
            </div>

            <div class="field-group">
              <label for="clientX" class="field-label">Username Akun X Kamu</label>
              <input
                type="text"
                id="clientX"
                class="input-control"
                placeholder="Contoh: @usernamekamu"
                autocomplete="off"
              />
              <div id="xError" class="error-text" aria-live="polite"></div>
            </div>

            <div class="field-group">
              <label for="orderNotes" class="field-label">Pertanyaan atau Konteks Singkat (Opsional)</label>
              <textarea
                id="orderNotes"
                rows="3"
                class="textarea-control"
                placeholder="Tulis fokus pertanyaan, tema, atau jadwal preferensi jika ada."
              ></textarea>
              <label class="checkbox-row">
                <input type="checkbox" id="noStoryCheckbox" />
                <span>Tanpa cerita (No backstory)</span>
              </label>
            </div>

            <div class="form-actions">
              <button type="submit" class="btn btn-primary" id="prepareDmBtn">Prepare X DM Order</button>
              <button type="button" class="btn btn-secondary" id="saveSlipBtn">Save Order Slip</button>
              <button type="button" class="btn btn-secondary btn-sm" id="resetOrderBtn">Reset</button>
            </div>
            <div id="formStatus" class="status-toast" aria-live="polite"></div>
          </form>

          <!-- Right Column: Exclusively on X & QRIS Policy -->
          <aside class="panel">
            <div style="display: flex; justify-content: space-between; align-items: baseline; gap: 0.75rem; margin-bottom: 0.75rem;">
              <div>
                <div class="kicker" style="margin-bottom: 0.15rem;">EXCLUSIVELY ON X</div>
                <h3 class="card-title" style="font-size: 1.7rem;">@goldunhand</h3>
              </div>
              <span class="price-tag">X DM Only</span>
            </div>

            <h4 class="font-serif" style="font-size: 1.35rem; color: var(--forest); margin: 0 0 0.4rem;">QRIS Diberikan Setelah Order</h4>
            <p class="panel-desc" style="margin-bottom: 0.75rem;">
              Demi keamanan dan pencatatan slot, kode QRIS tidak ditampilkan secara terbuka di halaman ini. Kode QRIS resmi hanya dikirimkan langsung oleh @goldunhand melalui DM X setelah format pesananmu masuk.
            </p>

            <ol class="steps-list">
              <li><span class="step-num">01.</span><span>Lengkapi pilihan layanan, nama/inisial, dan username X di formulir.</span></li>
              <li><span class="step-num">02.</span><span>Salin format order dan kirim ke DM X @goldunhand.</span></li>
              <li><span class="step-num">03.</span><span>Terima kode QRIS via DM X dan selesaikan pembayaran sebesar <strong id="qrisAmountNote" class="font-mono-num">IDR 10.000</strong>.</span></li>
            </ol>

            <div class="ref-box">
              <div>
                <div style="font-size: 0.75rem; color: var(--ink-muted);">Order Reference Code</div>
                <div id="orderRefCode" class="font-mono-num" style="font-weight: 600; color: var(--forest);">GH-4821-10K</div>
              </div>
              <button type="button" class="btn btn-secondary btn-sm" id="copyRefBtn">Copy Ref</button>
            </div>

            <p style="margin: 0; font-size: 0.84rem; color: var(--ink-muted);">
              Catatan: seluruh konsultasi, pembacaan, dan permintaan QRIS hanya melalui @goldunhand di X. Tidak ada akun atau platform lain di luar X.
            </p>
          </aside>
        </div>

        <!-- Generated Copy-Paste X DM Order Format -->
        <div class="dm-reveal" id="dmRevealBox" aria-live="polite">
          <div style="display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 0.75rem;">
            <div>
              <div class="kicker" style="margin-bottom: 0.15rem;">Ready to Paste</div>
              <h3 class="font-serif" style="font-size: 1.65rem; color: var(--forest); margin: 0;">Format X DM Order (@goldunhand)</h3>
            </div>
            <div style="display: flex; flex-wrap: wrap; gap: 0.6rem;">
              <button type="button" class="btn btn-primary btn-sm" id="copyDmBtn">Copy Format Order</button>
              <a
                href="https://x.com/goldunhand"
                target="_blank"
                rel="noopener noreferrer"
                class="btn btn-burgundy btn-sm"
              >
                DM @goldunhand di X
              </a>
            </div>
          </div>

          <textarea id="dmFormatOutput" class="dm-textarea" readonly></textarea>
          <div id="dmCopyStatus" class="status-toast" aria-live="polite"></div>
        </div>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer>
    <div class="container footer-inner">
      <div>
        <div class="brand-wordmark">@goldunhand</div>
        <div style="font-size: 0.86rem; color: var(--ink-muted);">
          Exclusively on X (@goldunhand) · Previously Ordained Ovate &amp; Swynwraig (Welsh Witchcraft)
        </div>
      </div>

      <div class="footer-links">
        <a href="#readings">Readings</a>
        <a href="#spreads">Spreads</a>
        <a href="#spellwork">Spellwork</a>
        <a href="#ethos">Ethos</a>
        <a href="#book">Order via X</a>
      </div>
    </div>
  </footer>

  <script>
    (function () {
      const SERVICES = [
        { id: 'reading-ynm', cat: 'readings', categoryLabel: 'Readings (Non-Interactive)', title: 'Yes / No / Maybe', priceLabel: 'IDR 10k', amount: 10000 },
        { id: 'reading-1q', cat: 'readings', categoryLabel: 'Readings (Non-Interactive)', title: '1 Pertanyaan', priceLabel: 'IDR 20k', amount: 20000 },
        { id: 'reading-15m', cat: 'readings', categoryLabel: 'Readings (Interactive)', title: 'Interactive Session: 15 Menit', priceLabel: 'IDR 25k', amount: 25000 },
        { id: 'reading-30m', cat: 'readings', categoryLabel: 'Readings (Interactive)', title: 'Interactive Session: 30 Menit', priceLabel: 'IDR 50k', amount: 50000 },
        { id: 'reading-45m', cat: 'readings', categoryLabel: 'Readings (Interactive)', title: 'Interactive Session: 45 Menit', priceLabel: 'IDR 70k', amount: 70000 },
        { id: 'reading-60m', cat: 'readings', categoryLabel: 'Readings (Interactive)', title: 'Interactive Session: 60 Menit', priceLabel: 'IDR 90k', amount: 90000 },
        { id: 'spread-quiet-grove', cat: 'spreads', categoryLabel: 'Themed & Special Spreads', title: 'The Quiet Grove: Special Spread', priceLabel: 'IDR 35k', amount: 35000 },
        { id: 'spread-realms', cat: 'spreads', categoryLabel: 'Themed & Special Spreads', title: 'Three Realms Balance (Land, Sea & Sky)', priceLabel: 'IDR 45k', amount: 45000 },
        { id: 'spread-awen', cat: 'spreads', categoryLabel: 'Themed & Special Spreads', title: 'Awen Crossroads & Creative Clarity', priceLabel: 'IDR 40k', amount: 40000 },
        { id: 'spread-wheel', cat: 'spreads', categoryLabel: 'Themed & Special Spreads', title: 'Wheel of the Turning Season', priceLabel: 'IDR 55k', amount: 55000 },
        { id: 'spread-hearth', cat: 'spreads', categoryLabel: 'Themed & Special Spreads', title: 'Hearth & Bond (Ethical Relationship Mirror)', priceLabel: 'IDR 45k', amount: 45000 },
        { id: 'spell-cleansing', cat: 'spellwork', categoryLabel: 'Bespoke Spellwork', title: 'Cleansing & Hearth Shielding', priceLabel: 'IDR 75k', amount: 75000 },
        { id: 'spell-awen', cat: 'spellwork', categoryLabel: 'Bespoke Spellwork', title: 'Awen Clarity & Road-Opening', priceLabel: 'IDR 95k', amount: 95000 },
        { id: 'spell-prosperity', cat: 'spellwork', categoryLabel: 'Bespoke Spellwork', title: 'Prosperity & Rooted Abundance', priceLabel: 'IDR 110k', amount: 110000 },
        { id: 'spell-custom', cat: 'spellwork', categoryLabel: 'Bespoke Spellwork', title: 'Custom Druidry Spellwork Consultation', priceLabel: 'Starts IDR 150k', amount: 150000 }
      ];

      const mobileBtn = document.getElementById('mobileMenuBtn');
      const mobileDrawer = document.getElementById('mobileDrawer');
      mobileBtn.addEventListener('click', () => {
        const isOpen = mobileDrawer.classList.toggle('open');
        mobileBtn.setAttribute('aria-expanded', String(isOpen));
      });
      document.querySelectorAll('.mobile-link').forEach((link) => {
        link.addEventListener('click', () => {
          mobileDrawer.classList.remove('open');
          mobileBtn.setAttribute('aria-expanded', 'false');
        });
      });

      // Spread category filter tabs
      const spreadTabs = document.querySelectorAll('[data-spread-filter]');
      const spreadCards = document.querySelectorAll('#spreadsGrid .service-card');
      spreadTabs.forEach((tab) => {
        tab.addEventListener('click', () => {
          const filter = tab.getAttribute('data-spread-filter');
          spreadTabs.forEach((t) => t.classList.toggle('active', t === tab));
          spreadCards.forEach((card) => {
            const cats = (card.getAttribute('data-spread-cat') || '').split(' ');
            card.style.display = filter === 'all' || cats.includes(filter) ? '' : 'none';
          });
        });
      });

      // Card position accordions
      document.querySelectorAll('.accordion-trigger').forEach((trigger) => {
        trigger.addEventListener('click', () => {
          const panel = trigger.nextElementSibling;
          const isOpen = panel.classList.toggle('open');
          trigger.setAttribute('aria-expanded', String(isOpen));
          trigger.lastElementChild.textContent = isOpen ? '-' : '+';
        });
      });

      // FAQ accordions
      document.querySelectorAll('.faq-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          const body = btn.nextElementSibling;
          const isOpen = body.classList.toggle('open');
          btn.setAttribute('aria-expanded', String(isOpen));
          btn.lastElementChild.textContent = isOpen ? '-' : '+';
        });
      });

      // Order form state
      const serviceSelect = document.getElementById('serviceSelect');
      const summaryTitle = document.getElementById('summaryTitle');
      const summaryPrice = document.getElementById('summaryPrice');
      const qrisAmountNote = document.getElementById('qrisAmountNote');
      const orderRefEl = document.getElementById('orderRefCode');
      const clientNameInput = document.getElementById('clientName');
      const clientXInput = document.getElementById('clientX');
      const orderNotesInput = document.getElementById('orderNotes');
      const noStoryCheckbox = document.getElementById('noStoryCheckbox');
      const nameError = document.getElementById('nameError');
      const xError = document.getElementById('xError');
      const formStatus = document.getElementById('formStatus');
      const dmRevealBox = document.getElementById('dmRevealBox');
      const dmFormatOutput = document.getElementById('dmFormatOutput');
      const dmCopyStatus = document.getElementById('dmCopyStatus');
      const orderTabs = document.querySelectorAll('[data-order-cat]');

      let currentOrderCat = 'all';
      let currentRefCode = generateRefCode(SERVICES[0].amount);

      function formatIdr(amount) {
        return 'IDR ' + amount.toLocaleString('id-ID');
      }

      function generateRefCode(amount) {
        const rand = Math.floor(1000 + Math.random() * 9000);
        const kVal = Math.round(amount / 1000) + 'K';
        return 'GH-' + rand + '-' + kVal;
      }

      function populateServiceSelect(cat, preferredId) {
        const filtered = cat === 'all' ? SERVICES : SERVICES.filter((s) => s.cat === cat);
        serviceSelect.innerHTML = '';
        filtered.forEach((s) => {
          const opt = document.createElement('option');
          opt.value = s.id;
          opt.textContent = s.title + ' - ' + s.priceLabel;
          serviceSelect.appendChild(opt);
        });
        if (preferredId && filtered.some((s) => s.id === preferredId)) {
          serviceSelect.value = preferredId;
        }
        syncServiceSummary(false);
      }

      function getSelectedService() {
        return SERVICES.find((s) => s.id === serviceSelect.value) || SERVICES[0];
      }

      function syncServiceSummary(rotateRef) {
        const svc = getSelectedService();
        const prefix = svc.id === 'spell-custom' ? 'Starts ' : '';
        const formatted = prefix + formatIdr(svc.amount);
        summaryTitle.textContent = svc.title;
        summaryPrice.textContent = svc.priceLabel;
        qrisAmountNote.textContent = formatted;
        if (rotateRef) {
          currentRefCode = generateRefCode(svc.amount);
          orderRefEl.textContent = currentRefCode;
        }
      }

      orderTabs.forEach((tab) => {
        tab.addEventListener('click', () => {
          currentOrderCat = tab.getAttribute('data-order-cat');
          orderTabs.forEach((t) => t.classList.toggle('active', t === tab));
          populateServiceSelect(currentOrderCat);
        });
      });

      serviceSelect.addEventListener('change', () => syncServiceSummary(true));

      noStoryCheckbox.addEventListener('change', () => {
        if (noStoryCheckbox.checked) {
          orderNotesInput.disabled = true;
          orderNotesInput.value = '';
          orderNotesInput.placeholder = 'Mode tanpa cerita aktif: kartu akan dibaca langsung berdasarkan tema pilihanmu.';
        } else {
          orderNotesInput.disabled = false;
          orderNotesInput.placeholder = 'Tulis fokus pertanyaan, tema, atau jadwal preferensi jika ada.';
        }
      });

      // Select / Book / Request Working buttons
      document.querySelectorAll('.select-service-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          const serviceId = btn.getAttribute('data-service-id');
          const svc = SERVICES.find((s) => s.id === serviceId);
          if (!svc) return;
          currentOrderCat = 'all';
          orderTabs.forEach((t) => t.classList.toggle('active', t.getAttribute('data-order-cat') === 'all'));
          populateServiceSelect('all', serviceId);
          syncServiceSummary(true);
          document.getElementById('book').scrollIntoView({ behavior: 'smooth' });
        });
      });

      function normalizeHandle(raw) {
        const cleaned = raw.trim().replace(/^@+/, '');
        return cleaned ? '@' + cleaned : '';
      }

      function validateForm() {
        let valid = true;
        const nameVal = clientNameInput.value.trim();
        const xVal = clientXInput.value.trim().replace(/^@+/, '');

        if (nameVal.length < 2) {
          nameError.textContent = 'Masukkan nama panggilan atau inisial (minimal 2 karakter).';
          valid = false;
        } else {
          nameError.textContent = '';
        }

        if (xVal.length < 2) {
          xError.textContent = 'Masukkan username akun X kamu (minimal 2 karakter).';
          valid = false;
        } else {
          xError.textContent = '';
        }

        return valid;
      }

      function buildDmMessage() {
        const svc = getSelectedService();
        const clientName = clientNameInput.value.trim() || '-';
        const xHandle = normalizeHandle(clientXInput.value) || '@-';
        const notesLine = noStoryCheckbox.checked
          ? 'Catatan: Tanpa cerita (Special / Pre-mapped theme)'
          : 'Topik / Fokus: ' + (orderNotesInput.value.trim() || '-');

        return [
          'Halo @goldunhand, saya ingin memesan layanan berikut via X DM:',
          '- Kode Order: ' + currentRefCode,
          '- Layanan: ' + svc.title + ' (' + svc.priceLabel + ')',
          '- Nama / Inisial: ' + clientName,
          '- Akun X: ' + xHandle,
          '- ' + notesLine,
          'Mohon kirimkan kode QRIS untuk melanjutkan pembayaran.'
        ].join('\n');
      }

      document.getElementById('orderForm').addEventListener('submit', (e) => {
        e.preventDefault();
        if (!validateForm()) {
          formStatus.textContent = 'Periksa kembali kolom yang wajib diisi.';
          return;
        }
        const svc = getSelectedService();
        currentRefCode = generateRefCode(svc.amount);
        orderRefEl.textContent = currentRefCode;
        dmFormatOutput.value = buildDmMessage();
        dmRevealBox.classList.add('open');
        dmCopyStatus.textContent = '';
        formStatus.textContent = 'Format X DM Order siap disalin.';
        dmRevealBox.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
      });

      async function copyText(text, statusEl, successMsg) {
        try {
          await navigator.clipboard.writeText(text);
          statusEl.textContent = successMsg;
        } catch (_) {
          statusEl.textContent = 'Silakan salin teks secara manual dari kotak.';
        }
      }

      document.getElementById('copyRefBtn').addEventListener('click', () => {
        copyText(currentRefCode, formStatus, 'Kode referensi ' + currentRefCode + ' disalin.');
      });

      document.getElementById('copyDmBtn').addEventListener('click', () => {
        copyText(dmFormatOutput.value, dmCopyStatus, 'Format X DM Order disalin ke clipboard.');
      });

      document.getElementById('saveSlipBtn').addEventListener('click', () => {
        const svc = getSelectedService();
        const clientName = clientNameInput.value.trim() || '-';
        const xHandle = normalizeHandle(clientXInput.value) || '@-';
        const isNoStory = noStoryCheckbox.checked;
        const notesVal = isNoStory ? '-' : (orderNotesInput.value.trim() || '-');
        const prefix = svc.id === 'spell-custom' ? 'Starts ' : '';
        const formattedIdr = prefix + formatIdr(svc.amount);

        const slip = [
          '==========================================',
          'GOLDUNHAND GROVE : ORDER SUMMARY SLIP',
          'Exclusively on X: @goldunhand',
          '==========================================',
          'Order Reference : ' + currentRefCode,
          'Service         : ' + svc.title,
          'Category        : ' + svc.categoryLabel,
          'Estimated Fee   : ' + formattedIdr,
          'Client Name     : ' + clientName,
          'X Handle        : ' + xHandle,
          'Backstory Mode  : ' + (isNoStory ? 'Tanpa cerita (No backstory)' : 'With notes'),
          'Notes           : ' + notesVal,
          '==========================================',
          'QRIS is issued directly via X DM after order.',
          'Send this order summary to @goldunhand on X.'
        ].join('\n');

        const blob = new Blob([slip], { type: 'text/plain;charset=utf-8' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = currentRefCode + '-order-slip.txt';
        document.body.appendChild(a);
        a.click();
        a.remove();
        URL.revokeObjectURL(url);
        formStatus.textContent = 'Slip pesanan ' + currentRefCode + ' berhasil diunduh.';
      });

      document.getElementById('resetOrderBtn').addEventListener('click', () => {
        document.getElementById('orderForm').reset();
        orderNotesInput.disabled = false;
        orderNotesInput.placeholder = 'Tulis fokus pertanyaan, tema, atau jadwal preferensi jika ada.';
        nameError.textContent = '';
        xError.textContent = '';
        formStatus.textContent = '';
        dmCopyStatus.textContent = '';
        dmRevealBox.classList.remove('open');
        currentOrderCat = 'all';
        orderTabs.forEach((t) => t.classList.toggle('active', t.getAttribute('data-order-cat') === 'all'));
        populateServiceSelect('all', SERVICES[0].id);
        syncServiceSummary(true);
      });

      // Initial population
      populateServiceSelect('all', SERVICES[0].id);
      orderRefEl.textContent = currentRefCode;
    })();
  </script>
</body>
</html>
