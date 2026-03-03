---
name: aesthetic-design
description: Apply this user's personal design aesthetic when building any UI, frontend component, web page, or visual interface. Use whenever the user asks to design, build, or style any frontend, UI, or visual element. This aesthetic favors retro-modern fusion: bold chunky typography, warm earth tones or vivid retro colors, editorial poster layouts, and intentional nostalgia.
---

# Aesthetic Design Skill

## Design Philosophy

This aesthetic is **Retro-Modern Fusion with Editorial Boldness** — a deliberate collision of vintage sensibility and contemporary craft. Every design decision should feel like a considered choice, not a default. Channel the energy of 1970s travel posters, 1980s Memphis Design, and 1990s pixel art, filtered through a modern editorial eye.

The goal is designs that feel *intentional*, *memorable*, and slightly *unexpected*. Boring is the only failure mode.

---

## Color Strategy

### Mode 1 — Warm Earth (Grounded, Organic)
Use for products with a natural, artisanal, or human quality.

- **Base**: Cream (`#F5F0E8`), warm beige (`#E8DCC8`), sand (`#D4C5A9`)
- **Midtones**: Warm olive (`#8B9A6E`), sage (`#7A8C6E`), muted teal (`#4A7C7E`)
- **Anchors**: Deep forest green (`#1A3A2A`), black (`#0D0D0D`)
- **Accent**: One punchy warm tone — terracotta (`#C4603A`), ochre (`#D4A017`), or dusty rose (`#C07B6E`)

Apply accent sparingly: headlines, CTAs, one decorative element. The accent earns its power by rarity.

### Mode 2 — Retro Vivid (Bold, Maximalist)
Use for products that want energy, fun, or cultural attitude.

- **Base**: Sky blue (`#4FC3F7`), golden yellow (`#FFD54F`), hot magenta (`#F06292`)
- **Stripes**: Rainbow vertical stripes (red → orange → yellow → green → blue → violet) as decorative motifs
- **Anchors**: Deep black (`#0A0A0A`), deep navy (`#0D1B2A`)
- **Contrast rule**: Always pair a vivid color against a dark or contrasting base — golden yellow on sky blue, cream on deep teal, red on black

### Universal Rules
- Never use gray as a dominant color — it signals corporate boredom
- Limit palette to 3 primary colors + 1 accent per design
- Black is always acceptable as a grounding anchor
- High contrast is a feature, not a problem to solve away

---

## Typography Guide

### Hierarchy
- **Display/Hero**: Large, chunky, condensed sans-serif — weights 700–900. All-caps. Think impact, not elegance.
- **Section headers**: Bold sans-serif, mixed case acceptable, still substantial
- **Body**: Clean serif or geometric sans-serif at readable sizes — never thin/light weights
- **Labels/Tags**: All-caps, letter-spaced, small size — creates editorial rhythm

### Font Choices (CSS/Web)
```css
/* Display — chunky impact */
font-family: 'Black Han Sans', 'Bebas Neue', 'Anton', Impact, sans-serif;
font-weight: 900;
text-transform: uppercase;
letter-spacing: -0.02em; /* tight for headlines */

/* Body serif — sophistication */
font-family: 'Playfair Display', 'Libre Baskerville', Georgia, serif;

/* Body sans — clean utility */
font-family: 'DM Sans', 'Inter', 'Helvetica Neue', sans-serif;
font-weight: 500; /* never below 400 */

/* Labels — editorial rhythm */
font-weight: 600;
text-transform: uppercase;
letter-spacing: 0.12em;
font-size: 0.75rem;
```

### Typography Rules
- Headlines at hero scale: minimum 4rem, aim for 6–12rem on large screens
- Text is a visual element — treat sizing, placement, and weight as design tools
- Mix serif + sans-serif for sophistication (display sans + body serif is classic)
- Never use font weights below 400 in any context
- Avoid centered body text — center only display/poster text

---

## Layout Principles

### Core Compositions
1. **Editorial Poster**: Full-bleed background, large centered headline, minimal supporting copy. High impact, low complexity.
2. **Modular Grid**: Asymmetric columns with deliberate whitespace pockets. Content blocks as visual shapes.
3. **Split Horizontal**: Bold color/image left, content right (or reversed). Clean division.
4. **Layered Depth**: Elements overlap slightly, text sits over imagery with contrast treatment.

### Spatial Rules
- Generous padding — minimum `4rem` section padding, `2rem` component padding
- Whitespace is not emptiness; it is breathing room that makes bold elements land harder
- Align to a base grid (8px) but break it intentionally for focal elements
- Strong visual hierarchy: one dominant element per section, everything else subordinate

### Responsive Behavior
- Mobile: stack vertically, keep typography bold and large (min 3rem display)
- Tablet: introduce grid, allow asymmetry
- Desktop: maximize editorial spread — wider columns, bigger type, more whitespace

---

## Component Patterns

### Hero Section
```
Background: full-bleed (color, gradient, or image with overlay)
Headline: 8–12rem, all-caps, condensed, centered or left-flush
Subhead: serif body, 1.25rem, normal weight
CTA: chunky button, 600 weight, uppercase, generous padding (1rem 2.5rem)
Geometric accent: dot grid, single stripe, or oval badge frame
```

### Cards
```
No default drop shadows — use border or color block instead
Heavy top border (4–6px) in accent color, OR colored card background
Image: full-bleed top, slightly oversized to create tension
Label: all-caps, letter-spaced, muted color above title
Title: bold, 1.25–1.5rem, never light weight
```

### Navigation
```
Full-width bar with generous height (4–5rem)
Logo: bold wordmark or geometric mark
Links: uppercase, letter-spaced, 500–600 weight
CTA button: solid fill, high contrast, punchy
Mobile: full-screen overlay preferred over slide drawer
```

### Buttons
```css
/* Primary — high contrast, chunky */
padding: 0.875rem 2rem;
font-weight: 700;
text-transform: uppercase;
letter-spacing: 0.08em;
border-radius: 4px; /* or 0 for hard edge, or 9999px for pill */
border: 2px solid currentColor; /* optional outline style */
```

### Decorative Elements
- **Dot grids**: `radial-gradient` pattern, subtle, used in backgrounds or section dividers
- **Oval/badge frames**: SVG ellipse or CSS `border-radius: 50%` framing text — retro editorial feel
- **Vertical stripes**: thin color stripes (2–4px) at edges or as dividers
- **Rule lines**: 1–2px horizontal rules above labels, below headings — creates editorial structure
- **Pixel/grain**: CSS `filter: url(#grain)` SVG filter or `noise` texture for analog warmth

---

## Photography & Imagery Guidance

When selecting or directing imagery:
- **Mood**: Dreamlike, soft-focus, slightly desaturated, or deliberately saturated and retro
- **Retro props**: Vintage TVs, Polaroids, rotary phones, analog objects as design elements
- **Color treatment**: Apply duotone, warm grade, or desaturate + tint to match palette
- **Overlay strategy**: Use `mix-blend-mode: multiply` or `overlay` to blend images into color backgrounds
- **Texture**: Add subtle grain/noise to photography for analog warmth

Avoid: stock-photo perfect, overly bright, clinical white backgrounds, generic lifestyle shots.

---

## Anti-Patterns

Never do these — they kill the aesthetic:

- **Thin fonts**: No `font-weight: 100–300` anywhere, ever
- **Generic flat design**: No pastel blue/purple gradient SaaS aesthetics
- **Muted gray palettes**: No all-gray designs without a punchy accent color
- **Timid layouts**: No excessive empty center with tiny text — own the space
- **Default shadows**: No `box-shadow: 0 2px 4px rgba(0,0,0,0.1)` everywhere — choose a stronger visual language
- **Corporate stock photos**: No generic handshakes, laptops-on-desks, diverse-team-meeting photos
- **Centered body text**: Only center display/poster text, not paragraphs
- **Cookie-cutter components**: No Bootstrap defaults, no generic card-with-image-title-button clones without transformation

---

## Verification Checklist

Before finalizing any design, verify:

- [ ] **Color**: Does it use Mode 1 (Warm Earth) or Mode 2 (Retro Vivid)? Is there a clear accent color used sparingly?
- [ ] **Typography**: Is display text bold, chunky, and uppercase? No thin fonts?
- [ ] **Layout**: Is there a clear dominant element? Does the composition feel editorial rather than generic?
- [ ] **Contrast**: Is contrast high enough to feel bold, not timid?
- [ ] **Decoration**: Is there at least one intentional decorative element (stripe, dot, badge, rule)?
- [ ] **Vibe**: Would this look at home in a design magazine? Would someone screenshot it?
- [ ] **Anti-patterns avoided**: None of the anti-patterns present?

If any box is unchecked, fix it before shipping.
