# A Horrorbound Heart — Orbital Grimoire

A personal tracking dashboard framed as a character sheet — Hexvyn, the Hollow God, keeping a station among the stars while learning what it means to be mortal.

Single-file HTML/CSS/JS. No build step, no dependencies, no backend. Open it in a browser, or install it as a PWA on your phone.

## What it tracks

- **Sheet** — XP/Level, Vitals (a daily energy check-in), Ability Scores, the Madness meter (art logged as creation vs. destruction), and the Development Scale meter (professional growth)
- **Today** — a Sun–Sat weekly schedule, tap to check off; resets automatically at the start of each new week
- **Grimoire** — an editable Spellbook (small rituals for writing, movement, meditation, and more) plus a freeform journal ("Quick Spill of Ink")
- **Studies** — movie reviews (skull ratings) and a book ledger rated by vibe tags instead of stars
- **Vault** — detailed logs for writing, art, meditation, workouts, coding sessions, and domain-tagged professional wins (which feed the Development Scale), plus stress readings, campaign goals, and backup/restore

## Setup

1. Clone or download this repo.
2. Keep `index.html`, `manifest.json`, `icons/`, and `sw.js` together in the same folder — the manifest and service worker are what make "install to home screen" and offline use work.
3. Open `index.html` directly in a browser, or host the folder (GitHub Pages works well) and install it as a PWA from your phone.

No `npm install`, no build tools — it's a single static file.

## Data & privacy

Everything lives in the browser's `localStorage`, under the key `hh-grimoire-v1`. Nothing is ever sent anywhere. That also means:

- Data is per-browser, per-device — it won't sync between your phone and laptop unless you back up and restore by hand.
- Clearing browser data wipes it. **Back up regularly** with the "Back up data" button in the Vault tab — it hands you everything as plain text to paste somewhere safe.

## Customizing it

The code is meant to be hand-edited. Colors, fonts, the weekly schedule, spells, goals, the XP formula, the professional-development domains — every part of it has a numbered `HOW TO` comment sitting right above the relevant code, explaining exactly what to change and how. Search the file for `HOW TO` to find all of them.

## Stack

Plain HTML, CSS (custom properties for theming), and vanilla JavaScript. No frameworks, no build pipeline.
