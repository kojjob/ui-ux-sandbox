# LinkHub Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Completely rewrite `linkhub.html` from a warm coral landing page to a dark premium aesthetic with teal accents, Cabinet Grotesk + Inter typography, split hero layout, 12 story-driven sections, and rich animations/micro-interactions.

**Architecture:** Single self-contained HTML file with Tailwind CDN (no build step). All CSS animations defined in a `<style>` block, all interactivity in a `<script>` block at the end of `<body>`. Sections built top-to-bottom following the story-driven flow from the design spec.

**Tech Stack:** HTML5, Tailwind CSS (CDN), Lucide Icons (CDN), Cabinet Grotesk (Fontshare CDN), Inter (Google Fonts CDN), vanilla JavaScript (IntersectionObserver, requestAnimationFrame)

**Spec:** `docs/superpowers/specs/2026-03-23-linkhub-redesign-design.md`

---

## File Structure

- **Modify:** `linkhub.html` — complete rewrite (single file, ~1200-1500 lines)

The file is structured in this order:
1. `<head>` — meta tags, fonts, Tailwind config, Lucide, `<style>` block
2. `<body>` — skip-nav link, then 12 HTML sections in order
3. `<script>` — all JavaScript at the end of body

---

### Task 1: Head, Meta, Tailwind Config, and CSS Animations

**Files:**
- Modify: `linkhub.html` (complete replacement — start fresh)

- [ ] **Step 1: Write the `<head>` section**

Replace the entire file. Write `<!DOCTYPE html>` through the closing `</style>` tag. This includes:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="LinkHub brings your conversations, files, and decisions into one organized space. Your team's favorite place to talk.">
  <meta name="theme-color" content="#14b8a6">

  <!-- Open Graph -->
  <meta property="og:title" content="LinkHub — Your Team's Favorite Place to Talk">
  <meta property="og:description" content="LinkHub brings your conversations, files, and decisions into one organized space. No more lost messages.">
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://linkhub.io">
  <meta property="og:image" content="https://linkhub.io/og-image.png">

  <!-- Twitter Card -->
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="LinkHub — Your Team's Favorite Place to Talk">
  <meta name="twitter:description" content="LinkHub brings your conversations, files, and decisions into one organized space. No more lost messages.">
  <meta name="twitter:image" content="https://linkhub.io/og-image.png">

  <title>LinkHub — Your Team's Favorite Place to Talk</title>

  <!-- Favicon: teal chain-link icon -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Cellipse cx='12' cy='16' rx='7' ry='10' fill='none' stroke='%232dd4bf' stroke-width='2.5' transform='rotate(-30 12 16)'/%3E%3Cellipse cx='20' cy='16' rx='7' ry='10' fill='none' stroke='%232dd4bf' stroke-width='2.5' transform='rotate(30 20 16)'/%3E%3C/svg%3E">

  <!-- Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
  <link href="https://api.fontshare.com/v2/css?f[]=cabinet-grotesk@700,800&display=swap" rel="stylesheet">

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'ui-sans-serif', 'system-ui', 'sans-serif'],
            display: ['Cabinet Grotesk', 'ui-sans-serif', 'system-ui', 'sans-serif'],
          },
          colors: {
            base: {
              950: '#0a0a1a',
              900: '#0f1225',
              800: '#111827',
              700: '#1e293b',
            },
          },
        },
      },
    }
  </script>

  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest/dist/umd/lucide.min.js"></script>

  <style>
    /* ========== SCROLL-TRIGGERED ANIMATIONS ========== */
    .fade-up {
      transform: translateY(40px);
      opacity: 0;
      transition: transform 0.8s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.8s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .fade-up.visible { transform: translateY(0); opacity: 1; }

    .fade-in {
      opacity: 0;
      transition: opacity 0.6s ease;
    }
    .fade-in.visible { opacity: 1; }

    .scale-in {
      transform: scale(0.92);
      opacity: 0;
      transition: transform 0.6s ease, opacity 0.6s ease;
    }
    .scale-in.visible { transform: scale(1); opacity: 1; }

    .slide-right {
      transform: translateX(-40px);
      opacity: 0;
      transition: transform 0.7s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.7s ease;
    }
    .slide-right.visible { transform: translateX(0); opacity: 1; }

    .slide-left {
      transform: translateX(40px);
      opacity: 0;
      transition: transform 0.7s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.7s ease;
    }
    .slide-left.visible { transform: translateX(0); opacity: 1; }

    /* stagger children */
    .stagger > *:nth-child(1) { transition-delay: 100ms; }
    .stagger > *:nth-child(2) { transition-delay: 200ms; }
    .stagger > *:nth-child(3) { transition-delay: 300ms; }
    .stagger > *:nth-child(4) { transition-delay: 400ms; }
    .stagger > *:nth-child(5) { transition-delay: 500ms; }
    .stagger > *:nth-child(6) { transition-delay: 600ms; }
    .stagger > *:nth-child(7) { transition-delay: 700ms; }
    .stagger > *:nth-child(8) { transition-delay: 800ms; }

    /* ========== INFINITE ANIMATIONS ========== */
    @keyframes float-1 {
      0%, 100% { transform: translateY(0) rotate(-1deg); }
      50% { transform: translateY(-8px) rotate(-1deg); }
    }
    @keyframes float-2 {
      0%, 100% { transform: translateY(0) rotate(1deg); }
      50% { transform: translateY(-10px) rotate(1deg); }
    }
    @keyframes float-3 {
      0%, 100% { transform: translateY(0) rotate(-0.5deg); }
      50% { transform: translateY(-6px) rotate(-0.5deg); }
    }
    .float-1 { animation: float-1 3s ease-in-out infinite; }
    .float-2 { animation: float-2 3.5s ease-in-out infinite 0.5s; }
    .float-3 { animation: float-3 4s ease-in-out infinite 1s; }

    @keyframes glow-pulse {
      0%, 100% { box-shadow: 0 0 0 0 rgba(45, 212, 191, 0.4); }
      50% { box-shadow: 0 0 24px 8px rgba(45, 212, 191, 0.15); }
    }
    .cta-glow { animation: glow-pulse 2.5s infinite; }

    @keyframes gradient-shift {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }
    .gradient-shift {
      background-size: 200% 200%;
      animation: gradient-shift 8s ease infinite;
    }

    @keyframes typing {
      0%, 80%, 100% { opacity: 0.3; transform: scale(0.8); }
      40% { opacity: 1; transform: scale(1); }
    }
    .typing-dot:nth-child(1) { animation: typing 1.4s infinite 0s; }
    .typing-dot:nth-child(2) { animation: typing 1.4s infinite 0.2s; }
    .typing-dot:nth-child(3) { animation: typing 1.4s infinite 0.4s; }

    /* ========== MICRO-INTERACTIONS ========== */
    .hover-lift {
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }
    .hover-lift:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 40px rgba(0, 0, 0, 0.3);
    }
    .hover-glow {
      transition: border-color 0.3s ease, box-shadow 0.3s ease;
    }
    .hover-glow:hover {
      border-color: rgba(45, 212, 191, 0.4);
      box-shadow: 0 0 20px rgba(45, 212, 191, 0.1);
    }

    /* ========== UTILITIES ========== */
    .gradient-text {
      background: linear-gradient(135deg, #2dd4bf, #14b8a6);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .nav-blur {
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
    }

    .glass {
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
    }

    /* bar fill animation */
    .bar-fill {
      width: 0;
      transition: width 1.2s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .bar-fill.visible {
      /* width set via inline style */
    }

    /* FAQ accordion */
    .faq-answer {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s ease, padding 0.4s ease;
    }
    /* max-height set dynamically via JS using scrollHeight */
    .faq-chevron {
      transition: transform 0.3s ease;
    }
    .faq-chevron.open {
      transform: rotate(180deg);
    }

    /* custom scrollbar */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #0a0a1a; }
    ::-webkit-scrollbar-thumb { background: #1e293b; border-radius: 4px; }
    ::-webkit-scrollbar-thumb:hover { background: #2dd4bf; }

    /* focus-visible */
    a:focus-visible,
    button:focus-visible {
      outline: 2px solid #2dd4bf;
      outline-offset: 2px;
      border-radius: 8px;
    }

    /* prefers-reduced-motion */
    @media (prefers-reduced-motion: reduce) {
      .fade-up, .fade-in, .scale-in, .slide-right, .slide-left {
        transform: none;
        opacity: 1;
        transition: none;
      }
      .stagger > * { transition-delay: 0ms !important; }
      .float-1, .float-2, .float-3, .cta-glow, .gradient-shift {
        animation: none !important;
      }
      .typing-dot { animation: none !important; opacity: 0.5 !important; }
      .hover-lift, .hover-glow { transition: none; }
      .bar-fill { transition: none; }
      .faq-answer { transition: none; }
      .faq-chevron { transition: none; }
    }

    /* grid background pattern */
    .grid-bg {
      background-image:
        linear-gradient(rgba(45, 212, 191, 0.05) 1px, transparent 1px),
        linear-gradient(90deg, rgba(45, 212, 191, 0.05) 1px, transparent 1px);
      background-size: 40px 40px;
    }
  </style>
</head>
```

- [ ] **Step 2: Open the file in a browser to verify fonts load and no console errors**

Open `linkhub.html` in a browser. Check:
- No 404 errors in DevTools Network tab for fonts, Tailwind, or Lucide
- Cabinet Grotesk and Inter fonts load (check in DevTools > Network > Font)
- Page background should be blank (no body content yet)

- [ ] **Step 3: Commit**

```bash
git add linkhub.html
git commit -m "feat(linkhub): replace head with dark premium theme, teal palette, and animation CSS"
```

---

### Task 2: Body Shell, Skip Nav, and Navigation

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Write the body opening, skip-nav, and navigation section**

After `</head>`, write the `<body>` tag, skip-nav link, and complete `<header>` with navigation:

```html
<body class="bg-base-950 text-slate-200 font-sans antialiased">

  <!-- Skip navigation -->
  <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:top-2 focus:left-2 focus:z-[60] focus:bg-teal-500 focus:text-base-950 focus:px-4 focus:py-2 focus:rounded-lg focus:font-semibold">Skip to main content</a>

  <!-- ===== NAVIGATION ===== -->
  <header class="fixed top-4 left-4 right-4 z-50 nav-blur bg-base-900/80 border border-base-700/60 rounded-2xl shadow-lg" id="navbar">
    <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between" aria-label="Main navigation">

      <!-- Logo -->
      <a href="#" class="flex items-center gap-2">
        <svg width="32" height="32" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <ellipse cx="12" cy="16" rx="7" ry="10" stroke="#2dd4bf" stroke-width="2.5" transform="rotate(-30 12 16)" />
          <ellipse cx="20" cy="16" rx="7" ry="10" stroke="#2dd4bf" stroke-width="2.5" transform="rotate(30 20 16)" />
        </svg>
        <span class="text-xl font-bold text-teal-50 font-display">LinkHub</span>
      </a>

      <!-- Desktop links -->
      <div class="hidden md:flex items-center gap-8">
        <a href="#features" class="text-sm font-medium text-slate-400 hover:text-teal-400 transition-colors">Features</a>
        <a href="#showcase" class="text-sm font-medium text-slate-400 hover:text-teal-400 transition-colors">Showcase</a>
        <a href="#testimonials" class="text-sm font-medium text-slate-400 hover:text-teal-400 transition-colors">Testimonials</a>
        <a href="#pricing" class="text-sm font-medium text-slate-400 hover:text-teal-400 transition-colors">Pricing</a>
      </div>

      <!-- Desktop right buttons -->
      <div class="hidden md:flex items-center gap-3">
        <a href="#" class="text-sm font-medium text-slate-400 hover:text-teal-400 transition-colors">Log in</a>
        <a href="#" class="bg-teal-500 hover:bg-teal-600 text-base-950 px-5 py-2.5 rounded-xl font-semibold text-sm transition-colors">Get Started Free</a>
      </div>

      <!-- Mobile menu button -->
      <button class="md:hidden" id="mobile-menu-btn" aria-label="Toggle menu" aria-expanded="false">
        <i data-lucide="menu" class="w-6 h-6 text-slate-300"></i>
      </button>

    </nav>

    <!-- Mobile menu dropdown -->
    <div id="mobile-menu" class="md:hidden hidden border-t border-base-700 px-4 pb-4 pt-2">
      <a href="#features" class="mobile-link block px-4 py-3 rounded-lg text-sm font-medium text-slate-400 hover:text-teal-400 hover:bg-base-800 transition-colors">Features</a>
      <a href="#showcase" class="mobile-link block px-4 py-3 rounded-lg text-sm font-medium text-slate-400 hover:text-teal-400 hover:bg-base-800 transition-colors">Showcase</a>
      <a href="#testimonials" class="mobile-link block px-4 py-3 rounded-lg text-sm font-medium text-slate-400 hover:text-teal-400 hover:bg-base-800 transition-colors">Testimonials</a>
      <a href="#pricing" class="mobile-link block px-4 py-3 rounded-lg text-sm font-medium text-slate-400 hover:text-teal-400 hover:bg-base-800 transition-colors">Pricing</a>
      <div class="border-t border-base-700 mt-2 pt-2 flex flex-col gap-2">
        <a href="#" class="block px-4 py-3 rounded-lg text-sm font-medium text-slate-400 hover:text-teal-400 transition-colors">Log in</a>
        <a href="#" class="block px-4 py-3 rounded-lg bg-teal-500 hover:bg-teal-600 text-base-950 text-sm font-semibold text-center transition-colors">Get Started Free</a>
      </div>
    </div>
  </header>

  <!-- ===== MAIN CONTENT ===== -->
  <main id="main">
```

- [ ] **Step 2: Preview in browser**

Verify the floating nav renders correctly — dark glassmorphism background, teal logo, navigation links visible on desktop, hamburger on mobile (resize window to check).

- [ ] **Step 3: Commit**

```bash
git add linkhub.html
git commit -m "feat(linkhub): add dark glass navigation with teal branding and mobile menu"
```

---

### Task 3: Hero Section (Split Layout)

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Write the hero section**

After `<main id="main">`, add the complete hero section with `pt-32 sm:pt-40 pb-20 sm:pb-28` (top padding clears the fixed nav):
- Grid background pattern + radial teal glow with `gradient-shift`
- Left side: badge pill, headline with `gradient-text` on "favorite", subheadline, CTA buttons (primary with `cta-glow`, secondary outlined), social proof avatars
- Right side: 3 floating chat message cards with `float-1`, `float-2`, `float-3` classes, third card has `typing-dot` spans
- Animation classes: `fade-up` with `stagger` on left content, `slide-left` on right cards
- All `<img>` tags must include `loading="lazy"` and descriptive `alt` text
- Use Unsplash avatar URLs from the spec:
  - `https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=80&h=80&fit=crop&crop=face`
  - `https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=80&h=80&fit=crop&crop=face`
  - `https://images.unsplash.com/photo-1438761681033-6461ffad8d80?w=80&h=80&fit=crop&crop=face`
  - `https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=80&h=80&fit=crop&crop=face`
  - `https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?w=80&h=80&fit=crop&crop=face`

Layout: `grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-16 items-center` with left column stacked and right column containing the 3 floating cards with relative positioning.

- [ ] **Step 2: Preview in browser**

Verify: split layout on desktop (text left, cards right), stacks on mobile, gradient text renders, floating cards animate, CTA glow pulses, avatars load.

- [ ] **Step 3: Commit**

```bash
git add linkhub.html
git commit -m "feat(linkhub): add split hero with floating chat cards and teal glow effects"
```

---

### Task 4: Logo Bar

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Write the logo bar section**

After hero section closing `</section>`, add:
- Section with `bg-base-900/50 border-y border-base-700/50 py-12`
- "Trusted by teams at" label — `text-xs uppercase tracking-widest text-slate-500`
- 6 company names in a flex/grid row: Vercel, Stripe, Linear, Notion, Figma, Supabase
- Each name: `text-lg font-bold text-slate-600 hover:text-slate-200 transition-colors cursor-default`
- `fade-in stagger` animation classes on the container

- [ ] **Step 2: Preview — verify layout, hover states, responsive behavior**

- [ ] **Step 3: Commit**

```bash
git add linkhub.html
git commit -m "feat(linkhub): add trusted-by logo bar with hover states"
```

---

### Task 5: Features Section (2x2 Grid)

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Write the features section**

Add section with `id="features"` and `py-24 sm:py-32`:
- Section heading: "Everything your team needs" (font-display, teal-50) + subheadline (slate-400)
- 2x2 grid: `grid grid-cols-1 md:grid-cols-2 gap-6`
- Each card: `bg-base-800/50 glass rounded-2xl border border-base-700 p-8 hover-lift hover-glow`
  - Icon circle: `w-12 h-12 rounded-full bg-teal-500/10 flex items-center justify-center` with Lucide icon in `text-teal-400`
  - Title: bold, teal-50
  - Description: slate-400
- 4 cards with content from spec:
  1. `message-square` — Channels & Threads
  2. `video` — Video Huddles
  3. `file-search` — File Sharing & Search
  4. `puzzle` — Integrations
- `fade-up stagger` on the grid container

- [ ] **Step 2: Preview — verify grid layout, glassmorphism effect, hover-lift and hover-glow work**

- [ ] **Step 3: Commit**

```bash
git add linkhub.html
git commit -m "feat(linkhub): add features grid with glass cards and hover micro-interactions"
```

---

### Task 6: Product Showcase (Browser Mockup)

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Write the product showcase section**

Add section with `id="showcase"` and `py-24 sm:py-32`:
- Section heading: "See LinkHub in action"
- Browser chrome frame: `bg-base-800 border border-base-700 rounded-2xl shadow-2xl shadow-teal-500/10 overflow-hidden`
  - Top bar with 3 dots (red, amber, green) and URL bar (`app.linkhub.io/workspace`)
  - Chat UI mockup: flex layout with sidebar + main area
    - **Sidebar:** `w-48 border-r border-base-700 p-4` with channel list (`# general` active in teal, `# design`, `# engineering`, `# random`)
    - **Main chat area:** 4 messages from spec with Unsplash avatars, timestamps, reaction badges (thumbs-up), threaded reply indicator, video huddle message
    - **Right sidebar hint:** A partially visible thread panel (`w-48 border-l border-base-700 p-4 hidden lg:block`) showing reply context — a heading "Thread" with a small preview of Priya's reply. Use `opacity-60` to make it feel like a background panel.
  - Hide left sidebar on mobile (`hidden sm:block`)
- 3 callout pills below: "Threaded replies", "Rich reactions", "Instant search" — small teal-tinted pills
- `scale-in` on browser frame, `fade-up` on pills

- [ ] **Step 2: Preview — verify browser chrome, chat messages render, responsive (sidebar hides on mobile)**

- [ ] **Step 3: Commit**

```bash
git add linkhub.html
git commit -m "feat(linkhub): add product showcase with interactive chat UI mockup"
```

---

### Task 7: Stats Bar

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Write the stats bar section**

Add section with `id="stats"` and `py-16 sm:py-20` and teal gradient background:
- `bg-gradient-to-r from-teal-500/[0.02] via-base-950 to-teal-500/[0.02] border-y border-base-700/30` (approximates the spec's `teal-900/20` — teal at ~1.6% opacity)
- Grid: `grid grid-cols-2 md:grid-cols-4 gap-8`
- 4 stats, each:
  - Number: `text-4xl sm:text-5xl font-display font-bold text-teal-50` with `data-target` attribute for counter animation
  - Suffix span ("+", "%") kept outside the animated number
  - Label: `text-sm text-slate-400 mt-1`
  - `aria-label` on each stat container with the full readable value
- Stats:
  1. `data-target="10"` suffix="M+" — "Messages Sent"
  2. `data-target="99.9"` suffix="%" — "Uptime"
  3. `data-target="8000"` suffix="+" — "Teams"
  4. `data-target="200"` suffix="+" — "Integrations"

- [ ] **Step 2: Preview — numbers should show static values until JS is added in Task 11**

- [ ] **Step 3: Commit**

```bash
git add linkhub.html
git commit -m "feat(linkhub): add stats bar with counter-ready data attributes"
```

---

### Task 8: Testimonials Section

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Write the testimonials section**

Add section with `id="testimonials"` and `py-24 sm:py-32`:
- Section heading: "Teams love LinkHub"
- Grid: `grid grid-cols-1 md:grid-cols-3 gap-6`
- 3 testimonial cards, each:
  - `bg-base-800/50 glass rounded-2xl border border-base-700 p-8 hover-lift`
  - 5 Lucide `star` icons with `fill="#fbbf24" stroke="#fbbf24"` (filled amber)
  - Quote text in `text-slate-200 italic leading-relaxed`
  - Divider: `border-t border-base-700 mt-6 pt-6`
  - Avatar row: Unsplash headshot (`w-12 h-12 rounded-full object-cover`), name (bold, teal-50), role (slate-400)
- **Testimonial content:**
  1. Avatar: `photo-1560250097-0b93528c311a?w=96&h=96&fit=crop&crop=face` — **James Morton**, Head of Engineering, Tessera — "We switched from Slack six months ago and haven't looked back. Threads alone saved us from meeting overload — our async communication improved dramatically."
  2. Avatar: `photo-1573497019940-1c28c88b4f3e?w=96&h=96&fit=crop&crop=face` — **Lisa Nguyen**, Product Lead, Campfire Labs — "LinkHub replaced three tools for us — chat, file sharing, and video calls. The search is lightning fast. I can find any decision we've ever made in seconds."
  3. Avatar: `photo-1519085360753-af0119f7cbe7?w=96&h=96&fit=crop&crop=face` — **Daniel Okafor**, CTO, NovaBridge — "End-to-end encryption was the dealbreaker. We handle sensitive client data and LinkHub is the only team chat platform that met our security requirements out of the box."
- All avatar `<img>` tags must include `loading="lazy"` and descriptive `alt` text
- `fade-up stagger` on the grid

- [ ] **Step 2: Preview — verify cards, star rendering, avatars load, hover-lift works**

- [ ] **Step 3: Commit**

```bash
git add linkhub.html
git commit -m "feat(linkhub): add testimonials grid with glass cards and amber star ratings"
```

---

### Task 9: Comparison Table

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Write the comparison table section**

Add section with `py-24 sm:py-32`:
- Section heading: "How LinkHub compares"
- Table wrapper: `bg-base-800/50 glass rounded-2xl border border-base-700 overflow-hidden`
- Mobile wrapper: `overflow-x-auto` with subtle right-fade gradient hint. Feature column and LinkHub column cells use `sticky left-0 z-10 bg-base-800` so they stay visible while scrolling horizontally on mobile.
- `<table>` with `w-full text-left`:
  - Header row: Feature | LinkHub (teal bg header cell) | Slack | Teams
  - 7 data rows from the spec matrix:
    1. Channels & Threads: Check | Check | Check
    2. Video Huddles: Check | "Paid only" | Check
    3. Full-text File Search: Check | X | Check
    4. 200+ Integrations: Check | Check | X
    5. End-to-end Encryption: Check | X | X
    6. Free Tier: "Up to 10 users" | "1 user" | X
    7. Storage: bar-fill row — LinkHub 100% (teal), Slack 5%, Teams 10%
  - Check = `<i data-lucide="check" class="w-5 h-5 text-teal-400">`
  - X = `<i data-lucide="x" class="w-5 h-5 text-slate-600">`
  - Bar fills: `<div class="bar-fill h-2 rounded-full bg-teal-400" data-width="100%">` (width set by JS)
- LinkHub column cells get `border-l-2 border-teal-500/30 bg-teal-500/5`
- `fade-up` on the table container

- [ ] **Step 2: Preview — verify table renders, mobile horizontal scroll works, LinkHub column highlighted**

- [ ] **Step 3: Commit**

```bash
git add linkhub.html
git commit -m "feat(linkhub): add comparison table with bar-fill storage metrics"
```

---

### Task 10: Pricing Section

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Write the pricing section**

Add section with `id="pricing"` and `py-24 sm:py-32`:
- Section heading: "Simple, transparent pricing"
- Grid: `grid grid-cols-1 md:grid-cols-3 gap-6 items-start`
- 3 tier cards:

**Free:**
- `bg-base-800/50 glass rounded-2xl border border-base-700 p-8 hover-lift`
- "Free" title, "$0" price (font-display text-4xl), "/month"
- Features with `check` icons: Up to 10 members, Basic channels, 5GB storage, Community support
- CTA: outlined button `border border-base-700 text-slate-200 hover:border-teal-400`

**Pro (highlighted):**
- `bg-base-800/50 glass rounded-2xl border-2 border-teal-500 p-8 hover-lift scale-105 shadow-lg shadow-teal-500/10`
- "Most Popular" badge: `bg-amber-400 text-base-950 text-xs font-bold px-3 py-1 rounded-full`
- "Pro" title, "$8" price, "/user/month"
- Features: Unlimited members, Video huddles, 100GB storage, Priority support, Advanced search, Custom integrations
- CTA: filled teal button `bg-teal-500 hover:bg-teal-600 text-base-950`

**Enterprise:**
- Same base styling as Free card
- "Enterprise" title, "Custom" price
- Features: SSO/SAML, Audit logs, 99.99% SLA, Dedicated support, Unlimited storage, Custom data retention
- CTA: outlined button, text "Contact Sales"

- `fade-up stagger` on the grid

- [ ] **Step 2: Preview — verify Pro card is elevated and highlighted, responsive stacking**

- [ ] **Step 3: Commit**

```bash
git add linkhub.html
git commit -m "feat(linkhub): add pricing tiers with highlighted Pro plan and teal accents"
```

---

### Task 11: FAQ Accordion

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Write the FAQ section**

Add section with `py-24 sm:py-32`:
- Section heading: "Frequently asked questions"
- Container: `max-w-3xl mx-auto`
- 6 FAQ items, each:
  - `<div class="border-b border-base-700">`
  - Button: `w-full flex items-center justify-between py-5 text-left` with question text (font-semibold, teal-50) and `<i data-lucide="chevron-down" class="faq-chevron w-5 h-5 text-slate-400">`
  - Answer div: `class="faq-answer"` with `<p class="pb-5 text-slate-400 leading-relaxed">`
  - `aria-expanded="false"` on button, `id` and `aria-controls` linking button to answer
- All 6 Q&A pairs from the spec
- `fade-up` on the container

- [ ] **Step 2: Preview — verify questions render, answers hidden (JS will activate in Task 13)**

- [ ] **Step 3: Commit**

```bash
git add linkhub.html
git commit -m "feat(linkhub): add FAQ accordion with 6 questions and teal styling"
```

---

### Task 12: CTA Banner and Footer

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Write the CTA banner section**

Add section with teal gradient:
- `bg-gradient-to-r from-teal-600 via-teal-500 to-teal-400` with `py-20 sm:py-24`
- Grid background overlay: `grid-bg` class reused but with `rgba(10,10,26,0.1)` lines
- 3 decorative radial gradient circles (absolute positioned, `pointer-events-none`):
  - Top-left: `w-[300px] h-[300px] bg-teal-400/5 rounded-full blur-3xl absolute -top-20 -left-20`
  - Bottom-right: `w-[400px] h-[400px] bg-teal-400/10 rounded-full blur-3xl absolute -bottom-20 -right-20`
  - Center: `w-[200px] h-[200px] bg-teal-400/5 rounded-full blur-3xl absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2`
- Centered content: headline "Ready to bring your team together?" (font-display, text-3xl sm:text-4xl, base-950)
- Subheadline: "Start free. No credit card required." (base-950/70)
- CTA button: `bg-base-950 text-white hover:bg-base-800 px-8 py-4 rounded-2xl font-semibold` + Lucide `ArrowRight`
- `fade-up` animation

- [ ] **Step 2: Write the footer**

After CTA banner, add:
- `</main>` closing tag
- `<footer class="bg-base-900 border-t border-base-700 py-16">`
- Top row: logo + tagline
- 4-column grid (`grid grid-cols-2 md:grid-cols-4 gap-8 mt-12`):
  - Product, Company, Resources, Legal — column headings in teal-50 font-semibold, links in slate-400 hover:white
- Bottom row: copyright + social icons (Lucide `twitter`, `github`, `linkedin`) with `text-slate-400 hover:text-teal-400`
- Close `</footer>`. Write `</body>` and `</html>` at the very end of the file. In Task 13, insert the `<script>` block just before the `</body>` tag.

- [ ] **Step 3: Preview — verify teal gradient banner, footer columns, social icons**

- [ ] **Step 4: Commit**

```bash
git add linkhub.html
git commit -m "feat(linkhub): add teal CTA banner and 4-column footer"
```

---

### Task 13: JavaScript — All Interactivity

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Write the `<script>` block before `</body>`**

Add a single `<script>` tag containing all JavaScript. The script should include:

**1. Lucide icon initialization:**
```javascript
lucide.createIcons();
```

**2. IntersectionObserver for scroll animations:**
```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.1, rootMargin: '0px 0px -50px 0px' });

document.querySelectorAll('.fade-up, .fade-in, .scale-in, .slide-right, .slide-left').forEach(el => {
  observer.observe(el);
});
```

**3. Mobile nav toggle:**
```javascript
const mobileBtn = document.getElementById('mobile-menu-btn');
const mobileMenu = document.getElementById('mobile-menu');
const menuIcon = mobileBtn.querySelector('[data-lucide]');

mobileBtn.addEventListener('click', () => {
  const isOpen = !mobileMenu.classList.contains('hidden');
  mobileMenu.classList.toggle('hidden');
  mobileBtn.setAttribute('aria-expanded', !isOpen);
  // Swap icon
  menuIcon.setAttribute('data-lucide', isOpen ? 'menu' : 'x');
  lucide.createIcons();
});

// Close mobile menu on link click
document.querySelectorAll('.mobile-link').forEach(link => {
  link.addEventListener('click', () => {
    mobileMenu.classList.add('hidden');
    mobileBtn.setAttribute('aria-expanded', 'false');
    menuIcon.setAttribute('data-lucide', 'menu');
    lucide.createIcons();
  });
});
```

**4. Navbar shadow on scroll:**
```javascript
const navbar = document.getElementById('navbar');
window.addEventListener('scroll', () => {
  if (window.scrollY > 20) {
    navbar.style.boxShadow = '0 8px 32px rgba(0, 0, 0, 0.4)';
  } else {
    navbar.style.boxShadow = '';
  }
}, { passive: true });
```

**5. Smooth scroll for anchor links:**
```javascript
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
  anchor.addEventListener('click', (e) => {
    const target = document.querySelector(anchor.getAttribute('href'));
    if (target) {
      e.preventDefault();
      target.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }
  });
});
```

**6. FAQ accordion (with keyboard navigation):**
```javascript
const faqButtons = Array.from(document.querySelectorAll('[data-faq-btn]'));

function toggleFaq(btn) {
  const answer = document.getElementById(btn.getAttribute('aria-controls'));
  const chevron = btn.querySelector('.faq-chevron');
  const isOpen = answer.classList.contains('open');

  // Close all others
  document.querySelectorAll('.faq-answer.open').forEach(openAnswer => {
    openAnswer.classList.remove('open');
    openAnswer.style.maxHeight = '0';
  });
  document.querySelectorAll('.faq-chevron.open').forEach(openChevron => {
    openChevron.classList.remove('open');
  });
  faqButtons.forEach(b => b.setAttribute('aria-expanded', 'false'));

  // Toggle clicked
  if (!isOpen) {
    answer.classList.add('open');
    answer.style.maxHeight = answer.scrollHeight + 'px';
    chevron.classList.add('open');
    btn.setAttribute('aria-expanded', 'true');
  }
}

faqButtons.forEach(btn => {
  btn.addEventListener('click', () => toggleFaq(btn));
  btn.addEventListener('keydown', (e) => {
    const index = faqButtons.indexOf(btn);
    if (e.key === 'ArrowDown') {
      e.preventDefault();
      faqButtons[(index + 1) % faqButtons.length].focus();
    } else if (e.key === 'ArrowUp') {
      e.preventDefault();
      faqButtons[(index - 1 + faqButtons.length) % faqButtons.length].focus();
    } else if (e.key === 'Home') {
      e.preventDefault();
      faqButtons[0].focus();
    } else if (e.key === 'End') {
      e.preventDefault();
      faqButtons[faqButtons.length - 1].focus();
    }
  });
});
```

**7. Counter animation:**
```javascript
function animateCounter(el) {
  const target = parseFloat(el.getAttribute('data-target'));
  const isDecimal = target % 1 !== 0;
  const duration = 2000;
  const start = performance.now();

  function update(now) {
    const elapsed = now - start;
    const progress = Math.min(elapsed / duration, 1);
    const eased = 1 - Math.pow(1 - progress, 3); // ease-out cubic
    const current = target * eased;
    el.textContent = isDecimal ? current.toFixed(1) : Math.floor(current).toLocaleString();
    if (progress < 1) requestAnimationFrame(update);
  }
  requestAnimationFrame(update);
}

const counterObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.querySelectorAll('[data-target]').forEach(animateCounter);
      counterObserver.unobserve(entry.target);
    }
  });
}, { threshold: 0.3 });

const statsSection = document.getElementById('stats');
if (statsSection) counterObserver.observe(statsSection);
```

**8. Bar-fill animation:**
```javascript
const barObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.querySelectorAll('.bar-fill').forEach(bar => {
        bar.style.width = bar.getAttribute('data-width');
      });
      barObserver.unobserve(entry.target);
    }
  });
}, { threshold: 0.3 });

document.querySelectorAll('.bar-fill').forEach(bar => {
  barObserver.observe(bar.closest('tr') || bar.parentElement);
});
```

- [ ] **Step 2: Preview the complete page — test all interactions**

Verify each interaction works:
- [ ] Scroll animations fire as sections enter viewport
- [ ] Mobile nav opens/closes, icon swaps, links close menu
- [ ] Navbar shadow appears on scroll
- [ ] Smooth scroll to sections via nav links
- [ ] FAQ accordion opens/closes, only one open at a time, chevron rotates
- [ ] Counter numbers animate up when stats section scrolls into view
- [ ] Bar fills animate in comparison table
- [ ] Floating cards animate in hero
- [ ] CTA glow pulses
- [ ] `prefers-reduced-motion` — verify in DevTools (Rendering > Emulate prefers-reduced-motion)

- [ ] **Step 3: Fix any issues found during testing**

- [ ] **Step 4: Commit**

```bash
git add linkhub.html
git commit -m "feat(linkhub): add all JavaScript interactivity — scroll animations, counters, FAQ, nav toggle"
```

---

### Task 14: Final Polish and Verification

**Files:**
- Modify: `linkhub.html` (minor tweaks only)

- [ ] **Step 1: Cross-browser check**

Open in Chrome, Firefox, and Safari. Check:
- Glassmorphism (`backdrop-filter`) renders in all browsers
- Fonts load correctly
- Animations are smooth (no jank)
- No layout shifts

- [ ] **Step 2: Responsive check**

Test at these breakpoints:
- 375px (iPhone SE)
- 390px (iPhone 14)
- 768px (iPad)
- 1024px (iPad landscape)
- 1440px (desktop)
- 1920px (large desktop)

Key things to verify:
- Hero stacks to single column on mobile
- Comparison table scrolls horizontally on mobile
- Pricing cards stack on mobile
- Nav switches to hamburger on mobile
- No horizontal overflow at any breakpoint

- [ ] **Step 3: Accessibility check**

- Tab through the entire page — verify focus order is logical
- Skip nav link works (visible on focus, jumps to main)
- FAQ keyboard navigation (Enter/Space toggles)
- Screen reader test: stat numbers have aria-labels
- All images have alt text
- All buttons have aria-labels

- [ ] **Step 4: Performance check**

- Open DevTools > Lighthouse > run audit
- Check that no images are blocking render
- Verify `loading="lazy"` on all images
- Check CSS animations use `transform`/`opacity` only (GPU composited)

- [ ] **Step 5: Fix any issues found**

- [ ] **Step 6: Final commit**

```bash
git add linkhub.html
git commit -m "fix(linkhub): polish responsive layout, accessibility, and cross-browser fixes"
```
