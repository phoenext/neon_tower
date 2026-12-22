# Neon & Beyond ⚡  
**Vector Tower Defense**

A sleek, neon vector-style **tower defense** that runs entirely in the browser.  
Place towers on the grid, survive escalating waves, upgrade damage & fire rate independently, and push your best wave as far as you can.

**Zero build step** — open `index.html` or play on GitHub Pages.

---

## Features

- **6 tower types** with unique roles  
  Blaster · Sniper · Frost · Tesla · Mortar · Prism  
- **Independent upgrades** — damage and fire rate level up separately  
- **Multiple map layouts** — Grid Sprawl, Crossfire, Trident, Switchback, Spiral, Hourglass  
- **Rich enemy roster** — Grunts, Runners, Tanks, Wardens (bosses), Bulwarks, Menders, Splitters, Wraiths (air), Husks, Choristers  
- **Endless waves** with progressive unlocks  
- **Auto pilot** (`A`) for hands-off defence  
- **Pinch-to-zoom**, pan, and touch-friendly controls  
- **Hotkeys** — `1–6` quick-build, `Space` pause, towers stay selectable while paused  
- **Progress auto-saves** in the browser (best wave, unlocks, parked run)  
- Clean neon HUD, kill cards, and post-run stats  
- Fully playable on desktop and mobile

---

## How to Play

1. Open the game and start a run (or resume a parked one).
2. **Tap a tower** in the build bar, then **tap a free tile** to place it.
3. Survive the wave — enemies follow the path toward your core.
4. Earn gold from kills → place more towers or **upgrade** existing ones (damage / rate).
5. Reach higher waves to unlock stronger towers.
6. Press **A** for auto pilot, **Space** to pause, pinch to zoom.

Tip shown in-game:  
> Tap a tower, then a free tile · pinch to zoom · Space pauses · 1–6 hotkeys · A = auto pilot

---

## Towers

| Tower   | Role                                      | Notes                    |
|---------|-------------------------------------------|--------------------------|
| Blaster | Balanced kinetic                          | Starter, all-rounder     |
| Sniper  | Long range, armour piercing               | Anti-air                 |
| Frost   | Chilling pulse, slows                     | Crowd control            |
| Tesla   | Chain lightning, AoE                      | Anti-air                 |
| Mortar  | Arcing splash                             | Blind near-range         |
| Prism   | Lock-on beam that ramps up                | Anti-air, pierce         |

---

## Tech Stack

| Layer        | Choice                         |
|--------------|--------------------------------|
| Markup       | Single-file HTML5              |
| Rendering    | Canvas (vector / neon style)   |
| Logic        | Vanilla JavaScript             |
| Persistence  | `localStorage`                 |
| Audio        | In-browser (toggleable)        |

No frameworks, no npm, no backend.

---

## Getting Started

```bash
git clone https://github.com/phoenext/neon_tower.git
cd neon_tower

# Open in browser
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
