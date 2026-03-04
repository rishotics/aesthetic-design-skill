# Aesthetic Design Skill for Claude Code

A Claude Code skill that encodes a personal **Retro-Modern Fusion** design aesthetic — bold, editorial, intentional. Install it once and Claude automatically applies it whenever you build any UI or frontend.

## The Aesthetic

**Retro-Modern Fusion with Editorial Boldness.** Think 1970s travel posters meets 1980s Memphis Design meets modern editorial craft. Every design choice is deliberate — chunky type, vivid or earthy color, poster-style layouts, and just enough nostalgia to feel human.

Two color modes:
- **Warm Earth** — creams, olives, teal, terracotta. Grounded, artisanal.
- **Retro Vivid** — golden yellows, magentas, sky blues, rainbow stripes. Energetic, maximalist.

What it avoids: thin fonts, muted gray palettes, pastel SaaS gradients, timid layouts, corporate stock photos.

## Installation

**Global (all projects):**
```bash
mkdir -p ~/.claude/skills/aesthetic-design
cp SKILL.md ~/.claude/skills/aesthetic-design/SKILL.md
```

**Single project only:**
```bash
mkdir -p .claude/skills/aesthetic-design
cp SKILL.md .claude/skills/aesthetic-design/SKILL.md
```

## Usage

Once installed, it works automatically. Just ask Claude to build any UI:

```
Build a landing page for my app
Create a pricing section
Style this navbar
```

Claude reads the skill's description and applies the aesthetic without you having to mention it. To invoke explicitly:

```
/aesthetic-design build a signup form
```

## What's in the Skill

| Section | What it covers |
|---|---|
| Color Strategy | Hex values, palette rules, accent usage for both modes |
| Typography Guide | Font choices, weights, sizing, CSS snippets |
| Layout Principles | 4 named compositions, spacing rules, responsive behavior |
| Component Patterns | Hero, cards, nav, buttons, decorative elements |
| Photography Guidance | Mood direction, color treatment, overlay techniques |
| Anti-Patterns | Explicit list of what breaks the aesthetic |
| Verification Checklist | 7-point check before shipping any design |

## File

The entire skill lives in [`SKILL.md`](./SKILL.md) — a single markdown file with YAML frontmatter that Claude Code reads as a skill definition.
