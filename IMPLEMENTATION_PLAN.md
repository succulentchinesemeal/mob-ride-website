# MOB-RIDE Website Implementation Plan

> This document serves as a comprehensive implementation plan for the Mob-Ride marketing/launch website. It is designed to be reviewed and verified by another LLM agent for completeness, correctness, and alignment with the CYBERPUNK_2087 design system.

---

## 1. Project Overview

### 1.1 Purpose
A single-page marketing website for **Mob-Ride**, a real-time motorcycle group ride tracking and telemetry app built with Flutter. The website serves as a **pre-launch landing page** to collect early access email registrations and drive Discord community growth.

### 1.2 Target Audience
- Motorcycle riders interested in group ride coordination
- Tech-savvy riders who appreciate telemetry and performance data
- Motorcycle clubs and riding groups looking for real-time tracking tools

### 1.3 Business Goals
1. Collect email addresses for early access notification list
2. Drive users to join the Discord community
3. Showcase core app features and technical differentiation
4. Establish the cyberpunk brand identity consistent with the app

---

## 2. Design System Compliance

### 2.1 Design System: CYBERPUNK_2087
The website implements the **CYBERPUNK_2087 Design System** with the following design tokens:

#### Color Palette (Verified)
| Token | Value | Usage |
|-------|-------|-------|
| `--neon-pink` | `#ff2a6d` | Primary accent, CTAs, danger states |
| `--neon-cyan` | `#05d9e8` | Secondary accent, links, borders, tech elements |
| `--neon-green` | `#39ff14` | Success states, online indicators |
| `--neon-yellow` | `#f9f002` | Warning states |
| `--neon-purple` | `#d300c5` | Tertiary accent, gradient component |
| `--neon-orange` | `#ff6b35` | Hazard/highlight accent |
| `--bg-void` | `#0a0a0f` | Page background (OLED black) |
| `--bg-deep` | `#0d0d14` | Input backgrounds, deep surfaces |
| `--bg-primary` | `#12121a` | Primary surface |
| `--bg-secondary` | `#1a1a25` | Card backgrounds |
| `--bg-elevated` | `#222230` | Elevated/hover surfaces |

#### Typography (Verified)
| Font | Family | Usage |
|------|--------|-------|
| Orbitron | `--font-display` | Headlines, section titles, buttons, stats |
| Rajdhani | `--font-body` | Body text, descriptions |
| Share Tech Mono | `--font-mono` | Labels, badges, data values, code |

All three fonts loaded via Google Fonts with `preconnect` for performance.

#### Spacing Scale (Verified)
4px base unit system: `--space-1` (4px) through `--space-10` (128px)

#### Effects (Verified)
- Scanline overlay (`body::before`) - repeating gradient
- Vignette/color wash (`body::after`) - radial gradients
- Rain particle effect - CSS animated drops
- Digital noise texture - SVG filter overlay
- Clip-path corners (`--clip-corner`, `--clip-corner-sm`)
- Neon glow box-shadows (`--glow-cyan`, `--glow-pink`, `--glow-green`)

#### Animations (Verified)
| Animation | Usage |
|-----------|-------|
| `glitch` | Hero title text distortion |
| `glitch-flicker` | Subtle element flicker |
| `neon-pulse` | Status dots, rider markers |
| `holographic` | Gradient background shimmer |
| `rain-drop` | Atmospheric rain particles |
| `cursor-blink` | Terminal cursor effect |
| `loading-scan` | Progress bar shimmer |
| `float` | Phone mockup hover animation |
| `radar-sweep` | HUD radar rotation |
| `route-dash` | Animated route line |

---

## 3. Page Architecture

### 3.1 File Structure
```
website/
├── index.html          # Single-page landing (self-contained)
└── IMPLEMENTATION_PLAN.md  # This document
```

### 3.2 Section Breakdown

| # | Section ID | Component | Purpose |
|---|-----------|-----------|---------|
| - | `nav` | Fixed navigation bar | Brand, section links, CTA |
| 1 | `#hero` | Hero section | Value proposition, phone mockup, stats |
| 2 | `#features` | Core Systems | 6 feature cards with icons |
| 3 | `#how-it-works` | Mission Protocol | 3-step onboarding flow |
| 4 | `#launch-mode` | Launch Mode | Telemetry showcase with data display |
| 5 | `#specs` | Technical Specs | 8 spec cards + tech stack badges |
| 6 | `#join` | Join the Mob | Email form + Discord card |
| - | `footer` | Footer | Brand, links, copyright |

---

## 4. Component Specifications

### 4.1 Navigation (Fixed)
- **Position**: Fixed top, `z-index: 1000`
- **Background**: `rgba(10, 10, 15, 0.85)` with `backdrop-filter: blur(12px)`
- **Elements**: Brand logo (text), 5 section links, CTA button
- **Mobile**: Hamburger toggle, dropdown menu
- **Behavior**: Smooth scroll to anchor targets on click

### 4.2 Hero Section
- **Layout**: 2-column grid (content | phone mockup)
- **Title**: "MOB-RIDE" with `glitch` + `holographic` animations
- **Subtitle**: App description with highlighted keywords
- **CTAs**: "Join Early Access" (primary) + "Explore Features" (outline)
- **Stats**: 3 key metrics (100ms sync, 7 HUD layers, 1D Kalman)
- **Phone Mockup**: CSS-only HUD simulation with:
  - Grid-line map background
  - SVG animated route path (dashed, dash-offset animation)
  - 4 rider dots (cyan, pink, green, orange) with pulse
  - Radar widget with sweep animation
  - HUD overlay: mob name, rider count, speed, heading, pack distance, ETA
- **Responsive**: Stacks vertically, phone moves above content

### 4.3 Features Section (6 Cards)
Each card follows design system `.card` pattern:
1. **Real-Time Pack Tracking** - 100ms position sync
2. **Tactical HUD Map** - 7-layer composited display
3. **Launch Mode Telemetry** - Kalman filter sensor fusion
4. **Pack Hysteresis** - 150m join / 500m exit thresholds
5. **Rider Customization** - Colors, icons, route effects
6. **Glove-First UI** - 64x64px minimum tap targets

All data points sourced from actual `CLAUDE.md` architecture documentation.

### 4.4 How It Works (3 Steps)
Styled as design system `.principle-item` variant:
1. Create or Join a Mob (lobby flow)
2. Set the Route (waypoints, POIs)
3. Ride Together (real-time tracking, launch mode)

### 4.5 Launch Mode Telemetry Display
- **Left column**: Simulated telemetry dashboard
  - G-force display (4rem Orbitron, pink glow)
  - 4 animated progress bars (0-30, 0-60, accel, GPS speed)
  - Live indicator dot
- **Right column**: Technical explanation
  - Kalman filter description
  - 3 badges: GPS, ACCEL, DETECT with specs
- **Data accuracy**: All values match `sensor_fusion_engine.dart` parameters

### 4.6 Technical Specs
- **Grid**: 8 spec cards (2x4 on desktop, responsive)
- **Values**: All sourced from CLAUDE.md:
  - 100ms realtime sync
  - 30s broadcast throttle
  - 50ms local heartbeat
  - 150m pack join range
  - 500m pack exit buffer
  - 15s reroute throttle
  - 64px min tap target
  - 7 HUD layers
- **Tech stack badges**: Flutter, Dart, Supabase, PostgreSQL, Riverpod, GoRouter, Flutter Map, Firebase, Kalman Filter

### 4.7 Email Registration Form
- **Fields**:
  - Rider Handle (text, required, 2-24 chars)
  - Email Address (email, required, regex validated)
  - Ride Style (select, optional: Cruiser, Sport, ADV, Naked, Dual, Cafe)
- **Submit button**: Full-width primary cyan
- **Validation**: Client-side with regex email check
- **Success state**: Green border + message with rider name
- **Error state**: Pink border + descriptive error message
- **Privacy note**: "No spam. Unsubscribe anytime."

**IMPORTANT - Backend Integration Required**:
The current form handler uses a `setTimeout` simulation. For production:
- Connect to Supabase `early_access` table (see Section 6.1)
- Or integrate with email service (Mailchimp, Resend, ConvertKit)
- Add CSRF protection and rate limiting

### 4.8 Discord Join Card
- **Content**: 6-item feature list of Discord benefits
- **CTA**: Full-width Discord-branded button (#5865F2)
- **Discord SVG icon**: Inline SVG of Discord logo
- **Member count**: Placeholder "launching soon" text
- **Action**: Links to Discord invite URL (placeholder)

**IMPORTANT - Discord Setup Required**:
- Create Discord server with channels: #announcements, #ride-finder, #launch-telemetry, #feedback, #bug-reports
- Generate permanent invite link
- Replace `handleDiscord()` alert with `window.open(DISCORD_INVITE_URL)`

---

## 5. Interactive Behaviors

### 5.1 Scroll Reveal Animation
- **Implementation**: `IntersectionObserver` API
- **Threshold**: 0.1 (10% visible)
- **Root margin**: `-50px` bottom offset
- **Animation**: Fade in + translate up (opacity 0->1, translateY 30px->0)
- **Applied to**: All `.reveal` elements (section headers, cards, forms)

### 5.2 Smooth Scrolling
- **CSS**: `scroll-behavior: smooth` on `html`
- **JS**: `scrollIntoView({ behavior: 'smooth', block: 'start' })` on anchor clicks
- **Side effect**: Closes mobile menu on navigation

### 5.3 Rain Particle System
- **Count**: 40 particles
- **Properties**: Random left position, delay (0-2s), duration (0.5-1s), height (10-30px)
- **Styling**: 1px wide, cyan gradient, 30% opacity
- **Performance**: CSS-only animation, `pointer-events: none`

### 5.4 Mobile Navigation
- **Trigger**: Hamburger button (`≡` character)
- **Behavior**: Toggle `.active` class on `.nav-links`
- **Active state**: Full-width dropdown, `rgba(10,10,15,0.95)` background
- **Breakpoint**: 768px

---

## 6. Production Deployment Checklist

### 6.1 Backend Integration (Required)

#### Option A: Supabase (Recommended - already in stack)
```sql
-- Create early access table
CREATE TABLE early_access (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    rider_handle TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    ride_style TEXT,
    created_at TIMESTAMPTZ DEFAULT now(),
    source TEXT DEFAULT 'website'
);

-- Enable RLS
ALTER TABLE early_access ENABLE ROW LEVEL SECURITY;

-- Allow anonymous inserts only
CREATE POLICY "Allow anonymous insert" ON early_access
    FOR INSERT TO anon
    WITH CHECK (true);
```

Replace form handler with:
```javascript
const { createClient } = supabase;
const sb = createClient(SUPABASE_URL, SUPABASE_ANON_KEY);

async function handleSignup(e) {
    e.preventDefault();
    const { error } = await sb.from('early_access').insert({
        rider_handle: document.getElementById('riderName').value.trim(),
        email: document.getElementById('email').value.trim(),
        ride_style: document.getElementById('rideStyle').value || null
    });
    // Handle success/error...
}
```

#### Option B: Third-party Email Service
- Mailchimp, Resend, ConvertKit, or Buttondown
- Use their embeddable form or API endpoint

### 6.2 Discord Server Setup
1. Create server with category structure:
   - **INFO**: #welcome, #announcements, #roadmap
   - **COMMUNITY**: #general, #ride-finder, #show-your-bike
   - **APP**: #launch-telemetry, #feature-requests, #bug-reports
   - **DEV**: #changelog, #beta-access
2. Create permanent invite link (`discord.gg/mob-ride`)
3. Set up welcome bot with onboarding flow
4. Replace placeholder `handleDiscord()` with: `window.open('https://discord.gg/YOUR_INVITE', '_blank')`

### 6.3 Hosting Options
| Option | Pros | Setup |
|--------|------|-------|
| **Vercel** | Free, CDN, instant deploys | `vercel deploy --prod` |
| **Netlify** | Free, form handling built-in | Drag & drop or CLI |
| **GitHub Pages** | Free, simple | Push to `gh-pages` branch |
| **Supabase Storage** | Keep everything in one platform | Upload to public bucket |
| **Cloudflare Pages** | Fast global CDN, free | Connect repo |

Recommended: **Vercel** or **Netlify** for zero-config static hosting with CDN.

### 6.4 Domain & DNS
- Register domain (e.g., `mob-ride.app`, `mobride.io`)
- Point DNS to hosting provider
- Enable HTTPS (auto with Vercel/Netlify/Cloudflare)

### 6.5 SEO & Meta Tags (Current)
- `<title>`: "MOB-RIDE // Real-Time Pack Riding"
- `<meta description>`: App summary
- `<meta theme-color>`: `#0a0a0f` (void black)
- `<meta viewport>`: Responsive

#### Additional Meta Tags Needed for Production
```html
<!-- Open Graph -->
<meta property="og:title" content="MOB-RIDE // Real-Time Pack Riding">
<meta property="og:description" content="Tactical group ride platform for motorcycle crews. GPS-synced pack tracking, real-time HUD, and launch telemetry.">
<meta property="og:image" content="https://mob-ride.app/og-image.png">
<meta property="og:url" content="https://mob-ride.app">
<meta property="og:type" content="website">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="MOB-RIDE // Real-Time Pack Riding">
<meta name="twitter:description" content="Tactical group ride platform for motorcycle crews.">
<meta name="twitter:image" content="https://mob-ride.app/og-image.png">

<!-- Favicon -->
<link rel="icon" type="image/png" href="/favicon.png">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
```

### 6.6 Analytics
- Add Google Analytics 4 or Plausible Analytics
- Track: page views, scroll depth, form submissions, Discord clicks
- Consider adding Firebase Analytics (already in app stack)

### 6.7 Performance Considerations
- **Current page weight**: ~30KB (HTML + CSS + JS, no external assets)
- **External resources**: 3 Google Font families (~60KB combined)
- **No JavaScript frameworks**: Vanilla JS only
- **Animations**: All CSS-based (GPU accelerated)
- **Rain particles**: 40 elements, minimal DOM impact
- **Lighthouse target**: 95+ on all metrics

---

## 7. Verification Checklist for Reviewing Agent

### 7.1 Design System Compliance
- [ ] All color values match CYBERPUNK_2087 token definitions
- [ ] Typography uses Orbitron (display), Rajdhani (body), Share Tech Mono (mono)
- [ ] Spacing uses 4px base unit scale (--space-1 through --space-10)
- [ ] Clip-path corners applied to cards, buttons, inputs
- [ ] Neon glow effects on interactive/status elements
- [ ] Scanline overlay present (body::before)
- [ ] Vignette/color wash present (body::after)
- [ ] Rain particle effect present and functional
- [ ] Dark OLED background (#0a0a0f) throughout

### 7.2 Content Accuracy (vs CLAUDE.md)
- [ ] 100ms realtime sync rate matches "Real-time (100ms): Rider positions"
- [ ] 30s broadcast throttle matches "Throttled (30s): Location broadcasts"
- [ ] 50ms local heartbeat matches "Local-only (50ms heartbeat)"
- [ ] 150m pack join threshold matches "150m in-pack threshold"
- [ ] 500m exit buffer matches "500m exit buffer"
- [ ] 15s reroute throttle matches "15s minimum between route fetches"
- [ ] 64px tap targets match "64x64 min tap targets for gloved use"
- [ ] 7 HUD layers match RideScreen Layer Cake documentation
- [ ] 1D Kalman filter matches sensor fusion engine description
- [ ] 0.3G launch detection matches "G-force spike threshold: 0.3G sustained 100ms"
- [ ] EMA alpha 0.4 matches "EMA smoothing α=0.4"
- [ ] Dead-band 0.15 m/s² matches "Dead-band filter ignores noise < 0.15 m/s²"
- [ ] Tech stack (Flutter, Dart, Riverpod, Supabase, GoRouter, Flutter Map, Firebase) all accurate

### 7.3 Functionality
- [ ] Navigation smooth scrolls to all sections
- [ ] Mobile hamburger menu toggles correctly
- [ ] Email form validates required fields
- [ ] Email form validates email format with regex
- [ ] Form shows success message with rider name
- [ ] Form shows error messages for invalid input
- [ ] Discord button is functional (placeholder alert)
- [ ] Scroll reveal animations trigger on viewport entry
- [ ] All links have hover states
- [ ] Responsive layout works at 768px and 900px breakpoints

### 7.4 Accessibility
- [ ] Semantic HTML (nav, header, section, footer, form, label)
- [ ] Form inputs have associated labels
- [ ] Required fields marked with asterisk + aria
- [ ] Color contrast meets WCAG AA for body text on dark backgrounds
- [ ] Interactive elements have focus states (via :focus from input-field)
- [ ] Mobile menu button has `aria-label`

### 7.5 Security
- [ ] No hardcoded API keys or secrets in HTML
- [ ] Email validation is client-side only (server validation required for production)
- [ ] Form handler is placeholder (no data transmitted)
- [ ] No external JavaScript dependencies (no supply chain risk)
- [ ] `rel="noopener"` should be added to external links in production

### 7.6 Missing Items for Production (Intentionally Deferred)
- [ ] Supabase backend integration for email collection
- [ ] Discord server creation and invite link
- [ ] Open Graph / Twitter Card meta tags and OG image asset
- [ ] Favicon and apple-touch-icon assets
- [ ] Analytics integration
- [ ] Cookie consent banner (if analytics added)
- [ ] Privacy policy page link
- [ ] Terms of service page link
- [ ] GDPR compliance for EU email collection
- [ ] Rate limiting on form submission endpoint
- [ ] Email confirmation / double opt-in flow
- [ ] Custom domain and SSL certificate

---

## 8. File Manifest

| File | Type | Size (approx) | Purpose |
|------|------|---------------|---------|
| `website/index.html` | HTML | ~30KB | Complete single-page landing |
| `website/IMPLEMENTATION_PLAN.md` | Markdown | ~12KB | This verification document |

---

## 9. Architecture Decisions

### 9.1 Single-File Architecture
**Decision**: All HTML, CSS, and JS in one `index.html` file.
**Rationale**: For a pre-launch landing page, a single self-contained file:
- Deploys anywhere with zero build step
- Has no dependency management
- Can be opened directly from filesystem for preview
- Minimizes HTTP requests (1 HTML + 1 font request)
- Is trivially portable to any hosting platform

### 9.2 No JavaScript Framework
**Decision**: Vanilla JavaScript only.
**Rationale**: The page has three interactive behaviors (form validation, scroll reveal, mobile menu). A framework would add unnecessary weight and complexity for these simple interactions.

### 9.3 CSS-Only Phone Mockup
**Decision**: The HUD phone mockup is built entirely with CSS and inline SVG.
**Rationale**: Eliminates the need for screenshot assets, ensures the mockup matches the design system tokens exactly, and allows animations (rider pulses, radar sweep, route dash) that bring the preview to life.

### 9.4 Placeholder Form Handler
**Decision**: Form submission simulates success with `setTimeout`.
**Rationale**: The backend integration depends on deployment decisions (Supabase vs third-party). The placeholder validates UX flow and can be swapped with a real endpoint in under 10 lines of code change.

---

*Document version: 1.0*
*Generated: 2026-03-16*
*Design system: CYBERPUNK_2087 v2.087*
