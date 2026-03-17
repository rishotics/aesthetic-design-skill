# Aesthetic Design Skill for Claude Code

![Aesthetic Design Skill](https://wgunica1uhl5nijm.public.blob.vercel-storage.com/generated/47615871-0069-4b0b-bc9e-4b6bcb2daee1.png)

A Claude Code skill that encodes a personal **Retro-Modern Fusion** design aesthetic into a single installable file. Once installed, Claude automatically applies this aesthetic whenever you build any UI, frontend, or visual interface — no prompting required.

Stop shipping generic AI-generated UIs. Start shipping designs people screenshot.

---

## Why This Exists

Every AI coding tool produces the same output: pastel gradients, thin fonts, rounded cards with subtle shadows, safe centered layouts. It all looks the same because there's no taste encoded in the system.

This skill fixes that. It teaches Claude a specific design language — derived from 40+ curated inspiration images spanning 1970s travel posters, 1980s Memphis Design, Japanese cassette tape packaging, golden-hour film photography, and modern editorial web design — so every UI it builds has a point of view.

---

## The Aesthetic

**Retro-Modern Fusion with Editorial Boldness.**

A deliberate collision of vintage sensibility and contemporary craft. Every design decision feels like a considered choice, not a default. The goal is designs that feel *intentional*, *memorable*, and slightly *unexpected*.

### Three Color Modes

| Mode | Palette | Use When |
|---|---|---|
| **Warm Earth** | Creams, olives, teal, terracotta, golden hour amber | Natural, artisanal, human products |
| **Retro Vivid** | Golden yellows, magentas, sky blues, rainbow stripes, neon accents | Energy, fun, cultural attitude |
| **Dark Editorial** | True black, white type, signal red accent | Portfolio sites, premium, maximum authority |

### Typography

Two display styles depending on the project:

- **Condensed Impact** — Massive chunky all-caps sans-serif (Bebas Neue, Anton, Black Han Sans). Bold presence.
- **Ornamental Serif** — Decorative swash serifs with flourishes (Playfair Display, Bodoni Moda). Album cover energy.

Both paired with accent scripts for warmth and small-caps metadata for editorial structure. Never thin. Never light. Minimum `font-weight: 400` everywhere.

### Seven Layout Compositions

1. **Editorial Poster** — Full-bleed background + centered headline. High impact, low complexity.
2. **Text-Through-Image** — Massive type with photography visible through letterforms (`background-clip: text`).
3. **Modular Grid** — Asymmetric columns with deliberate whitespace pockets.
4. **Split Horizontal** — Bold color/image on one side, content on the other.
5. **Layered Depth** — Overlapping elements, text over imagery, porthole framing.
6. **Dark Editorial Web** — Black sections, white type, red labels, numbered sections.
7. **Travel Postcard Collage** — Central image framed by type, stamp decorations, cream border.

### What It Avoids

- Thin fonts (`font-weight: 100-300`)
- Pastel blue/purple SaaS gradients
- Muted all-gray palettes
- Default box shadows everywhere
- Corporate stock photography
- Bootstrap defaults without transformation
- Clean, ungraded digital photography
- Symmetric/safe centered layouts

---

## Installation

### Global (all projects, recommended)

```bash
git clone https://github.com/rishotics/aesthetic-design-skill.git
mkdir -p ~/.claude/skills/aesthetic-design
cp aesthetic-design-skill/SKILL.md ~/.claude/skills/aesthetic-design/SKILL.md
```

Or if you already have the repo:

```bash
mkdir -p ~/.claude/skills/aesthetic-design
cp SKILL.md ~/.claude/skills/aesthetic-design/SKILL.md
```

### Single project only

```bash
mkdir -p .claude/skills/aesthetic-design
cp SKILL.md .claude/skills/aesthetic-design/SKILL.md
```

### Symlink (stays in sync with repo updates)

```bash
mkdir -p ~/.claude/skills/aesthetic-design
ln -s /path/to/aesthetic-design-skill/SKILL.md ~/.claude/skills/aesthetic-design/SKILL.md
```

---

## Usage

### Automatic (just build stuff)

Once installed globally, the skill auto-triggers on any UI/design request. Just ask naturally:

```
Build me a landing page for a coffee brand
Create a portfolio site
Style this dashboard
Design a pricing section
```

Claude reads the skill's description and applies the retro-modern aesthetic automatically — no special syntax needed.

### Explicit invocation

```
/aesthetic-design build a signup form
```

---

## What's Inside

The entire skill lives in a single [`SKILL.md`](./SKILL.md) file (262 lines). Here's what it covers:

| Section | What It Teaches Claude |
|---|---|
| **Design Philosophy** | Core aesthetic identity, psychological triggers (nostalgia, pattern interrupt, identity reinforcement) |
| **Color Strategy** | 3 color modes with specific hex values, palette rules, accent usage, universal contrast rules |
| **Typography Guide** | 6-level type hierarchy, CSS font stacks, display/serif/script options, sizing rules |
| **Layout Principles** | 7 named compositions, spatial rules (padding, grid, whitespace), responsive behavior |
| **Component Patterns** | Hero sections, cards, navigation, buttons, section numbering, 10 decorative element types |
| **Photography Guidance** | Mood direction, retro props, color grading, overlay techniques, film grain treatment |
| **Scroll-Stopping Techniques** | 6 patterns: curiosity gap, pattern interrupt, text masking, analog warmth signals |
| **Anti-Patterns** | 11 explicit things that kill the aesthetic |
| **Verification Checklist** | 9-point check before shipping any design |

---

## How It Works

Claude Code skills are markdown files with YAML frontmatter that Claude loads into context when relevant. The `description` field tells Claude when to activate:

```yaml
---
name: aesthetic-design
description: Apply this user's personal design aesthetic when building any UI,
  frontend component, web page, or visual interface...
---
```

When you ask Claude to build a UI, it matches your request against installed skill descriptions and pulls in the full skill content. Every color choice, font weight, layout decision, and decorative element is then guided by the skill's instructions.

No API keys. No dependencies. No configuration. Just a markdown file that makes Claude opinionated about design.

---

## Inspiration

This aesthetic was synthesized from 40+ curated reference images spanning:

- Vintage travel posters and album covers
- Japanese cassette tape and VHS packaging design
- 1980s Memphis Design and rainbow stripe motifs
- Golden-hour cinematic film photography (35mm Kodak/Fujifilm look)
- Modern editorial web design and portfolio sites
- Retro advertising typography (Advercase, condensed grotesks)
- Duotone, halftone, and aura blur photo treatments

The skill encodes these visual patterns as written instructions — no image references needed. It's fully portable and loads fast.

---

## Customization

Fork the repo and edit `SKILL.md` to make it yours:

- **Swap color modes** — Replace hex values with your brand palette
- **Change font stacks** — Prefer different typefaces? Update the CSS snippets
- **Add layout patterns** — Document your own compositions
- **Adjust anti-patterns** — What does *your* aesthetic avoid?
- **Modify the checklist** — Add verification steps specific to your workflow

After editing, re-copy to `~/.claude/skills/aesthetic-design/SKILL.md` to update globally.

---

## License

MIT
