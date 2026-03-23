# LinkHub Landing Page — Design Spec

## Overview

A single-page landing site for **LinkHub**, a SaaS team communication and collaboration platform. The page follows a warm & approachable visual direction — soft gradients, rounded shapes, friendly tone — to convey human connection and easy collaboration.

**File:** `linkhub.html` (self-contained, Tailwind CDN, no build step)

---

## Visual Identity

### Color Palette

| Token        | Value     | Usage                              |
|--------------|-----------|-------------------------------------|
| coral-50     | #FFF5F5   | Page background, light fills        |
| coral-100    | #FED7D7   | Borders, subtle backgrounds         |
| coral-200    | #FEB2B2   | Hover states, secondary accents     |
| coral-400    | #FC8181   | Icon backgrounds, highlights        |
| coral-500    | #F97066   | Primary brand color, CTAs           |
| coral-600    | #E53E3E   | CTA hover state                     |
| amber-400    | #FBBF24   | Secondary accent (stars, badges)    |
| amber-500    | #F59E0B   | CTA glow, warm accents              |
| warm-gray-50 | #FAFAF9   | Card backgrounds                    |
| warm-gray-600| #78716C   | Body text                           |
| warm-gray-800| #292524   | Headings                            |

**Implementation note:** Custom coral tokens must be registered in the `tailwind.config` script block (same pattern as Pulse's `primary` and `cta` color extensions). Amber and warm-gray map to Tailwind defaults (`amber-*`, `stone-*`).

### Typography

- **Headings:** Plus Jakarta Sans (bold, 700)
- **Body:** Plus Jakarta Sans (regular 400, medium 500)
- **Loaded via Google Fonts CDN**

### Icons

- **Lucide Icons** via CDN (`https://unpkg.com/lucide@latest`)
- Used for: nav, feature cards, pricing checkmarks, FAQ chevrons, footer social links, CTA arrows
- No emojis anywhere

### Images

- **Unsplash** photos served via `https://images.unsplash.com/` URLs
- Avatar headshots for testimonials and social proof stack
- Lifestyle/workspace photos for the How It Works section
- All images use `loading="lazy"`, proper `alt` text, and `object-cover` fitting

---

## Layout & Responsiveness

- Max content width: `max-w-7xl` (1280px)
- Mobile-first responsive: single column on mobile, multi-column on `md:` and `lg:`
- Consistent section padding: `py-20 sm:py-28`
- All interactive elements have `focus-visible` ring styles for accessibility

---

## Sections

### 1. Navigation

- **Position:** Fixed, floating (`top-4 left-4 right-4`), rounded-2xl
- **Background:** `bg-orange-50/80` with `backdrop-filter: blur(16px)`
- **Border:** `border-orange-200/60`
- **Logo:** Custom SVG chain-link icon (coral) + "LinkHub" wordmark in warm-gray-800
- **Desktop links:** Features, How It Works, Testimonials, Pricing — warm-gray-600, hover coral-500
- **Right side:** "Log in" text link + "Get Started Free" coral-500 rounded-2xl button
- **Mobile:** Lucide `Menu`/`X` toggle, slide-down menu with same links + CTAs stacked

### 2. Hero

- **Background decoration:** Soft coral/peach blob gradients (`blur-3xl`, low opacity) positioned behind content
- **Badge:** Inline-flex pill — Lucide `Video` icon + "Now with video huddles" — coral-100 bg, coral-600 text
- **Headline:** `text-5xl md:text-6xl lg:text-7xl` bold. Text: `Your team's favorite place to talk.` — "favorite" rendered with coral gradient text (`background-clip: text`)
- **Subheadline:** `text-lg sm:text-xl`, warm-gray-600. Text: "LinkHub brings your conversations, files, and decisions into one warm, organized space. No more lost messages."
- **CTA group:**
  - Primary: coral-500 bg, white text, "Start Free — No Card Needed" + Lucide `ArrowRight`. Soft glow animation (`box-shadow` pulse). Rounded-2xl, `px-8 py-4`
  - Secondary: white/transparent bg, warm border, "Watch a 2-min Demo" + Lucide `Play`. Rounded-2xl
- **Social proof:** 5 circular Unsplash avatar photos (`-space-x-3` overlap) + "Loved by 8,000+ teams" text
- **Hero visual:** Browser chrome frame (rounded-2xl, warm shadow) containing a chat UI mockup:
  - Sidebar with channel list (General, Design, Engineering)
  - Main area with 3-4 realistic chat messages, real Unsplash avatars, timestamps, a threaded reply indicator, and reaction badges
- **Animations:** `fade-up` with stagger on children, `prefers-reduced-motion` respected

### 3. Logo Bar

- Separator: `border-y border-orange-100`
- Background: `bg-white/40`
- Label: "Trusted by teams at" — uppercase, tracking-widest, muted warm text
- 6 company names rendered as bold text in warm-gray-300, hover to warm-gray-500: Vercel, Stripe, Linear, Notion, Figma, Supabase
- `fade-in` animation with stagger

### 4. Features (2x2 grid)

- Section heading: "Everything your team needs" + subheadline about replacing scattered tools
- Grid: `grid-cols-1 md:grid-cols-2`, `gap-6`
- Each card:
  - `bg-white/80`, `rounded-2xl`, `border border-orange-100`, `shadow-sm`
  - Icon in a `w-12 h-12` circle with `bg-coral-100` fill, coral-500 icon color
  - Bold card title + descriptive paragraph in warm-gray-600
- Cards:
  1. **Channels & Threads** — Lucide `MessageSquare` — "Organize conversations by topic. Threads keep discussions focused without cluttering the main channel."
  2. **Video Huddles** — Lucide `Video` — "Jump into a quick face-to-face with one click. No scheduling, no meeting links."
  3. **File Sharing & Search** — Lucide `FileSearch` — "Drop files into any conversation. Find anything instantly with full-text search across your entire workspace."
  4. **Integrations** — Lucide `Puzzle` — "Connect the tools you already use — GitHub, Figma, Google Drive, and 200+ more."
- `fade-up` animation with stagger

### 5. How It Works (3 steps)

- Section heading: "Up and running in minutes"
- Horizontal layout on desktop (`grid-cols-3`), vertical on mobile
- Steps connected by a horizontal dotted line on desktop (decorative, `border-dashed`)
- Each step:
  - Numbered circle (coral-500 bg, white text, `w-10 h-10`)
  - Unsplash photo in rounded-xl frame, `aspect-video`, `object-cover`
  - Bold step title + description
- Steps:
  1. **Create your workspace** — Cozy laptop setup photo. "Sign up in 30 seconds. Invite your team with a single link."
  2. **Start conversations** — Team collaborating photo. "Create channels for projects, teams, or topics. Everything stays organized."
  3. **Get things done** — Person smiling at screen photo. "Decisions happen faster when context is always at your fingertips."
- `fade-up` animation with stagger

### 6. Testimonials (3 cards)

- Section heading: "Teams love LinkHub"
- `grid-cols-1 md:grid-cols-3`, `gap-6`
- Horizontal scroll with `snap-x` on mobile
- Each card:
  - `bg-white`, `rounded-2xl`, `shadow-sm`, `border border-orange-100`, `p-8`
  - 5 Lucide `Star` icons filled in amber-400 at top
  - Quote text in warm-gray-700, italic
  - Divider line
  - Avatar (Unsplash headshot, `w-12 h-12 rounded-full`), name (bold), role + company (muted)
- 3 testimonials with realistic quotes about team communication improvements
- `fade-up` animation with stagger

### 7. Pricing (3 tiers)

- Section heading: "Simple, transparent pricing"
- `grid-cols-1 md:grid-cols-3`, `gap-6`, center-aligned
- Each tier card:
  - `bg-white`, `rounded-2xl`, `p-8`
  - Tier name, price (large bold), billing period
  - Feature list with Lucide `Check` icons in coral-500
  - CTA button at bottom
- Tiers:
  - **Free:** $0/mo, up to 10 members, basic channels, 5GB storage. Outlined CTA button
  - **Pro** (highlighted): $8/user/mo, unlimited members, video huddles, 100GB, priority support. "Most Popular" badge (amber-400 bg). Coral-500 filled CTA. Slightly scaled up (`scale-105`) with coral border + warm elevated shadow
  - **Enterprise:** Custom pricing, SSO, audit logs, dedicated support, SLA. Outlined CTA "Contact Sales"
- `fade-up` animation with stagger

### 8. FAQ (accordion)

- Section heading: "Frequently asked questions"
- Max-width `max-w-3xl`, centered
- 6 items, each:
  - Question text (bold, warm-gray-800) + Lucide `ChevronDown` icon (rotates on open)
  - Answer text (warm-gray-600), hidden by default, toggle on click
  - Separated by `border-b border-orange-100`
- Questions:
  1. "Is there a free trial?" — Yes, Free plan is free forever. Pro has a 14-day trial.
  2. "Can I import from Slack?" — One-click Slack import for channels, messages, and files.
  3. "How secure is LinkHub?" — End-to-end encryption, SOC 2 Type II, GDPR compliant.
  4. "What integrations do you support?" — 200+ integrations including GitHub, Figma, Google Drive, Jira.
  5. "Can I use LinkHub on mobile?" — Native iOS and Android apps with full feature parity.
  6. "How does billing work?" — Monthly or annual (save 20%). Cancel anytime.
- JavaScript toggle for open/close with smooth height transition

### 9. Footer

- Background: `bg-orange-50`, `border-t border-orange-100`
- 4-column grid on desktop, stacked on mobile:
  - **Product:** Features, Pricing, Integrations, Changelog
  - **Company:** About, Blog, Careers, Press
  - **Resources:** Help Center, API Docs, Community, Status
  - **Legal:** Privacy, Terms, Security, Cookies
- Top row: LinkHub logo + tagline "Your team's favorite place to talk."
- Bottom row: Copyright + social icons (Lucide `Twitter`, `Github`, `Linkedin`)

---

## Animations

- `fade-up`: translateY(32px) → 0, opacity 0 → 1, 0.7s cubic-bezier ease
- `fade-in`: opacity only, 0.6s ease
- `scale-in`: scale(0.9) → 1, 0.5s ease
- `stagger`: nth-child delays at 100ms intervals
- `cta-glow`: box-shadow pulse on primary CTA, 2.5s infinite
- All animations respect `prefers-reduced-motion: reduce`

## Interactivity (JavaScript)

- Scroll-triggered animation observer (IntersectionObserver)
- Mobile nav toggle
- FAQ accordion (open/close with chevron rotation)
- Smooth scroll for anchor links
- Navbar shadow on scroll

## Accessibility

- Semantic HTML5 elements (`header`, `nav`, `main`, `section`, `footer`)
- ARIA labels on interactive elements
- `focus-visible` ring styles on all buttons and links
- `alt` text on all images
- `prefers-reduced-motion` media query disables all animations
- Color contrast ratios meet WCAG AA
