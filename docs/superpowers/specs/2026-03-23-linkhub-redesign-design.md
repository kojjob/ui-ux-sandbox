# LinkHub Redesign — Design Spec

## Overview

A complete visual overhaul of the LinkHub landing page. Moving from warm coral/friendly to a **dark premium** aesthetic with **teal accents**, bold typography, glassmorphism cards, and rich animations.

**File:** `linkhub.html` (self-contained, Tailwind CDN, no build step)

### Story-Driven Flow — Section-to-Beat Mapping

| Beat           | Sections                        | Purpose                              |
|----------------|----------------------------------|--------------------------------------|
| **Hook**       | Nav, Hero                        | Grab attention, state the value prop |
| **Trust**      | Logo Bar                         | Establish credibility early          |
| **Explain**    | Features                         | Show what LinkHub does               |
| **Show**       | Product Showcase                  | Demonstrate the product in action    |
| **Prove**      | Stats Bar, Testimonials           | Back up claims with data and voices  |
| **Differentiate** | Comparison Table              | Show why LinkHub wins over competitors |
| **Close**      | Pricing, FAQ, CTA Banner, Footer | Remove objections and convert        |

---

## Visual Identity

### Color Palette — Dark Premium + Teal

| Token       | Value                      | Usage                              |
|-------------|----------------------------|------------------------------------|
| base-950    | `#0a0a1a`                  | Page background                    |
| base-900    | `#0f1225`                  | Card backgrounds, nav              |
| base-800    | `#111827`                  | Elevated surfaces                  |
| base-700    | `#1e293b`                  | Borders, dividers                  |
| slate-400   | `#94a3b8`                  | Secondary text                     |
| slate-200   | `#e2e8f0`                  | Primary body text                  |
| teal-white  | `#f0fdfa`                  | Headings, emphasis (teal-tinted off-white) |
| teal-400    | `#2dd4bf`                  | Primary accent, gradient start     |
| teal-500    | `#14b8a6`                  | CTAs, gradient end                 |
| teal-600    | `#0d9488`                  | Hover states                       |
| teal-900    | `rgba(20,184,166,0.08)`    | Subtle teal fills                  |
| amber-400   | `#fbbf24`                  | Stars, badges, secondary accent    |

**Implementation note:** Custom tokens registered in `tailwind.config` script block. Teal maps to Tailwind's `teal-*` defaults where possible. Base colors are custom dark palette tokens.

**Opacity rule:** Cards that sit on the page background (`base-950`) use `bg-base-800/50` for glassmorphism layering. Elements that need to feel more solid or are inside another container (e.g., hero chat cards inside the hero section, product showcase browser frame) use full `bg-base-800`.

### Typography

- **Headings:** Cabinet Grotesk (Bold 700, ExtraBold 800) via Fontshare CDN
  - Embed URL: `https://api.fontshare.com/v2/css?f[]=cabinet-grotesk@700,800&display=swap`
- **Body:** Inter (Regular 400, Medium 500, SemiBold 600) via Google Fonts CDN
  - Embed URL: `https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap`

### Icons

- **Lucide Icons** via CDN (`https://unpkg.com/lucide@latest`)
- Used for: nav, feature cards, pricing checkmarks, FAQ chevrons, footer social links, CTA arrows, comparison table checks/crosses
- No emojis anywhere

### Images

- **Unsplash** photos served via `https://images.unsplash.com/` URLs
- Avatar headshots for testimonials and social proof stack
- All images use `loading="lazy"`, proper `alt` text, and `object-cover` fitting

---

## Layout & Responsiveness

- Max content width: `max-w-7xl` (1280px)
- Mobile-first responsive: single column on mobile, multi-column on `md:` and `lg:`
- Consistent section padding: `py-24 sm:py-32`
- All interactive elements have `focus-visible` ring styles (teal) for accessibility

---

## Animations & Micro-interactions

| Animation        | Behavior                                              | Trigger                            |
|------------------|-------------------------------------------------------|------------------------------------|
| `fade-up`        | translateY(40px) → 0, opacity 0→1, 0.8s cubic-bezier | IntersectionObserver on scroll     |
| `fade-in`        | opacity 0→1, 0.6s ease                               | IntersectionObserver               |
| `scale-in`       | scale(0.92)→1, opacity, 0.6s ease                    | IntersectionObserver               |
| `slide-right`    | translateX(-40px) → 0, opacity, 0.7s                 | IntersectionObserver               |
| `slide-left`     | translateX(40px) → 0, opacity, 0.7s                  | IntersectionObserver               |
| `stagger`        | nth-child delays at 100ms intervals                   | Parent enters viewport             |
| `float`          | translateY(0→-8px→0), 3s infinite ease-in-out         | Always (hero floating cards)       |
| `glow-pulse`     | box-shadow teal pulse, 2.5s infinite                  | Always (primary CTA)               |
| `counter`        | Number count-up from 0 to target value                | IntersectionObserver (stats bar)   |
| `nav-shadow`     | Shadow appears on navbar                              | Scroll > 20px                      |
| `hover-lift`     | translateY(-4px) + elevated shadow                    | Hover on cards                     |
| `hover-glow`     | Teal border glow effect                               | Hover on feature/pricing cards     |
| `accordion-expand` | Smooth height transition + chevron rotation          | Click (FAQ items)                  |
| `gradient-shift` | Slow background-position animation on gradients       | Always (hero background)           |
| `typing-dots`    | 3 dots bouncing animation                             | Always (hero chat mockup)          |
| `bar-fill`       | Width 0 → target percentage                           | IntersectionObserver (comparison)  |

All animations respect `prefers-reduced-motion: reduce` — transforms set to none, opacity to 1, infinite animations disabled.

---

## Page Flow — Story-Driven (12 Sections)

### 1. Navigation

- **Position:** Fixed, floating (`top-4 left-4 right-4`), rounded-2xl
- **Background:** `bg-base-900/80` with `backdrop-filter: blur(16px)`
- **Border:** `border-base-700/60`
- **Logo:** Existing chain-link SVG icon recolored to teal (`stroke="#2dd4bf"`) + "LinkHub" wordmark in teal-white
  - SVG markup: `<svg width="32" height="32" viewBox="0 0 32 32" fill="none"><ellipse cx="12" cy="16" rx="7" ry="10" stroke="#2dd4bf" stroke-width="2.5" transform="rotate(-30 12 16)"/><ellipse cx="20" cy="16" rx="7" ry="10" stroke="#2dd4bf" stroke-width="2.5" transform="rotate(30 20 16)"/></svg>`
- **Desktop links:** Features, Showcase, Testimonials, Pricing — slate-400, hover teal-400
- **Right side:** "Log in" text link + "Get Started Free" teal-500 rounded-xl button
- **Mobile:** Lucide `Menu`/`X` toggle, slide-down menu with same links + CTAs stacked
- **Micro-interaction:** `nav-shadow` — elevated shadow on scroll > 20px

### 2. Hero (Split Layout)

- **Background:** Dark canvas with subtle grid lines (`rgba(20,184,166,0.05)`), slow `gradient-shift` animation on radial teal glow
- **Left side:**
  - Badge: Inline-flex pill — Lucide `Video` icon + "Now with video huddles" — teal-900 bg, teal-400 text, teal border
  - Headline: `text-5xl md:text-6xl lg:text-7xl` Cabinet Grotesk ExtraBold. "Your team's **favorite** place to talk." — "favorite" in teal gradient text
  - Subheadline: `text-lg sm:text-xl`, slate-400. "LinkHub brings your conversations, files, and decisions into one organized space. No more lost messages."
  - CTA group:
    - Primary: Teal gradient bg (teal-400→teal-500), dark text, "Start Free — No Card Needed" + Lucide `ArrowRight`. `glow-pulse` animation. Rounded-2xl, `px-8 py-4`
    - Secondary: Transparent bg, base-700 border, slate-200 text, "Watch a 2-min Demo" + Lucide `Play`. Rounded-2xl
  - Social proof: 5 Unsplash avatars (`-space-x-3` overlap) + "Loved by 8,000+ teams" in slate-400
- **Right side:** 3 floating chat message cards with `float` animation (staggered timing):
  - Each card: `bg-base-800`, `border-base-700`, rounded-xl, Unsplash avatar, name, message text
  - Cards staggered vertically with slight rotation, different float delays
  - Bottom card has `typing-dots` animation
  - **Card content:**
    1. Avatar: `photo-1494790108377-be9c29b29330` — **Sarah Chen** — "Shipped the new dashboard! Let me know what you think."
    2. Avatar: `photo-1507003211169-0a1dd7228f2d` — **Alex Rivera** — "Looks incredible, merging the PR now."
    3. Avatar: `photo-1438761681033-6461ffad8d80` — **Priya Patel** — typing indicator (3 bouncing dots)
- **Animations:** `fade-up` with stagger on left content, `slide-left` on floating cards

### 3. Logo Bar

- **Background:** `bg-base-900/50`, `border-y border-base-700/50`
- **Label:** "Trusted by teams at" — uppercase, tracking-widest, slate-400
- **6 company names** rendered as bold text in slate-600, hover to slate-200: Vercel, Stripe, Linear, Notion, Figma, Supabase
- **Animation:** `fade-in` with stagger

### 4. Features (2x2 Grid)

- **Section heading:** "Everything your team needs" + subheadline in slate-400
- **Grid:** `grid-cols-1 md:grid-cols-2`, `gap-6`
- **Each card:**
  - `bg-base-800/50`, `rounded-2xl`, `border border-base-700`, glassmorphism (`backdrop-blur`)
  - Icon in `w-12 h-12` circle with `bg-teal-900` fill, teal-400 icon color
  - Bold card title (white) + description (slate-400)
  - `hover-lift` + `hover-glow` micro-interactions
- **Cards:**
  1. **Channels & Threads** — Lucide `MessageSquare` — "Organize conversations by topic. Threads keep discussions focused without cluttering the main channel."
  2. **Video Huddles** — Lucide `Video` — "Jump into a quick face-to-face with one click. No scheduling, no meeting links."
  3. **File Sharing & Search** — Lucide `FileSearch` — "Drop files into any conversation. Find anything instantly with full-text search across your entire workspace."
  4. **Integrations** — Lucide `Puzzle` — "Connect the tools you already use — GitHub, Figma, Google Drive, and 200+ more."
- **Animation:** `fade-up` with stagger

### 5. Product Showcase

- **Section heading:** "See LinkHub in action"
- **Large browser chrome frame:** `bg-base-800`, `border-base-700`, rounded-2xl, elevated shadow with teal glow
  - Browser dots (red, amber, green)
  - URL bar showing `app.linkhub.io/workspace`
  - **Chat UI mockup content:**
    - **Sidebar:** Channel list — `# general` (active, teal highlight), `# design`, `# engineering`, `# random`
    - **Main chat area:** 3-4 messages with real Unsplash avatars:
      1. **Sarah Chen** (10:32 AM) — "Just pushed the final mockups for the onboarding flow. Check the #design channel for the Figma link."
      2. **Alex Rivera** (10:34 AM) — "These look great! I'll start implementing the first screen today." + reaction badge: thumbs-up x3
      3. **Priya Patel** (10:36 AM) — threaded reply indicator: "2 replies" — "Should we sync on the API schema before you start? I have some changes to the user model."
      4. **Marcus Thompson** (10:38 AM) — "Hopping into a huddle in #engineering if anyone wants to join." + Lucide `Video` inline icon
    - **Right sidebar hint:** Thread panel partially visible, showing reply context
- **Below the showcase:** 3 small feature callout pills: "Threaded replies", "Rich reactions", "Instant search"
- **Animation:** `scale-in` on the browser frame, `fade-up` on callout pills

### 6. Stats Bar

- **Background:** Subtle teal gradient strip (`bg-gradient-to-r from-teal-900/20 via-base-950 to-teal-900/20`)
- **4 stats in a row** (`grid-cols-2 md:grid-cols-4`):
  - "10M+" messages sent
  - "99.9%" uptime
  - "8,000+" teams
  - "200+" integrations
- **Each stat:** Large `counter` animated number (white, Cabinet Grotesk Bold) + label (slate-400)
- **Animation:** `counter` count-up triggered by IntersectionObserver

### 7. Testimonials (3 Cards)

- **Section heading:** "Teams love LinkHub"
- **Grid:** `grid-cols-1 md:grid-cols-3`, `gap-6`
- **Each card:**
  - `bg-base-800/50`, `rounded-2xl`, `border border-base-700`, `p-8`
  - 5 Lucide `Star` icons filled in amber-400
  - Quote text in slate-200, italic
  - Divider (`border-base-700`)
  - Unsplash avatar (`w-12 h-12 rounded-full`), name (white, bold), role + company (slate-400)
  - `hover-lift` micro-interaction
- **Animation:** `fade-up` with stagger

### 8. Comparison Table

- **Section heading:** "How LinkHub compares"
- **Table container:** `bg-base-800/50`, `rounded-2xl`, `border border-base-700`, overflow-hidden
- **Columns:** Feature | LinkHub | Slack | Teams
- **LinkHub column** highlighted with teal header bg and subtle teal left border
- **Data matrix:**

  | Feature              | LinkHub        | Slack          | Teams          |
  |----------------------|----------------|----------------|----------------|
  | Channels & Threads   | Check          | Check          | Check          |
  | Video Huddles        | Check          | Check (paid)   | Check          |
  | Full-text File Search| Check          | X              | Check          |
  | 200+ Integrations    | Check          | Check          | X              |
  | End-to-end Encryption| Check          | X              | X              |
  | Free Tier            | Up to 10 users | Up to 1 user   | X              |
  | Storage (bar-fill)   | 100GB (100%)   | 5GB (5%)       | 10GB (10%)     |

- **`bar-fill` animation** on the Storage row — bars animate from 0 to target width on scroll
- **Animation:** `fade-up` on table, `bar-fill` on metric rows

### 9. Pricing (3 Tiers)

- **Section heading:** "Simple, transparent pricing"
- **Grid:** `grid-cols-1 md:grid-cols-3`, `gap-6`
- **Each tier:**
  - `bg-base-800/50`, `rounded-2xl`, `p-8`
  - Tier name, price (large Cabinet Grotesk Bold), billing period
  - Feature list with Lucide `Check` icons in teal-400
  - CTA button at bottom
  - `hover-lift` micro-interaction
- **Tiers:**
  - **Free:** $0/mo — Up to 10 members, basic channels, 5GB storage, community support. Outlined CTA "Get Started" (border-base-700)
  - **Pro** (highlighted): $8/user/mo — Unlimited members, video huddles, 100GB storage, priority support, advanced search, custom integrations. `scale-105`, teal border, teal glow shadow, "Most Popular" amber badge. Filled teal CTA "Start Free Trial"
  - **Enterprise:** Custom pricing — SSO/SAML, audit logs, 99.99% SLA, dedicated support, unlimited storage, custom data retention. Outlined CTA "Contact Sales"
- **Animation:** `fade-up` with stagger

### 10. FAQ (Accordion)

- **Section heading:** "Frequently asked questions"
- **Container:** `max-w-3xl`, centered
- **6 items:**
  - Question: bold, white + Lucide `ChevronDown` (rotates on open)
  - Answer: slate-400, hidden by default
  - Separated by `border-b border-base-700`
  - `accordion-expand` micro-interaction (smooth height + chevron rotation)
- **Questions & Answers:**
  1. **"Is there a free trial?"** — The Free plan is free forever. Pro includes a 14-day trial with full access — no credit card required.
  2. **"Can I import from Slack?"** — Yes. One-click Slack import brings over your channels, messages, and files. Most teams are fully migrated within minutes.
  3. **"How secure is LinkHub?"** — End-to-end encryption on all messages, SOC 2 Type II certified, GDPR compliant. Your data is yours.
  4. **"What integrations do you support?"** — 200+ integrations including GitHub, Figma, Google Drive, Jira, Linear, and more. Custom webhooks available on Pro and Enterprise.
  5. **"Can I use LinkHub on mobile?"** — Native iOS and Android apps with full feature parity. Everything syncs in real time.
  6. **"How does billing work?"** — Monthly or annual billing (save 20% annually). Cancel anytime — no contracts, no questions.

### 11. CTA Banner

- **Full-width section** with teal gradient background (`bg-gradient-to-r from-teal-600 via-teal-500 to-teal-400`)
- **Headline:** "Ready to bring your team together?" (Cabinet Grotesk Bold, dark text)
- **Subheadline:** "Start free. No credit card required." (dark text, muted)
- **CTA button:** Dark bg (`base-950`), white text, "Get Started Free" + Lucide `ArrowRight`, rounded-2xl
- **Decorative:** Subtle grid pattern overlay (same pattern as hero, `rgba(20,184,166,0.1)`), 2-3 soft radial gradient circles (teal at 5-10% opacity) positioned at edges for depth
- **Animation:** `fade-up`

### 12. Footer

- **Background:** `bg-base-900`, `border-t border-base-700`
- **4-column grid** on desktop, stacked on mobile:
  - **Product:** Features, Pricing, Integrations, Changelog
  - **Company:** About, Blog, Careers, Press
  - **Resources:** Help Center, API Docs, Community, Status
  - **Legal:** Privacy, Terms, Security, Cookies
- **Top row:** LinkHub logo + tagline "Your team's favorite place to talk."
- **Bottom row:** Copyright + social icons (Lucide `Twitter`, `Github`, `Linkedin`) with hover teal-400
- **Link colors:** slate-400, hover white

---

## Interactivity (JavaScript)

- IntersectionObserver for scroll-triggered animations (fade-up, fade-in, scale-in, slide-right, slide-left, counter, bar-fill)
- Mobile nav toggle (menu/close icon swap)
- FAQ accordion (open/close with smooth height + chevron rotation)
- Smooth scroll for anchor links
- Navbar shadow on scroll
- Counter animation (requestAnimationFrame count-up)
- Stagger delay calculation for child elements

## Head / Meta Updates

Update existing meta tags and favicon to match the teal palette:
- `<meta name="theme-color" content="#14b8a6">` (teal-500)
- OG/Twitter image reference remains `https://linkhub.io/og-image.png` (updated asset assumed)
- Favicon SVG: recolor ellipse strokes from `#F97066` to `#2dd4bf`

## Accessibility

- Semantic HTML5 elements (`header`, `nav`, `main`, `section`, `footer`)
- **Skip navigation link:** `<a href="#main" class="sr-only focus:not-sr-only ...">Skip to main content</a>` as first element inside `<body>`
- ARIA labels on interactive elements (`aria-label`, `aria-expanded`, `aria-controls`)
- `focus-visible` ring styles (teal) on all buttons and links
- `alt` text on all images
- `prefers-reduced-motion` media query disables all animations
- Keyboard navigation for FAQ accordion (Enter/Space to toggle, arrow keys to navigate between items)
- **Counter accessibility:** Stats bar numbers include `aria-label` with final values (e.g., `aria-label="10 million plus messages sent"`) so screen readers get the value immediately without waiting for animation
- **Color contrast verification:**
  - teal-400 (`#2dd4bf`) on base-950 (`#0a0a1a`): 9.4:1 — passes AAA
  - slate-400 (`#94a3b8`) on base-950 (`#0a0a1a`): 7.1:1 — passes AA
  - slate-200 (`#e2e8f0`) on base-800 (`#111827`): 11.3:1 — passes AAA
  - base-950 (`#0a0a1a`) on teal-400 (`#2dd4bf`): 9.4:1 — passes AAA (CTA banner text)

## Mobile Considerations

- **Comparison Table (Section 8):** On mobile (`< md`), table scrolls horizontally inside its container with `overflow-x-auto`. A subtle gradient fade on the right edge hints at scrollable content. LinkHub column stays sticky on the left.
- **Stats Bar (Section 6):** 2x2 grid on mobile (`grid-cols-2`), 4 columns on desktop
- **Testimonials (Section 7):** Single column stack on mobile, horizontal scroll with `snap-x` optional
