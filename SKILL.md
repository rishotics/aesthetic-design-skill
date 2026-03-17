---
name: aesthetic-design
description: Apply this user's personal design aesthetic when building any UI, frontend component, web page, or visual interface. Use whenever the user asks to design, build, or style any frontend, UI, or visual element. This aesthetic favors retro-modern fusion: bold chunky typography, warm earth tones or vivid retro colors, editorial poster layouts, cinematic photography, text-as-image masking, and intentional nostalgia.
---

# Aesthetic Design Skill

## Design Philosophy

This aesthetic is **Retro-Modern Fusion with Editorial Boldness** — a deliberate collision of vintage sensibility and contemporary craft. Every design decision should feel like a considered choice, not a default. Channel the energy of 1970s travel posters, 1980s Memphis Design, Japanese cassette tape packaging, golden-hour film photography, and modern editorial web design.

The goal is designs that feel *intentional*, *memorable*, and slightly *unexpected*. Every screen should feel like something people would screenshot and save. Boring is the only failure mode.

**Core psychological triggers**: nostalgia (warmth, trust), pattern interrupt (unexpected type or layout), identity reinforcement (the viewer sees their aspirational self), and curated scarcity (what's intentionally left out matters as much as what's shown).

---

## Color Strategy

### Mode 1 — Warm Earth (Grounded, Organic)
Use for products with a natural, artisanal, or human quality.

- **Base**: Cream (`#F5F0E8`), warm beige (`#E8DCC8`), sand (`#D4C5A9`)
- **Midtones**: Warm olive (`#8B9A6E`), sage (`#7A8C6E`), muted teal (`#4A7C7E`)
- **Anchors**: Deep forest green (`#1A3A2A`), black (`#0D0D0D`)
- **Accent**: One punchy warm tone — terracotta (`#C4603A`), ochre/golden yellow (`#D4A017`), or dusty rose (`#C07B6E`)
- **Sunset warmth**: Amber (`#D4893A`), burnt sienna (`#A0522D`), golden hour orange (`#E8913A`) — inspired by film photography

Apply accent sparingly: headlines, CTAs, one decorative element. The accent earns its power by rarity.

### Mode 2 — Retro Vivid (Bold, Maximalist)
Use for products that want energy, fun, or cultural attitude.

- **Base**: Sky blue (`#4FC3F7`), golden yellow (`#FFD54F`), hot magenta (`#F06292`)
- **Stripes**: Rainbow vertical stripes (red → orange → yellow → green → blue → violet) as decorative motifs
- **Anchors**: Deep black (`#0A0A0A`), deep navy (`#0D1B2A`)
- **Neon accents**: Electric orange (`#FF6B35`), halftone blue (`#4A5FE0`), aura violet (`#8B5CF6`)
- **Contrast rule**: Always pair a vivid color against a dark or contrasting base — golden yellow on sky blue, cream on deep teal, red on black

### Mode 3 — Dark Editorial (Premium, High-Impact)
Use for portfolio sites, premium products, or when maximum authority is needed.

- **Base**: True black (`#0A0A0A`), charcoal (`#1A1A1A`)
- **Type**: Pure white (`#FAFAFA`), off-white (`#E8E4DE`)
- **Accent**: Signal red (`#E63B2E`) or burnt orange (`#D4603A`) — used for labels, section markers, highlights
- **Image treatment**: Black & white photography with high contrast, or cinematic color grading

### Universal Rules
- Never use gray as a dominant color — it signals corporate boredom
- Limit palette to 3 primary colors + 1 accent per design
- Black is always acceptable as a grounding anchor
- High contrast is a feature, not a problem to solve away
- Warm color temperature across all modes — even blues lean teal, not clinical

---

## Typography Guide

### Hierarchy
- **Display/Hero**: Two styles, choose per project:
  - **Condensed Impact**: Large, chunky condensed sans-serif — weights 700–900. All-caps. Think bold presence.
  - **Ornamental Serif**: Decorative swash serifs with ligatures and flourishes — think album covers, vintage signage. Mixed case, elegant but heavy.
- **Section headers**: Bold sans-serif, mixed case acceptable, still substantial
- **Accent script**: Italic script or hand-lettered feel for subheads or accent phrases — adds warmth and human touch
- **Body**: Clean serif or geometric sans-serif at readable sizes — never thin/light weights
- **Labels/Tags**: All-caps, letter-spaced, small size — creates editorial rhythm
- **Metadata**: Monospace or small caps for dates, numbers, technical details — adds grid texture

### Font Choices (CSS/Web)
```css
/* Display — chunky condensed impact */
font-family: 'Black Han Sans', 'Bebas Neue', 'Anton', Impact, sans-serif;
font-weight: 900;
text-transform: uppercase;
letter-spacing: -0.02em;

/* Display — ornamental serif (album cover feel) */
font-family: 'Playfair Display', 'Bodoni Moda', 'Libre Bodoni', Georgia, serif;
font-weight: 900;
font-style: italic; /* swash variant when available */

/* Accent script — warm human touch */
font-family: 'Dancing Script', 'Pacifico', 'Great Vibes', cursive;
font-weight: 700;

/* Body serif — sophistication */
font-family: 'Playfair Display', 'Libre Baskerville', Georgia, serif;

/* Body sans — clean utility */
font-family: 'DM Sans', 'Inter', 'Helvetica Neue', sans-serif;
font-weight: 500; /* never below 400 */

/* Metadata/labels — editorial grid */
font-weight: 600;
text-transform: uppercase;
letter-spacing: 0.12em;
font-size: 0.75rem;
```

### Typography Rules
- Headlines at hero scale: minimum 4rem, aim for 6–12rem on large screens
- Text is a visual element — treat sizing, placement, and weight as design tools
- Mix serif + sans-serif for sophistication (display sans + body serif, or display serif + accent script)
- Never use font weights below 400 in any context
- Avoid centered body text — center only display/poster text
- Use vertical/rotated text for sidebar labels (e.g., "DESIGN BY PASKA" running up the left edge)
- Mix type scales dramatically within a single composition — giant display + tiny metadata creates editorial tension

---

## Layout Principles

### Core Compositions
1. **Editorial Poster**: Full-bleed background, large centered headline, minimal supporting copy. High impact, low complexity. (Orange sunset poster, Free Bird poster)
2. **Text-Through-Image (Masking)**: Massive display type with photography visible through the letterforms. The text becomes both message and image simultaneously. Use `background-clip: text` in CSS. (RETRO/Vespa, ESCAPE/flowers, A HOUSE, SERVICES)
3. **Modular Grid**: Asymmetric columns with deliberate whitespace pockets. Content blocks as visual shapes. (Daft Punk grid, cassette tape layouts)
4. **Split Horizontal**: Bold color/image left, content right (or reversed). Clean division.
5. **Layered Depth**: Elements overlap slightly, text sits over imagery with contrast treatment. Oval/circular framing creates porthole views into scenes. (Someday Falling)
6. **Dark Editorial Web**: Full-width sections alternating black and image, massive white type, red accent labels, numbered sections. (Alex Graham portfolio, shipping site)
7. **Travel Postcard Collage**: Central image framed by type on all sides, stamp/postcard decorative elements, warm cream border. (Florida weekend, Sun n Sand)

### Spatial Rules
- Generous padding — minimum `4rem` section padding, `2rem` component padding
- Whitespace is not emptiness; it is breathing room that makes bold elements land harder
- Align to a base grid (8px) but break it intentionally for focal elements
- Strong visual hierarchy: one dominant element per section, everything else subordinate
- Use metadata scattered at edges (dates, credits, numbers) to create editorial structure

### Responsive Behavior
- Mobile: stack vertically, keep typography bold and large (min 3rem display)
- Tablet: introduce grid, allow asymmetry
- Desktop: maximize editorial spread — wider columns, bigger type, more whitespace

---

## Component Patterns

### Hero Section
```
Background: full-bleed (color, gradient, or cinematic image with overlay)
Headline: 8–12rem, all-caps condensed OR ornamental serif
  - Option A: text over image with contrast (text-shadow or overlay)
  - Option B: text-through-image masking (background-clip: text)
Subhead: accent script italic OR serif body, 1.25rem
CTA: chunky button, 600 weight, uppercase, generous padding (1rem 2.5rem)
Metadata: scattered small text — date, credit, location — at poster edges
```

### Cards
```
No default drop shadows — use border or color block instead
Heavy top border (4–6px) in accent color, OR colored card background
Image: full-bleed top, slightly oversized to create tension
  - Film grain or warm color grade on images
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

### Section Numbering
```
Use oversized outline numbers (01, 02, 03) as section markers
Font: display weight, often with a slash or dot separator (Ø1)
Pairs with: section title in bold, body in regular weight
Creates: editorial magazine structure, implies curated order
```

### Decorative Elements
- **Dot grids**: `radial-gradient` pattern, subtle, used in backgrounds or section dividers
- **Oval/badge frames**: SVG ellipse or CSS `border-radius: 50%` framing text or images — retro editorial feel; also use circular/porthole image crops
- **Vertical stripes**: thin color stripes (2–4px) at edges or as dividers — rainbow stripe motifs reference cassette tape and VHS packaging
- **Rule lines**: 1–2px horizontal rules above labels, below headings — creates editorial structure
- **Film grain/noise**: CSS `filter: url(#grain)` SVG filter or CSS noise overlay for analog warmth — apply to images AND backgrounds
- **Halftone/duotone**: Two-color image treatment for stylized photography — use CSS filters or SVG
- **Aura blobs**: Soft radial gradients (`radial-gradient(circle, #FFB347, transparent)`) as floating accent shapes — modernizes the retro base
- **Stamp/postcard elements**: Small bordered rectangles with images inside, tilted slightly, as decorative collage pieces
- **Rotated sidebar text**: Vertical labels running along edges — "DESIGN BY...", "VOL. 01", dates
- **Star/sparkle accents**: Small 4-point or 8-point stars as decorative punctuation between sections

---

## Photography & Imagery Guidance

When selecting or directing imagery:
- **Mood**: Cinematic golden hour, soft-focus, warm film grain — think 35mm Kodak or Fujifilm look
- **Retro props**: Vintage cars, VHS tapes, cassette players, vinyl record shops, old cameras, Vespas, neon motel signs — objects that trigger instant nostalgia
- **Places**: Record shops, Italian streets, desert motels, palm-lined roads, candlelit dinners — evocative settings with warm character
- **Color treatment**: Apply warm color grade, duotone, or halftone effect. Desaturate + tint with amber/teal for analog film feel
- **Overlay strategy**: Use `mix-blend-mode: multiply` or `overlay` to blend images into color backgrounds
- **Texture**: Add film grain/noise to all photography — no clean digital photos
- **Black & white**: For dark editorial mode, use high-contrast B&W with dramatic lighting
- **Aura/blur effects**: Apply colored blur halos (orange + violet) for dreamy psychedelic treatments

Avoid: stock-photo perfect, overly bright, clinical white backgrounds, generic lifestyle shots, anything that looks like it was taken on an iPhone in 2024 with no grading.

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
- **Clean digital photography**: No ungraded, grain-free, perfectly-lit modern photos — they break the analog warmth
- **Single-weight type layouts**: Never use only one font weight — the tension between massive display and tiny metadata is essential
- **Symmetric/safe layouts**: Don't center everything neatly — asymmetry and edge-pinned elements create energy

---

## Scroll-Stopping Techniques

These patterns make designs feel native to culture rather than generic:

1. **Curiosity gap**: Show partial text clipped by image edges — the viewer's brain completes it
2. **Pattern interrupt**: Use unexpected type scale (12rem headline next to 0.6rem metadata) to break visual monotony
3. **Text-through-image masking**: The most distinctive technique in this aesthetic — massive type reveals photography through letterforms, making text and image one element
4. **Identity reinforcement**: Use aspirational but authentic imagery (record shops, European streets, golden hour) that lets the viewer project themselves
5. **Analog warmth signals**: Film grain, warm color grades, retro objects — these unconsciously signal "human-made, curated" vs "AI-generated, clinical"
6. **Editorial authority**: Scattered metadata (dates, volume numbers, credits) signals curation and intentionality, like a magazine spread

---

## Verification Checklist

Before finalizing any design, verify:

- [ ] **Color**: Does it use Mode 1 (Warm Earth), Mode 2 (Retro Vivid), or Mode 3 (Dark Editorial)? Is there a clear accent color?
- [ ] **Typography**: Is display text bold and impactful? Is there dramatic scale contrast (huge + tiny)? No thin fonts?
- [ ] **Layout**: Is there a clear dominant element? Does the composition feel editorial rather than generic?
- [ ] **Texture**: Is there film grain, noise, halftone, or analog warmth? No clean digital flatness?
- [ ] **Contrast**: Is contrast high enough to feel bold, not timid?
- [ ] **Decoration**: Is there at least one intentional decorative element (stripe, grain, badge, aura blob, rotated text)?
- [ ] **Photography**: If images are used, do they have warm grading, grain, or retro treatment?
- [ ] **Scroll-stop**: Would someone pause, screenshot, or save this? Is there a pattern interrupt?
- [ ] **Anti-patterns avoided**: None of the anti-patterns present?

If any box is unchecked, fix it before shipping.
