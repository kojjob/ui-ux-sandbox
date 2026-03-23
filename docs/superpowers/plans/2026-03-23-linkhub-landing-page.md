# LinkHub Landing Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a self-contained landing page (`linkhub.html`) for LinkHub, a team communication SaaS, with a warm & approachable design using Tailwind CDN, Lucide icons, and Unsplash images.

**Architecture:** Single HTML file with inline Tailwind config, `<style>` block for animations, and `<script>` block for interactivity (scroll animations, mobile menu, FAQ accordion). Follows the same self-contained pattern as `index.html` (Pulse).

**Tech Stack:** HTML5, Tailwind CSS (CDN), Lucide Icons (CDN), Plus Jakarta Sans (Google Fonts), Unsplash images, vanilla JavaScript.

**Spec:** `docs/superpowers/specs/2026-03-23-linkhub-landing-page-design.md`

---

## File Structure

- **Create:** `linkhub.html` — the complete landing page (single file, ~800-900 lines)

---

### Task 1: Document Head & Global Styles

**Files:**
- Create: `linkhub.html`

- [ ] **Step 1: Create the HTML file with `<head>` block**

Write the full `<!DOCTYPE html>` through closing `</head>`. Include:
- Meta tags (charset, viewport, description, theme-color, Open Graph, Twitter Card)
- Title: `LinkHub — Your Team's Favorite Place to Talk`
- Favicon: inline SVG data URI — a coral chain-link icon
- Google Fonts: Plus Jakarta Sans (weights 400, 500, 600, 700)
- Tailwind CDN script: `https://cdn.tailwindcss.com`
- Tailwind config script block extending:
  - `fontFamily.sans` → Plus Jakarta Sans
  - `colors.coral` → `{ 50: '#FFF5F5', 100: '#FED7D7', 200: '#FEB2B2', 400: '#FC8181', 500: '#F97066', 600: '#E53E3E' }`
- Lucide Icons script: `https://unpkg.com/lucide@latest/dist/umd/lucide.min.js`

- [ ] **Step 2: Add the `<style>` block with all CSS animations**

Inside `<head>`, add `<style>` with:
- `.fade-up` — translateY(32px)→0, opacity 0→1, 0.7s cubic-bezier(0.22,1,0.36,1)
- `.fade-in` — opacity 0→1, 0.6s ease
- `.scale-in` — scale(0.9)→1, opacity 0→1, 0.5s ease
- `.visible` modifier on each that removes transform/sets opacity:1
- `.stagger > *:nth-child(n)` — transition-delay at 100ms intervals (1-6)
- `@media (prefers-reduced-motion: reduce)` — disable all animations
- `.gradient-text` — coral gradient with `background-clip: text`
- `.cta-glow` — box-shadow pulse keyframe, 2.5s infinite, disabled under reduced-motion
- `.nav-blur` — `backdrop-filter: blur(16px)`
- Custom scrollbar (`::-webkit-scrollbar`) in warm tones
- `focus-visible` ring styles: `a:focus-visible, button:focus-visible { outline: 2px solid #F97066; outline-offset: 2px; border-radius: 8px; }`

- [ ] **Step 3: Open `<body>` tag**

```html
<body class="bg-coral-50 text-stone-800 font-sans antialiased">
```

Then open a `<main>` tag after the `<header>` (closed before `<footer>` in Task 10) for semantic HTML.

- [ ] **Step 4: Verify in browser**

Open `linkhub.html` in a browser. Confirm:
- Page loads with warm cream background
- No console errors from Tailwind or Lucide CDN
- Font loads (check DevTools Network tab)

---

### Task 2: Navigation

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Add the `<header>` navigation block**

After opening `<body>`, add:
- `<header>` — fixed, `top-4 left-4 right-4`, `z-50`, `nav-blur`, `bg-orange-50/80`, `border border-orange-200/60`, `rounded-2xl`, `shadow-lg`, `id="navbar"`
- `<nav>` — `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between`, `aria-label="Main navigation"`
- Logo: `<a>` with inline SVG chain-link icon (two interlocking oval paths, stroke coral-500) + `<span>` "LinkHub" in `text-xl font-bold text-stone-800`
- Desktop links (`hidden md:flex items-center gap-8`): Features, How It Works, Testimonials, Pricing — `text-sm font-medium text-stone-600 hover:text-coral-500 transition-colors`
- Right buttons (`hidden md:flex items-center gap-3`): "Log in" text link + "Get Started Free" `bg-coral-500 hover:bg-coral-600 text-white px-5 py-2.5 rounded-xl font-semibold text-sm`
- Mobile menu button (`md:hidden`): `id="mobile-menu-btn"`, `aria-label="Toggle menu"`, `aria-expanded="false"` — uses Lucide `menu` icon placeholder (will be initialized by `lucide.createIcons()`)

- [ ] **Step 2: Add mobile menu dropdown**

Below `</nav>`, inside `<header>`:
- `<div id="mobile-menu" class="md:hidden hidden border-t border-orange-100 px-4 pb-4 pt-2">`
- Same links as desktop, stacked vertically with `mobile-link` class, `px-4 py-3 rounded-lg`
- Bottom section: "Log in" + "Get Started Free" stacked with `border-t border-orange-100 mt-2 pt-2`

- [ ] **Step 3: Verify in browser**

Open page. Confirm:
- Navbar is floating, rounded, blurred background visible on scroll
- Desktop links visible on wide viewport, hidden on narrow
- Mobile hamburger icon visible on narrow viewport
- Lucide icons render (chain-link logo SVG is custom, hamburger uses `<i data-lucide="menu">`)

---

### Task 3: Hero Section

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Add hero section structure**

After `</header>`, add:
- `<section id="hero" class="relative pt-32 pb-20 sm:pt-40 sm:pb-28 overflow-hidden">`
- Background blobs: two `absolute -z-10` divs with `bg-coral-200/20` and `bg-coral-300/10`, `rounded-full blur-3xl`, positioned top-left and bottom-right
- Content wrapper: `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8` → `max-w-4xl mx-auto text-center`

- [ ] **Step 2: Add hero content (badge, headline, subheadline, CTAs)**

Inside the content wrapper:
- Badge: `fade-up inline-flex items-center gap-2 px-4 py-1.5 bg-coral-100 border border-coral-200 rounded-full text-sm font-medium text-coral-600 mb-8` — Lucide `<i data-lucide="video" class="w-4 h-4">` + "Now with video huddles"
- Headline: `fade-up text-4xl sm:text-5xl md:text-6xl lg:text-7xl font-bold tracking-tight leading-[1.1] mb-6 text-stone-800` — `Your team's` `<br>` `<span class="gradient-text">favorite</span> place to talk.`
- Subheadline: `fade-up text-lg sm:text-xl text-stone-500 max-w-2xl mx-auto mb-10 leading-relaxed`
- CTA group: `fade-up flex flex-col sm:flex-row items-center justify-center gap-4 mb-12`
  - Primary: `cta-glow w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 bg-coral-500 hover:bg-coral-600 text-white font-semibold text-lg rounded-2xl transition-colors shadow-lg shadow-coral-500/25` — text + Lucide `arrow-right`
  - Secondary: `w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 bg-white/60 hover:bg-white border border-orange-200 text-stone-700 font-semibold text-lg rounded-2xl transition-colors` — Lucide `play` + text

- [ ] **Step 3: Add social proof strip**

Below CTAs:
- `fade-up flex flex-col items-center gap-3`
- 5 avatar images: `flex -space-x-3`, each `w-10 h-10 rounded-full border-2 border-white object-cover loading="lazy"` with Unsplash portrait URLs (`?w=80&h=80&fit=crop&crop=face`)
- Text: `Loved by <span class="font-bold text-stone-800">8,000+</span> teams worldwide`

- [ ] **Step 4: Add hero visual (chat UI mockup)**

Below social proof, `fade-up mt-16 max-w-5xl mx-auto`:
- Browser chrome wrapper: `rounded-2xl border border-orange-200/60 bg-white/60 shadow-2xl shadow-coral-500/10 overflow-hidden`
- Chrome bar: traffic light dots (red/amber/green circles) + URL bar showing `app.linkhub.io/workspace`
- Chat mockup content: `p-6 sm:p-8 bg-gradient-to-br from-white to-orange-50/50`
  - Left sidebar: `hidden sm:block w-48` with channel list (#general, #design, #engineering) using `<i data-lucide="hash">` icons
  - Main chat area: 3-4 message rows, each with:
    - Unsplash avatar (`w-8 h-8 rounded-full`)
    - Name (bold) + timestamp (muted)
    - Message text
    - One message with a "2 replies" thread indicator
    - One message with reaction badges (thumbs-up count)

- [ ] **Step 5: Verify in browser**

Confirm:
- Hero text renders with coral gradient on "favorite"
- CTA glow animation pulses on primary button
- Avatar images load from Unsplash
- Chat mockup looks like a real product screenshot
- Responsive: stacks properly on mobile

---

### Task 4: Logo Bar

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Add logo bar section**

After `</section>` (hero), add:
- `<section class="py-12 border-y border-orange-100 bg-white/40" aria-label="Trusted by leading companies">`
- `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`
- Label: `text-center text-sm font-medium text-stone-400 mb-8 uppercase tracking-widest` — "Trusted by teams at"
- 6 company names: `flex flex-wrap items-center justify-center gap-x-12 gap-y-6 stagger`
- Each: `fade-in text-2xl font-bold text-stone-300 hover:text-stone-500 transition-colors duration-300 cursor-default select-none`
- Companies: Vercel, Stripe, Linear, Notion, Figma, Supabase

- [ ] **Step 2: Verify in browser**

Confirm logo bar renders between hero and features, with muted text that darkens on hover.

---

### Task 5: Features Section

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Add features section with heading**

After logo bar:
- `<section id="features" class="py-20 sm:py-28">`
- Centered heading: `text-3xl sm:text-4xl font-bold text-stone-800 mb-4` — "Everything your team needs"
- Subheadline: `text-lg text-stone-500 max-w-2xl mx-auto mb-16` — "Stop juggling five different apps. LinkHub replaces your scattered tools with one organized workspace."

- [ ] **Step 2: Add 4 feature cards in a 2x2 grid**

- Grid: `grid grid-cols-1 md:grid-cols-2 gap-6 max-w-4xl mx-auto stagger`
- Each card: `fade-up bg-white/80 rounded-2xl border border-orange-100 shadow-sm p-8`
  - Icon circle: `w-12 h-12 rounded-full bg-coral-100 flex items-center justify-center mb-4` with Lucide icon `class="w-6 h-6 text-coral-500"`
  - Title: `text-lg font-bold text-stone-800 mb-2`
  - Description: `text-stone-500 leading-relaxed`
- Cards with Lucide icon names:
  1. `message-square` — Channels & Threads
  2. `video` — Video Huddles
  3. `file-search` — File Sharing & Search
  4. `puzzle` — Integrations

- [ ] **Step 3: Verify in browser**

Confirm 2x2 grid on desktop, single column on mobile, icons render in coral circles.

---

### Task 6: How It Works Section

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Add how-it-works section**

After features:
- `<section id="how-it-works" class="py-20 sm:py-28 bg-white/40">`
- Centered heading: "Up and running in minutes" + subheadline
- Grid: `grid grid-cols-1 md:grid-cols-3 gap-12 max-w-5xl mx-auto stagger`

- [ ] **Step 2: Add 3 step cards**

Each step:
- `fade-up text-center`
- Numbered circle: `w-10 h-10 rounded-full bg-coral-500 text-white font-bold flex items-center justify-center mx-auto mb-6`
- Unsplash photo: `rounded-xl aspect-video object-cover w-full mb-6 shadow-md loading="lazy"` — use real Unsplash photo URLs:
  1. Laptop on desk: `https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=600&h=400&fit=crop`
  2. Team collaboration: `https://images.unsplash.com/photo-1522071820081-009f0129c71c?w=600&h=400&fit=crop`
  3. Person smiling at screen: `https://images.unsplash.com/photo-1573497019940-1c28c88b4f3e?w=600&h=400&fit=crop`
- Title: `text-lg font-bold text-stone-800 mb-2`
- Description: `text-stone-500`

- [ ] **Step 3: Add decorative connector line (desktop only)**

Between the numbered circles on desktop, use a `hidden md:block` absolute-positioned dashed line:
- Position a `border-t-2 border-dashed border-orange-200` element spanning between step 1 and step 3 circles, centered vertically with the number circles
- Use a relative wrapper on the grid with the line absolutely positioned

- [ ] **Step 4: Verify in browser**

Confirm 3-column layout on desktop, images load, connector line visible on wide screens, stacks vertically on mobile.

---

### Task 7: Testimonials Section

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Add testimonials section**

After how-it-works:
- `<section id="testimonials" class="py-20 sm:py-28">`
- Centered heading: "Teams love LinkHub"
- Grid: `grid grid-cols-1 md:grid-cols-3 gap-6 max-w-5xl mx-auto stagger`
- On mobile: add `flex overflow-x-auto snap-x snap-mandatory gap-6 pb-4` and each card gets `snap-center min-w-[85vw] sm:min-w-0` for horizontal scroll with snap

- [ ] **Step 2: Add 3 testimonial cards**

Each card: `fade-up bg-white rounded-2xl shadow-sm border border-orange-100 p-8`
- 5 star icons: `flex gap-1 mb-4` — each `<i data-lucide="star" class="w-5 h-5 fill-amber-400 text-amber-400">`
- Quote: `text-stone-600 italic leading-relaxed mb-6` — realistic quotes:
  1. "LinkHub replaced three tools for us overnight. Our team actually enjoys communicating now — threaded conversations changed everything."
  2. "The video huddles feature is magic. No more 'let me schedule a meeting' — just click and talk. Our remote team has never been more connected."
  3. "We moved from Slack and haven't looked back. The file search alone saves us hours every week. Everything is right where you need it."
- Divider: `border-t border-orange-100 pt-4 mt-auto`
- Author row: `flex items-center gap-3`
  - Unsplash headshot: `w-12 h-12 rounded-full object-cover loading="lazy"` — use distinct portrait URLs with `?w=96&h=96&fit=crop&crop=face`
  - Name: `font-bold text-stone-800 text-sm`
  - Role: `text-stone-400 text-sm`
- Authors:
  1. Sarah Chen — Head of Product, Aura Labs
  2. Marcus Rodriguez — Engineering Lead, Baseform
  3. Emily Nakamura — Operations Director, Clearpath

- [ ] **Step 3: Verify in browser**

Confirm 3 cards side by side on desktop, star icons filled amber, photos load, clean layout.

---

### Task 8: Pricing Section

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Add pricing section with heading**

After testimonials:
- `<section id="pricing" class="py-20 sm:py-28 bg-white/40">`
- Centered heading: "Simple, transparent pricing"
- Subheadline: "Start free, upgrade when you're ready. No surprises."
- Grid: `grid grid-cols-1 md:grid-cols-3 gap-6 max-w-5xl mx-auto items-start stagger`

- [ ] **Step 2: Add Free tier card**

`fade-up bg-white rounded-2xl border border-orange-100 p-8`:
- Tier name: `text-lg font-bold text-stone-800`
- Price: `text-4xl font-bold text-stone-800 mt-2` — "$0" + `<span class="text-base font-normal text-stone-400">/month</span>`
- Description: `text-stone-500 mt-2 mb-6`
- Feature list: `space-y-3` — each row: `flex items-center gap-3` with `<i data-lucide="check" class="w-5 h-5 text-coral-500">` + text
- Features: Up to 10 members, Basic channels & threads, 5GB file storage, Community support
- CTA: `w-full mt-8 px-6 py-3 rounded-xl border-2 border-orange-200 text-stone-700 font-semibold hover:bg-orange-50 transition-colors text-center` — "Get Started"

- [ ] **Step 3: Add Pro tier card (highlighted)**

`fade-up bg-white rounded-2xl border-2 border-coral-500 p-8 shadow-xl shadow-coral-500/10 md:scale-105 relative`:
- "Most Popular" badge: `absolute -top-4 left-1/2 -translate-x-1/2 px-4 py-1 bg-amber-400 text-stone-800 text-xs font-bold rounded-full uppercase tracking-wide`
- Same structure as Free but:
  - Price: "$8" + "/user/month"
  - Features: Unlimited members, Video huddles, 100GB storage, Priority support, Advanced integrations
  - CTA: `w-full mt-8 px-6 py-3 rounded-xl bg-coral-500 hover:bg-coral-600 text-white font-semibold transition-colors text-center` — "Start 14-Day Trial"

- [ ] **Step 4: Add Enterprise tier card**

Same card structure as Free:
- Price: "Custom" (no per-month text)
- Features: Everything in Pro, SSO & SAML, Audit logs, Dedicated account manager, 99.99% SLA, Custom integrations
- CTA: outlined style — "Contact Sales"

- [ ] **Step 5: Verify in browser**

Confirm 3 cards, Pro is elevated and highlighted with coral border + badge, check icons render, responsive stacking on mobile.

---

### Task 9: FAQ Section

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Add FAQ section structure**

After pricing:
- `<section class="py-20 sm:py-28">`
- Centered heading: "Frequently asked questions"
- Container: `max-w-3xl mx-auto`

- [ ] **Step 2: Add 6 FAQ items**

Each item: `border-b border-orange-100`
- Button: `w-full flex items-center justify-between py-5 text-left cursor-pointer group` with `data-faq` attribute (required for JS accordion in Task 11)
  - Question text: `font-bold text-stone-800 group-hover:text-coral-500 transition-colors`
  - Chevron: `<i data-lucide="chevron-down" class="w-5 h-5 text-stone-400 transition-transform duration-300">` — rotates 180deg when open
- Answer div: `hidden pb-5 text-stone-500 leading-relaxed` — toggled by JS
- Questions & answers:
  1. Is there a free trial? — Free plan is free forever. Pro comes with a 14-day free trial, no credit card required.
  2. Can I import from Slack? — Yes! One-click import brings over your channels, message history, and files.
  3. How secure is LinkHub? — End-to-end encryption for all messages. SOC 2 Type II certified and fully GDPR compliant.
  4. What integrations do you support? — 200+ integrations including GitHub, Figma, Google Drive, Jira, and more. Plus a public API for custom integrations.
  5. Can I use LinkHub on mobile? — Native iOS and Android apps with full feature parity. Everything syncs in real time.
  6. How does billing work? — Pay monthly or annually (save 20%). Cancel anytime with no penalties.

- [ ] **Step 3: Verify in browser**

Confirm FAQ renders, items are clickable (JS not wired yet — that comes in Task 11). Visually verify spacing and typography.

---

### Task 10: Footer

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Add footer**

After FAQ section:
- `<footer class="bg-orange-50 border-t border-orange-100 py-16">`
- Top row: `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`
  - `grid grid-cols-2 md:grid-cols-5 gap-8`
  - Column 1 (spans 2 on md): LinkHub logo (same SVG + wordmark) + tagline "Your team's favorite place to talk." in `text-stone-400 text-sm mt-3`
  - Column 2 — **Product:** Features, Pricing, Integrations, Changelog — `text-sm text-stone-500 hover:text-coral-500`
  - Column 3 — **Company:** About, Blog, Careers, Press
  - Column 4 — **Resources:** Help Center, API Docs, Community, Status
  - Column 5 — **Legal:** Privacy, Terms, Security, Cookies
  - Each column: heading `text-sm font-bold text-stone-800 mb-4 uppercase tracking-wide` + `space-y-3` list

- [ ] **Step 2: Add bottom bar**

Below the grid, inside footer:
- `border-t border-orange-100 mt-12 pt-8 flex flex-col sm:flex-row items-center justify-between gap-4`
- Left: `text-sm text-stone-400` — "© 2026 LinkHub. All rights reserved."
- Right: `flex items-center gap-4` — Lucide icons `twitter`, `github`, `linkedin` — `w-5 h-5 text-stone-400 hover:text-coral-500 transition-colors`

- [ ] **Step 3: Verify in browser**

Confirm footer renders with 4+ columns on desktop, stacks on mobile, social icons visible.

---

### Task 11: JavaScript Interactivity

**Files:**
- Modify: `linkhub.html`

- [ ] **Step 1: Add the `<script>` block before `</body>`**

Add all JavaScript in a single `<script>` block:

```javascript
// Initialize Lucide icons
lucide.createIcons();
```

- [ ] **Step 2: Add scroll-triggered animation observer**

```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.1, rootMargin: '0px 0px -40px 0px' });

document.querySelectorAll('.fade-up, .fade-in, .scale-in').forEach(el => observer.observe(el));
```

- [ ] **Step 3: Add mobile menu toggle**

```javascript
const menuBtn = document.getElementById('mobile-menu-btn');
const mobileMenu = document.getElementById('mobile-menu');

menuBtn.addEventListener('click', () => {
  const isOpen = !mobileMenu.classList.contains('hidden');
  mobileMenu.classList.toggle('hidden');
  menuBtn.setAttribute('aria-expanded', !isOpen);
});

document.querySelectorAll('.mobile-link').forEach(link => {
  link.addEventListener('click', () => {
    mobileMenu.classList.add('hidden');
    menuBtn.setAttribute('aria-expanded', 'false');
  });
});
```

- [ ] **Step 4: Add FAQ accordion toggle**

```javascript
document.querySelectorAll('[data-faq]').forEach(btn => {
  btn.addEventListener('click', () => {
    const answer = btn.nextElementSibling;
    const chevron = btn.querySelector('[data-lucide="chevron-down"]');
    const isOpen = !answer.classList.contains('hidden');

    // Close all others
    document.querySelectorAll('[data-faq]').forEach(otherBtn => {
      otherBtn.nextElementSibling.classList.add('hidden');
      otherBtn.querySelector('[data-lucide="chevron-down"]')?.style.removeProperty('transform');
    });

    if (!isOpen) {
      answer.classList.remove('hidden');
      if (chevron) chevron.style.transform = 'rotate(180deg)';
    }
  });
});
```

Note: FAQ buttons in Task 9 must have `data-faq` attribute for this to work.

- [ ] **Step 5: Add navbar shadow on scroll**

```javascript
const navbar = document.getElementById('navbar');
window.addEventListener('scroll', () => {
  if (window.scrollY > 50) {
    navbar.classList.add('shadow-xl');
    navbar.classList.remove('shadow-lg');
  } else {
    navbar.classList.remove('shadow-xl');
    navbar.classList.add('shadow-lg');
  }
}, { passive: true });
```

- [ ] **Step 6: Add smooth scroll for anchor links**

```javascript
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
  anchor.addEventListener('click', function(e) {
    const target = document.querySelector(this.getAttribute('href'));
    if (target) {
      e.preventDefault();
      const navHeight = navbar.offsetHeight + 32;
      const targetPos = target.getBoundingClientRect().top + window.scrollY - navHeight;
      window.scrollTo({ top: targetPos, behavior: 'smooth' });
    }
  });
});
```

- [ ] **Step 7: Close `</body></html>`**

- [ ] **Step 8: Full browser verification**

Open `linkhub.html` and verify:
- All Lucide icons render (check for any blank icon placeholders)
- Scroll animations fire as sections enter viewport
- Mobile menu opens/closes, links close the menu
- FAQ items expand/collapse, only one open at a time, chevron rotates
- Navbar shadow intensifies on scroll
- Anchor links smooth-scroll with correct offset
- All Unsplash images load
- Responsive layout works across mobile, tablet, desktop
- No console errors
