# Reading Journal — Applied UI Kit

Four working screens that apply the Reading Journal design system tokens and components to the product's real in-app modules. Open `index.html` first — it links to the other three.

## Structure

```
index.html                    Library (home) screen — composes the components/ files below via React
components/TopBar.jsx         Eyebrow + Fraunces page title + single trailing theme-toggle icon button
components/StatusChips.jsx    Lesestatus filter chip row (Lese ich / Gelesen / Wunschliste / Abgebrochen)
components/StatTile.jsx       One stat card (value + label) — used 3x for the Seiten/Minuten/Serie strip
components/BookRow.jsx        Cover + title + author + progress bar for one library entry
components/TabBar.jsx         Bottom tab bar (Bibliothek / Statistik / Planer)
stats.html              Statistik screen (static HTML — no book-list state to manage)
planner.html            Planer screen (static HTML)
add-book.html           "Buch hinzufügen" bottom sheet (static HTML + vanilla-JS validation)
app.css                 Shared layout shell: phone frame, top bar, tab bar, sheet, cards, buttons, chips
app.js                  Shared dark-mode persistence (localStorage) used by all four screens
README.md               This file
```

`index.html` is the one screen backed by real filtering state (which status chip is active), so it is the entry point built as a composed React interface: it loads React 18.3.1, ReactDOM 18.3.1, and Babel Standalone 7.29.0 from unpkg, loads each file above from `components/` as a `type="text/babel"` script, and mounts `<App />` into `#root` via `ReactDOM.createRoot(...).render(<App />)`. The other three screens are static HTML/CSS because they have no comparable local state to manage; all four bind to the same `../../colors_and_type.css` tokens and reuse the same class names (`.card`, `.chip`, `.book-row`, `.stat-tile`, `.tab-bar`, …) either through a component or written out directly.

## Usage

To reuse a component elsewhere: import/copy the relevant file from `components/` — each one is a small, self-contained function that reads only its own props and the shared token classes, and assigns itself to `window.ComponentName` so it can be composed by any `text/babel` entry script. To build a new screen: copy the `<head>` block and phone-frame markup from the closest existing screen (`index.html` for a stateful/list-style screen using components, `add-book.html` for a static sheet/form), then compose the shared card, button, chip, and progress-bar markup or components with new content. Do not introduce new colors, fonts, radii, or shadows — every value should trace back to `../../colors_and_type.css`.

## Design Notes

- All four screens bind to `../../colors_and_type.css` — the same token file documented in the root `DESIGN.md`. No color or font is redefined locally.
- The bottom tab bar (Bibliothek / Statistik / Planer) is real navigation between the three files; the "+" button and "Abbrechen"/close controls on `add-book.html` are real links back to `index.html`.
- Chip filtering on `index.html` is a real React state update (`useState` in the composition script) driving which `BookRow` components render; the status picker on `add-book.html` is vanilla JS, including inline validation on the required Titel field.
- Layout, colors, typography, and spacing all trace back to `DESIGN.md` — see `../../context/provenance.md` for what is source-verified versus newly composed for these applied screens.
