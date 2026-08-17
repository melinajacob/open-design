---
name: reading-journal-design-system
description: Warm "chocolate & parchment" design system for the Reading Journal book-tracking app (German UI, iOS/Android). Use when generating or editing any screen, component, or marketing surface for this product.
user-invocable: true
---

# Reading Journal Design System — Agent Skill

## What's inside

This package is a reusable design-system built from a single source artifact, `reading-journal-style-preview.html`. It bundles: `DESIGN.md` (the full specification), `colors_and_type.css` (tokens), `assets/` (a generated app icon and wordmark — no source logo existed), 7 focused `preview/` cards, and a working `ui_kits/app/` interface kit with real screens and components.

## Source context

Extracted from the Open Design project "Web Prototype" (`e3b06164-5e79-4405-87b4-02dded8e4ec4`). The only copied evidence file is `reading-journal-style-preview.html`, which documents live CSS custom properties and representative components from `reading-journal/src/index.css`. Project metadata records platform targets `mobile-ios` and `mobile-android`. See `context/provenance.md` for exactly what is source-verified versus newly generated based on that evidence.

## When to use this skill

Any time you are asked to design, build, or edit a screen, component, prototype, or marketing artifact for the "Reading Journal" product, or any project that says its design system is bound to this package.

## How to use

1. Read `DESIGN.md` in full before writing any markup. It is authoritative for color, type, spacing, layout, components, motion, and voice — do not invent values outside it.
2. Paste `colors_and_type.css` verbatim into the first `<style>` block of the new artifact. Do not rename tokens, add hex values, or introduce a second font stack.
3. Match component shapes to `ui_kits/app/*.html` when the task is an in-product screen, or to `preview/components-*.html` when the task is an isolated component demo.
4. Keep UI copy in German, sentence case, using the existing voice (`DESIGN.md` §8). Reuse the exact status vocabulary — **Lese ich / Gelesen / Wunschliste / Abgebrochen** — do not translate or rename these states.

## Design-system highlights

- **Colors**: warm parchment surfaces (`--paper`, `--card`) with chocolate-brown brand tones (`--brand`, `--brand-deep`) and a single caramel `--accent`; full light/dark token swap, never a filter/invert.
- **Typography**: Fraunces (display, short strings only) + Nunito Sans (body/UI) + JetBrains Mono (eyebrows/meta) — three roles, never mixed.
- **Spacing & radius**: 4px base scale; 14px default radius, 999px pills for buttons/chips, 20px reserved for sheets.
- **Shadows**: one resting elevation (`--shadow-sm`) for cards/buttons, one raised elevation (`--shadow`) reserved for sheets/overlays.
- **Layout**: single top action per bar, ≤3 bottom tab destinations, bottom-sheet pattern for creation flows.
- **Interaction**: hover shifts `filter: brightness()` or border-color only — text is never lightened for a hover state.

## Non-negotiable rules (see `DESIGN.md` §9 for the full list)

- Warm palette only — no purple gradients, no cool white/gray backgrounds.
- Fraunces is display-only (titles, stat values, short quotes) — never body copy.
- One active accent (`--accent`) per screen; `--gold`/`--green`/`--spicy` are status colors, not decoration.
- Bottom tab bar ≤ 3 destinations; top bar ≤ 1 trailing action.
- Dark mode is a full token swap via `html[data-theme='dark']`, not a filter/invert.

## Fastest path to a new screen

1. Copy the `<head>` font links and the `:root` / `html[data-theme='dark']` blocks from `colors_and_type.css`.
2. Start from the closest matching file in `ui_kits/app/` and swap content — the tab bar, top bar, card, button, and chip markup are already token-bound and ready to reuse.
3. Run through `DESIGN.md` §9 as a pre-delivery checklist before calling the work done.

## Reference files

- `DESIGN.md` — full specification
- `colors_and_type.css` — tokens
- `ui_kits/app/` — applied, working screens (Library, Statistik, Planer, "Buch hinzufügen" sheet)
- `preview/` — isolated component/token specimens for quick visual lookup
- `context/provenance.md` — what is source-verified vs. newly generated, so you know which parts are flexible
