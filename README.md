# Veridian Twin — Building Blocks

A single-file, production-quality landing page for a **real estate intelligence platform** with an interactive **3D digital twin city**. Built as a reusable reference template — swap the brand, districts, and listings to launch a similar immersive property site in minutes.

![Landing type](https://img.shields.io/badge/type-Immersive%20SaaS%20Landing-3b82f6)
![Stack](https://img.shields.io/badge/stack-HTML%20%2B%20CSS%20%2B%20Three.js-22d3ee)
![Build](https://img.shields.io/badge/build-None%20required-34d399)

---

## Overview

**Veridian Twin** presents a futuristic real estate platform where users explore a living 3D metropolis, overlay market data (heatmaps, demand, affordability), browse premium listings, and run mortgage calculations — all in one scrollable experience.

The 3D city runs as a full-viewport background layer. Content sections scroll over it with glassmorphism panels, while dedicated **Explore Mode** unlocks full 3D navigation controls.

---

## Features

### 3D Digital Twin
- Interactive **Three.js** city with 7 districts (procedural buildings, labels, glow rings)
- **OrbitControls** — click districts, drag to orbit, scroll for page content
- Camera presets: Orbit, Aerial, Street, Close-up
- **Auto tour** cycles through districts
- **Explore Mode** with minimap, zoom slider, and keyboard shortcuts (`Esc`, arrow keys)
- Data overlays: Districts, Heatmap, Demand, Affordability (with live legend)
- District popup with demand %, heat index, listing count, and fly-to action

### Landing Page Sections
| Section | Description |
|---------|-------------|
| **Hero** | Headline, animated stat counters, CTA to enter 3D city, live district pulse panel |
| **Trust strip** | Infinite-scrolling credibility badges (SOC 2, volume, investors, AI updates) |
| **Premium Rentals** | Filterable property cards with images, specs, badges, map overlay |
| **Properties For Sale** | Investment-grade listings with cap rates, NOI, market snapshot banner |
| **Mortgage Calculator** | Live affordability score, payment breakdown, progress meter |
| **Testimonials** | Three investor quotes with avatars |
| **Why Veridian** | Feature grid + final CTA block |
| **Footer** | Multi-column links, social icons, copyright |

### UX & Polish
- Page loader with branded animation
- Scroll progress bar
- Sticky glassmorphism navigation with search
- Scroll-reveal animations
- Mobile-responsive layout with hamburger menu
- Floating action button to return to 3D view
- Search across districts and listings with toast feedback
- Ambient gradient orbs and film-grain texture

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Markup | Semantic HTML5 |
| Styling | Vanilla CSS (custom properties, grid, flexbox, backdrop-filter) |
| 3D | [Three.js](https://threejs.org/) v0.128 (ES modules via import map) |
| Icons | [Font Awesome](https://fontawesome.com/) 6.5 |
| Fonts | Orbitron, Outfit, Plus Jakarta Sans (Google Fonts) |
| Images | Unsplash (CDN URLs) |
| Build | None — open directly in a browser |

---

## Quick Start

### Option 1 — Open locally
```bash
# From this directory
xdg-open "building blocks.html"   # Linux
open "building blocks.html"       # macOS
start "building blocks.html"      # Windows
```

### Option 2 — Local server (recommended for ES modules)
```bash
npx serve .
# or
python3 -m http.server 8080
```
Then visit `http://localhost:8080/building%20blocks.html`

> **Note:** Some browsers restrict ES module loading from `file://` URLs. A local HTTP server is the most reliable way to run the 3D scene.

---

## Project Structure

```
buildingBlocks/
├── README.md              # This file
└── building blocks.html   # Complete single-file app (HTML + CSS + JS)
```

Everything lives in one self-contained HTML file (~3,200 lines):
- Lines 1–2000: CSS design system and component styles
- Lines 2000–2540: HTML structure and content
- Lines 2540–3265: Three.js scene + page interactivity (ES module)

---

## Customization Guide

1. **Rebrand** — Update `<title>`, meta description, logo text, and footer copy.
2. **Districts** — Edit the `districts` array in the `<script type="module">` block (name, position, color, demand/heat/afford scores, descriptions).
3. **Listings** — Replace property cards in `#rent` and `#sell` sections; keep `data-search` attributes for nav search.
4. **Colors** — Adjust CSS variables in `:root` (`--accent`, `--cyan`, `--bg-deep`, etc.).
5. **Stats** — Change `data-count`, `data-prefix`, and `data-suffix` on `.stat-number` elements in the hero.

---

## Browser Support

- Chrome / Edge 90+
- Firefox 88+
- Safari 15+

Requires WebGL support for the 3D city. The page degrades gracefully — content sections remain fully usable if WebGL is unavailable.

---

## AI Prompt — Recreate a Landing Site Like This

Copy the prompt below into your AI assistant (Cursor, ChatGPT, Claude, etc.) to generate a similar single-file landing page. Replace the bracketed placeholders with your product details.

---

```
Create a professional, single-file HTML landing page (one .html file with embedded CSS and JavaScript — no build step, no frameworks) for a [PRODUCT NAME] platform in the [INDUSTRY, e.g. real estate / proptech / urban analytics] space.

## Product concept
[1–2 sentences describing what the product does, e.g. "An AI-powered digital twin that lets investors explore a 3D city, view market heatmaps, and browse premium property listings in one immersive interface."]

## Visual design
- Dark, premium SaaS aesthetic — deep navy/black background (#030712 range)
- Glassmorphism UI: frosted panels with backdrop-filter blur, subtle blue borders (rgba accent ~0.18 opacity)
- Accent palette: electric blue (#3b82f6), cyan (#22d3ee), success green, warning amber
- Typography: display font for headings (e.g. Outfit), tech/sci-fi font for hero accents (e.g. Orbitron), clean sans for body (e.g. Plus Jakarta Sans)
- Ambient floating gradient orbs (animated blur circles) + subtle film-grain noise overlay
- Rounded corners (24–32px on cards), pill buttons, soft glow shadows on CTAs
- Smooth scroll, scroll-reveal animations on sections, fixed scroll progress bar at top
- Fully responsive: mobile hamburger nav, stacked grids, touch-friendly controls

## Page structure (scrollable content over fixed 3D background)

### Global chrome
- Fixed sticky nav: logo, search input, anchor links, primary CTA button, mobile menu toggle
- Page loader (spinner + "Loading…" text) that fades out on load
- Footer: brand blurb, 3 link columns (Platform, Company, Legal), social icons, copyright

### Hero section
- Badge pill: "Live Digital Twin · [N] Districts" with pulsing dot
- H1 with emphasized second line in accent color/italic
- Subheadline explaining the value proposition
- 3 animated stat counters (e.g. listings, occupancy, transaction volume) — count up on scroll into view
- Two CTAs: primary "Enter 3D [Environment]" button, secondary "Browse Listings" link
- Side panel: hero image with overlay label + live "District Pulse" list showing each zone with demand bar

### Trust strip
- Horizontally scrolling marquee of credibility items (certifications, user count, data freshness, ratings) — duplicate items for seamless loop

### Content sections (each with eyebrow label, h2 title, short description)
1. **Premium Rentals** (#rent) — 3 property cards in a grid: image, district tag, favorite button, hover "View on Map" overlay, price, bed/bath/sqft chips, status badge, footer meta. Filter tabs (All / Luxury / Smart Home). "View All" CTA.
2. **Properties For Sale** (#sell) — 3 investment cards: cap rate, NOI, growth %, 1031 eligibility badges. Market snapshot banner with 3 stats.
3. **Mortgage / Affordability** (#mortgage) — interactive calculator form (home price, down payment %, interest rate, loan term, annual income) with live results: monthly payment, P&I breakdown, affordability score meter (color-coded bar).
4. **Testimonials** — 3 cards: 5 stars, quote, avatar image, name, role/company.
5. **Platform features** — 4-icon feature grid (Digital Twin, Heatmaps, AI Forecasts, Verified Data) + centered CTA block with two buttons.

## Interactive 3D background (Three.js via ES module import map)
Use Three.js (v0.128+) with OrbitControls and CSS2DRenderer for district labels.

### Scene
- Full-viewport fixed canvas behind scrollable content (z-index layering)
- Procedural low-poly city: ground plane, ~[N] district clusters with varied building heights (BoxGeometry), emissive materials, district color coding
- Glowing ring markers under each district, CSS2D name labels
- Directional + ambient lighting, subtle fog, starfield or particle sky optional

### District data model
Array of districts, each with: name, short name, 3D position [x,y,z], hex color, demand (0–1), affordability (0–1), heat index (0–1), listing count, description text.

### 3D UI panels (glassmorphism sidebars)
- **3D Navigation panel**: camera presets (Orbit / Aerial / Street / Close), zoom slider + buttons, district list buttons, Reset + Explore actions, keyboard hint text
- **City HUD**: overlay mode tabs (Districts / Heatmap / Demand / Affordability) with dynamic color legend
- **Minimap**: small canvas showing district positions and camera direction
- **District popup**: demand %, heat index, listings, description, Fly To + View Listings buttons
- **Explore bar**: banner when in explore mode with Exit (Esc) button
- **Orbit hint**: dismissible tooltip for click/drag/scroll interaction
- **FAB button**: floating cube icon to scroll back to top / 3D view

### 3D interactions
- Click district mesh → fly camera with eased animation, show popup, highlight ring
- Raycasting for district selection
- Auto tour: cycle districts every ~4.5s
- Explore mode: enables full nav panel, minimap, HUD; scroll locked to top; Esc exits
- Overlay modes recolor buildings by heatmap/demand/affordability thresholds
- Sync hero district list and 3D nav with selected district
- Property card "View on Map" / search → fly to matching district

### Page ↔ 3D integration
- Nav search filters listings by data-search attribute, shows toast, flies to district on match
- Scroll progress, nav background change on scroll, intersection observer for reveal animations
- Hero "Enter 3D" and nav "3D City" trigger explore mode or fly to overview

## Technical requirements
- Single self-contained .html file
- import map for three + three/addons/ from unpkg CDN
- Font Awesome 6 + Google Fonts via CDN
- Unsplash images for properties, city, avatars (lazy loading)
- Semantic HTML, aria labels on interactive controls
- No TypeScript, no React, no npm — must run with `npx serve` or any static server
- Clean, commented CSS with :root design tokens
- Mortgage math: standard amortization formula, affordability = monthly payment / (annual income / 12) ratio

## Content tone
Professional, institutional-grade, data-driven. Copy should feel like a Series B proptech / fintech product — confident, specific numbers, investor-focused language.

## Deliverable
Output the complete `index.html` (or `[product-name].html`) file ready to open in a browser. Include realistic placeholder data for [N] districts and [6+] property listings that reference those district names.
```

---

## License

This template is provided as a building block for personal and commercial projects. Replace placeholder brand names, statistics, and claims before production use.

---

## Credits

- [Three.js](https://threejs.org/) — 3D rendering
- [Font Awesome](https://fontawesome.com/) — Icons
- [Google Fonts](https://fonts.google.com/) — Typography
- [Unsplash](https://unsplash.com/) — Placeholder imagery
