# Reading Journal Design System

A reusable design-system package generated from the Open Design project **"Web Prototype"** (`e3b06164-5e79-4405-87b4-02dded8e4ec4`). It documents the warm, "Warme Schokolade" (warm chocolate) visual language of a personal reading-tracker app and packages it so any future project can bind the same tokens and components instead of reinventing them.

## Product Overview

Reading Journal is a personal book-tracking app for iOS and Android that helps an active reader log what they're reading, track daily reading time and streaks, and plan upcoming reading sessions. The product supports three primary surfaces: a **Bibliothek** (library) home screen with status-filtered book rows and progress tracking, a **Statistik** screen that visualizes pages/minutes/streak data, and a **Planer** screen for reading goals and a weekly plan. Adding a book is handled through a bottom-sheet creation flow. The app offers a full light/dark theme and presents itself with a cozy, editorial, warm-beige-and-chocolate visual identity rather than a cold productivity aesthetic.

## Source Context

This package is built entirely from one copied evidence file from the source project: `reading-journal-style-preview.html`, a German-language style-reference page documenting the live CSS custom properties and representative components from the app's `src/index.css`. No repository, GitHub link, or additional screenshots were part of the source evidence — see `context/source-context.md` for the handoff record and `context/provenance.md` for what is verified against that source versus newly generated.

## How to Use

1. **`DESIGN.md`** — the authoritative spec: color, typography, spacing, layout, components, motion, voice, anti-patterns. Read this before generating anything with this system.
2. **`SKILL.md`** — agent-facing instructions for how to apply this system to a new artifact.
3. **`colors_and_type.css`** — paste into the first `<style>` block of a new artifact to bind every color and type token verbatim.
4. Open the cards below in order to review the system, then open `ui_kits/app/index.html` to see the tokens applied to real screens.

## Preview Manifest

Open these `preview/*.html` cards in order to review this package:

1. `preview/colors-primary.html` — full light/dark palette with hex values
2. `preview/typography-specimens.html` — the three-typeface system at real sizes
3. `preview/spacing-tokens.html` — spacing scale, radius, and shadow tokens
4. `preview/components-buttons.html` — button and chip variants, including states
5. `preview/components-cards.html` — book row, stat tiles, quote card
6. `preview/brand-assets.html` — generated app icon / wordmark and usage notes
7. `preview/applied-ui.html` — links into the applied UI kit and the preserved source reference

## Package Contents

```
DESIGN.md                        Full design-system specification
README.md                        This file
SKILL.md                         Agent-facing usage instructions
colors_and_type.css              Reusable color + typography tokens
reading-journal-style-preview.html   Preserved source evidence (original artifact)
context/
  source-context.md              Handoff notes from the source project
  provenance.md                  What was preserved verbatim vs. newly generated, and why
assets/
  app-icon.svg                   Generated app icon (token-derived; no source icon existed)
  wordmark.svg                   Generated Fraunces wordmark lockup
preview/                         7 focused review cards (see Preview Manifest above)
ui_kits/app/                     Applied interface kit — real app screens on these tokens
  index.html                     Library (home) screen
  stats.html                     Statistik screen
  planner.html                   Planer screen
  add-book.html                  "Buch hinzufügen" bottom sheet
  app.css / app.js               Shared shell styles and theme-persistence script
  README.md                      How to reuse the app kit
```

## Provenance at a Glance

Everything in `colors_and_type.css`, and every hex value, font stack, radius, and shadow in `DESIGN.md`, is copied verbatim from `reading-journal-style-preview.html`. No color or font was invented. The only newly generated assets are `assets/app-icon.svg` and `assets/wordmark.svg` (no logo/icon file existed in the source project) and the four `ui_kits/app/` screens, which apply the documented tokens/components to plausible in-product surfaces implied by the source footer note ("Bibliothek", "Statistik", "Planer"). See `context/provenance.md` for the full breakdown.
