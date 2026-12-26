# Catan Companion — Dice & Scoreboard

A tablet-friendly, installable **Progressive Web App (PWA)** for tracking Catan dice rolls, distribution stats, and victory points. Runs offline after first load and keeps your tablet screen awake during game night.

## Features

- **Animated Virtual Dice Roller** — Pip-rendered 2d6 (plus Red Die + Event Die in Cities & Knights).
- **Physical Dice Quick-Log** — 2–12 keypad for logging physical rolls in one tap, with optional Event Die tracking.
- **Last 5 Rolls & Distribution Stats** — Compares actual roll frequency against expected 2d6 odds, highlights `7` (Robber), and tracks who rolled each number.
- **Full Victory Point Scoreboard** — Settlements, Cities (with one-tap Upgrade → City), VP Dev Cards (with **Hide Secret VP** mode and Private Edit modal), and optional Bonus/House Rule VP.
- **Counters & Auto-Award Trophies** — Tracks **Road Length** (`5+`), **Knights Played** (`3+`), and **Harbor Points** (`3+`), automatically transferring **Longest Road**, **Largest Army**, and **Harbormaster** following official Catan rules (must strictly beat current holder). Manual override dropdowns are always available.
- **Expansion & Scenario Modules**
  - **Base Game** (10 VP)
  - **Cities & Knights** (13 VP — Event Die, Barbarian Ship Track 0–7, Trade/Politics/Science Metropolises, Merchant, Defenders of Catan)
  - **Traders & Barbarians: Harbormaster** (+2 VP trophy)
  - **Fishermen of Catan: Old Boot** (increases the holder's target VP to win by `+1`, without subtracting VP)
- **Tablet-Ready PWA**
  - **Screen Wake Lock** (`Screen On` / `Auto Sleep` toggle, enabled by default, auto re-acquires when returning to the app).
  - **Installable** on iPadOS (Safari → Share → *Add to Home Screen*) and Android (Chrome → *Install app*).
  - **Offline support** via Service Worker (`sw.js`) and automatic `localStorage` persistence.
  - **Undo (`Ctrl`/`Cmd` + `Z`)** & **Activity Log**.

## Hosting on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. Open the HTTPS GitHub Pages URL on your tablet to enable Screen Wake Lock and install it as a PWA.

> **Note:** Both **Screen Wake Lock** and **PWA installation** require HTTPS (which GitHub Pages provides automatically) or `localhost`.
