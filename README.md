# SCRAPLINE ⚡

A neon, top-down **real-time strategy** game where *every wreck reshapes the battlefield*. It's a single
self-contained HTML file — no build, no dependencies, no backend.

> Destroy the enemy Command Center. Scavenge the debris of battle for **scrap + spare parts**, repair your
> army, tech up, and out-maneuver the AI.

## Play

- **Locally:** `python3 server.py`, then open **http://localhost:4180** — or just open `index.html` in any
  modern browser.
- Everything (art, audio, logic) is inline in `index.html`; the audio is synthesized with Web Audio and all
  graphics are Canvas vector.

## Features

- **Procedural battlefields** — canyons, fortresses and ruins with cover and chokepoints, mirrored so every side
  gets the same ground (or play on open ground).
- **Fog of war** over a large scrolling world, with a **minimap** and a zoomable camera.
- **Persistent-debris economy** — destroyed units leave wrecks that **plug lanes**: blast them apart, go around, or
  send scavengers to clear them for **scrap + spare parts**. Scavengers repair units *and* buildings.
- **Counter-based roster** — **Tank ▸ Raider ▸ Artillery ▸ Tank**; Artillery has a **siege mode** (deploy
  for 2× range & damage).
- **Tech & economy** — a **Foundry** unlocks Artillery; **Silos** raise your unit cap; resource nodes have
  **5 richness levels** (click to inspect remaining) and a fresh node appears **every 5 minutes**.
- **Timed production** with a spare-parts **overclock**, plus a **tank-upgrade research** queue (range /
  armor / firepower).
- **Turrets** for base defense, three **difficulty** levels, pause, and an end-of-match stats screen.

## Controls

- **Drag** to box-select · **double-click** selects all combat units · **right-click** to move / attack /
  clear debris / repair.
- **Arrows** / screen-edge / minimap to scroll · **wheel** or **+ −** to zoom · **Esc** cancel · **P** pause.
- **Ctrl/Alt + 1–9** makes a control group, **Shift + 1–9** adds to it, **1–9** selects it (twice to look) ·
  **Space** jumps to the last alert.
- Abilities: **Q** Barrage · **W** Repair Field · **E** Recon Scan.
- Build units: **H** Harvester · **T** Tank · **R** Raider · **A** Artillery · **S** Scavenger · **B** overclock.
- Select your **Command Center** to build **Turret (X) / Silo (C) / Foundry (F)** and research upgrades
  (**U / I / O**); right-click sets its rally point.

## Repo layout

| File | Purpose |
|---|---|
| `index.html` | The entire game (single file). |
| `server.py` | Tiny localhost static server (port 4180). |
| `CLAUDE.md` | Architecture, gotchas, and dev/verify workflow (for working on it with Claude Code). |
| `HANDOFF.md` | Current status + roadmap — what to build next. |
| `docs/PLAN.md` | The productionization plan. |

Built with [Claude Code](https://claude.com/claude-code).
