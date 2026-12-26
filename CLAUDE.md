# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**SCRAPLINE** — a polished single-file HTML5 Canvas RTS with a persistent-debris twist. The entire game
is `index.html` (~1,800 lines: `<style>` → DOM HUD → one `<script>`). No build, no modules, no
dependencies, no external requests (audio is synthesized via Web Audio; all art is Canvas vector). The
file is intentionally **content-only** (no `<!doctype>/<html>/<head>/<body>`) so it can also be published
as a Claude Artifact.

Design north star: a **rich, StarCraft-like strategy game** (army composition, tech, map control, macro
AI) — *not* an arcade/survival score-chase. See `HANDOFF.md` for current status, the roadmap, and what to
build next; `docs/PLAN.md` has the fuller productionization plan.

## Commands

No build step, test suite, or linter.
- **Run locally:** `python3 server.py` → http://localhost:4180 (or just open `index.html` in a browser).
  `server.py` is a tiny localhost-only static server that serves this folder via `__file__`.
- **Verify (Claude preview MCP):** `preview_start` (reads `.claude/launch.json`) → reload →
  `preview_console_logs level=error` (must be empty) → deterministic headless sims via `preview_eval`
  (`G=new Game(diff)`; loop `G.update(1/60)` N times; assert invariants / no throw / state transitions) →
  `preview_screenshot` desktop and `preview_resize` mobile. The preview viewport sometimes loads at 0–1 px;
  call `resize()` or `preview_resize` to a fixed size first. On macOS the sandboxed preview server cannot
  read files under `~/Desktop` (TCC) and `python3 -m http.server` fails there (blocked `os.getcwd()`); if
  this repo lives under a protected dir, copy `index.html` to a scratch dir and serve it with a
  `__file__`-based `server.py`, pointing `.claude/launch.json` there.

## Architecture (the single-file map)

- **`G` is the world.** One global `G` (a `Game`, created **only** by `startGame(cfg)` — the one and
  only `new Game` call site) owns every array (`units`, `buildings`, `projectiles`, `wreckage`, `debris`,
  `nodes`, `relays`, `selected`), the resources, the queues, fog, and `update(dt)` which steps the whole simulation.
  Entities: `Entity` → buildings (`CommandCenter`/`Silo`/`Turret`/`Foundry`) and units
  (`Harvester`/`Scavenger`, plus a `CombatUnit` base → `Tank`/`Raider`/`Artillery`), plus
  `Shell`/`Wreckage`/`Debris`.
- **N-team free-for-all.** `G.teams` = `['player','ai1',…]` (1 human + 1–3 AIs, set by `CFG.numAIs`);
  `G.aiTeams` is the rest, each with its own `AI` in `G.ais`. **Per-team state is keyed maps**, not scalar
  pairs: `G.res[t]`, `G.parts[t]`, `G.upg[t]`, `G.upgQueue[t]`. `G.enemiesOf(team)` returns **everyone not on
  `team`** (true FFA — AIs fight each other). Per-team colors via `TEAM_COL`/`TEAM_DARK` (player cyan, ai1
  red, ai2 orange, ai3 purple); `teamCol()`/`teamDark()` are table lookups. **Win = all rival CCs gone
  (`'player-win'`), lose = player CC gone (`'player-lose'`)** — `endGame(result)` branches on that token.
- **App state machine.** `appState ∈ {menu, settings, playing, paused, over}`; `setState()` writes
  `document.body.className`, and CSS uses it to show/hide the `#menu`/`#setup`/`#pause` overlays and the
  in-game HUD. The rAF `loop()` only runs `G.update` while `playing`; `G` is `null` on the menu/settings.
- **Match Setup screen + `CFG`.** The menu's "SET UP MATCH ▸" opens `#setup` (appState `settings`), a
  slider/toggle panel bound to a central **`CFG`** object (defaults in `CFG_DEFAULTS`, persisted to
  `localStorage` `scrapline.cfg`). `CFG` is the UI↔sim contract — game speed, starting scrap/parts,
  node richness/count, AI difficulty preset + count + aggression/economy overrides, supply-cap base, start
  army, fog on/off, base placement. `Game`, `AI`, `loop()` and `popCap()` all read it. Game speed is a `dt`
  multiplier in `loop()` (raw frame delta stays clamped at 0.04; camera uses the unscaled delta).
- **Two coordinate spaces + zoom.** World pixels vs screen pixels. `cam.z` is the zoom (screen px per world px;
  wheel / `+` / `-`, eased from `cam.zt` in `updateCam`), `VW/VH` is the visible world size — use those, never
  `W/H`, for anything in world space. Move the camera with `lookAt(x,y)`. `WORLD_W/H` are **`let`, sized per-match** in the
  `Game` ctor by team count (3400×2200 / 4200×2800 / 5000×3300 — kept tight so attacks arrive in ~30 s, not
  the old ~95 s on a 6000-wide map). `render()` scales by `cam.z` then translates by `-cam.x,-cam.y` (+shake); minimap, fog overlay,
  and DOM HUD are screen-space. `s2w()` converts mouse→world; handlers bail unless `appState==='playing'`.
  `layoutMap({numTeams,nodeCount,placementStyle,richness})` places CCs on an ellipse ring + nodes in whole rings
  (one or two per team, so no side is closer to a spare one — the node count is therefore rounded up).
- **Terrain.** `carveTerrain()` fills `grid.solid` from `CFG.terrain` (`canyon`/`fortress`/`ruins`/`open`/`random`).
  Styles are predicates in *folded* coordinates, so every team gets a mirrored copy of the same ground; it then
  removes 1-cell slots, guarantees a 2-cell lane to every base/node/relay and seals unreachable pockets. After
  editing `solid`, call `grid.seal()`. Terrain is **cover**: direct fire needs `grid.sight()`, artillery lobs over.
  `buildTerrainArt()` traces the outline once per match (Path2D).
- **Pathfinding & wrecks.** `Grid` (CELL=42) runs 8-dir A* (binary heap, typed arrays) + string-pulling. Two layers:
  `solid` (never passable) and `cnt` (reference-counted wreck hulls — `block`/`unblock` — passable at `WRECK_COST`).
  So a plugged lane causes a detour but **never a dead end**: armies shoot through (`hullAhead` → `hitWreck`, most
  salvage lost), workers squeeze past at 0.4× speed, scavengers clear for full value. Each `Wreckage` claims its own
  cell and slides sideways off occupied ones. Loose `Debris` is loot only and does **not** block. The
  scavenger's per-frame auto-repath is throttled (`repathCd`) with work-range hysteresis (`_working`) + a
  give-up timer to stop it spinning/sticking — don't "simplify" them away.
- **Attack-move combat feel.** `CombatUnit.update` **stops to fight** any target in range (`eng`) instead of
  drifting past — armies actually clash. Right-click enemy = focus it; right-click ground = attack-move, or a
  **retreat** if already engaged (`orderMove` → `breakOff`: keeps driving, fires at half rate); groups get their own
  slots from `formation()`; orders also work on the minimap. AI
  waves attack-move through defenders (not tunnel-vision the CC). Select a player CC + right-click = **rally**
  (`cc.rally`; `spawn()` sends new units there).
- **Active abilities (player, parts-fueled).** `ABILITIES` table + `G.abilityCd`/`G.effects`/`G.aiming`
  (mirrors the `placing` arm→click-target flow). **Barrage** (AoE strike, bonus vs buildings but 0.15× vs a CC, and
  `needsVision` — both exist because blind-barraging the CC used to win every match), **Repair Field**
  (instant heal in radius), **Recon Scan** (fog reveal via a `ping` effect read in `updateFog`). Hotkeys Q/W/E,
  HUD `#abilities` cluster with cooldown veil; `updateEffects(dt)` ticks timed effects. A key late-game parts sink.
- **Weapons.** One `Shell` class, four `kind`s: `rail` (tank, beam trail), `bolt` (raider), `pulse` (turret) home in;
  `lob` (artillery) flies to the *spot* its target stood on and draws an impact marker. Hits are swept (fast rounds).
- **Control groups & alerts.** Group membership is `u.grp` on the unit (`setGroup`/`pickGroup`); digits are read from
  `e.code` because Slovak/French layouts have no plain digits on that row — keep the digit branch *before* the zoom
  keys. `G.alert(kind,…)` = throttled banner + minimap ping + sound; Space → `jumpAlert()`. Battle sounds go through
  `Audio2.near(x,y)` (distance + fog attenuation).
- **Fog.** `fog` (FOG=42) is the logic grid, refreshed at 10 Hz via `reveal()`; `drawFog` draws an eased, blurred copy.
  Effects must check `inSight()` so they don't leak fights through explored fog.
- **Ending.** `endGame()` starts a `FINALE_T` slow-motion finale (`updateFinale`), then `showResult()` sets `over`.
  Results are `player-win` / `player-lose` / `draw` (all remaining CCs collapse in the same tick).
- **Combat roster & hard counters.** `CombatUnit` (shared acquire/aim/fire) → `Tank` (armored line),
  `Raider` (fast, light), `Artillery` (siege, `splash`). Counters come from `e.cls`
  (`light`/`armored`/`siege`/`building`) × an attacker `bonusVs` multiplier applied in `G.damage` → the
  triangle **Tank > Raider > Artillery > Tank**. Artillery **auto-sieges** after ~1 s idle (2× range &
  damage, swapped in from `baseRange`/`baseDmg`, deployed visual). **Mind the `instanceof` split:** tank
  *upgrades* (`applyAllUpg`/`buyUpgrade`) are Tank-only, but right-click attack orders, double-click-select,
  and the AI "army" use `instanceof CombatUnit`.
- **Upgrades affect Turrets too + are visible.** The range/armor/power research applies to Tanks (via
  `applyUpgDelta`) **and Turrets** — turret range/dmg derive live from `G.upg[team]` in `Turret.update`;
  armor bumps turret maxhp in `completeUpg` and at placement. Each upgrade **changes the draw**: range =
  longer barrel, power = thicker/brighter barrel, armor = extra plating + size.
- **Veterancy.** `Shell` carries its `owner`; `G.damage(e,dmg,team,bonusVs,attacker)` credits the killer,
  `G.promote()` ranks CombatUnits (2/5/9 kills → vet 1/2/3, +hp/+dmg; `baseDmg` bumped too so Artillery
  siege recompute keeps it). Veterans draw gold chevrons (`vetBadge`) + grow (`vscale`).
- **Buildings take time to build.** Structures placed via `placeStructureAt` start `built=false` at ~15% HP,
  ramp over 6–12 s (progress ring + countdown), are **attackable and inert until done** (`popCap`/`hasTech`
  ignore unbuilt; unbuilt turrets don't fire). The construction tick lives in the `update` building loop.
- **Tech tier & node economy.** A **Foundry** (built from the CC BUILD cluster) raises tech; `hasTech(team)`
  gates Artillery. Resource nodes hold one of 5 richness levels (`NODE_MAX`); the node draws a 5-crystal
  fullness gauge, left-click inspects it (`nd._show`), and `spawnNode()` drops a fresh node every 300 s (`G.nextNode`).
- **Two currencies + map control.** Scrap **and** spare parts. Costs live in shared tables
  `UNIT_COST/UNIT_TIME/UNIT_PARTS` + `STRUCT_COST/STRUCT_PARTS` — Artillery/Foundry cost **+40 parts**,
  Turret/Silo **+15**; parts gate the tech army. Parts are earned by scavengers clearing clutter
  (`clearClutter`). A capturable center **Relay** (`G.relays`, `updateRelays`) grants the uncontested holder
  a scrap+parts income trickle + vision — it's the decisive map-control objective. A **"scrapline collapse"**
  (`SUDDEN_T=420`) decays all CCs after 7 min so no match stalemates; the relay holder's CC decays at 0.4×.
- **Timed production differs by team.** Player builds/upgrades go through queues: `G.queue` (units, with
  per-type build times + the parts-fueled `G.boost` overclock) and `G.upgQueue.player` (tank-upgrade
  research, escalating cost via `upgCommitted`). **The AIs do NOT use the player queue** — each spawns
  instantly on its own cadence timer in `AI.update` (its upgrades queue via `upgQueue[aiTeam]`; it scores
  target CCs — weakest/closest/retaliate/anti-gang — and sometimes rushes the Relay). Difficulty is the
  `DIFF` table (easy/normal/hard) + `CFG` aggression/economy overrides, read by both `AI` and `Game`.
- **HUD is DOM, synced each frame** by `syncHUD()`/`syncProd()`. The Command-Center build/upgrade menu
  (`#smenu`) shows only while a player CC is selected.

## Gotchas (keep these guards)

- **No `ctx.filter`.** Safari doesn't implement it and ignores it silently (so `try/catch` never fires). `postFX()`
  gets its bright-pass from `multiply` and its blur from a mip chain; keep it that way.
- **Particles only age in `render()`-driven frames**, and `loop()` clamps the frame delta to `[0, 0.04]`. A test that
  steps `G.update()` in a tight loop will show every accumulated particle at once — that's the test, not a bug.

- **Accidental "restart mid-game" via focused overlay buttons (this bit twice).** Overlays hide with
  `opacity:0`, not `display:none`, so their buttons keep keyboard focus and a stray Space/Enter re-fires
  them. Defenses — keep ALL of them: Space/Enter are `preventDefault`ed in keydown; buttons are blurred on
  click/keydown/canvas-mousedown; and **`startGame`/restart/state transitions are gated on `appState`**
  (restart only from `over`, ~600 ms debounce; open setup only from `menu`; start only from `settings`).
  Every new `#setup` button blurs on click and is appState-gated — keep that.
- **Per-team state is keyed maps, not scalars.** It's `G.res[t]`/`G.parts[t]`/`G.upg[t]`/`G.upgQueue[t]`
  (keyed over `G.teams`), NOT the old `playerRes`/`aiRes`. `'player'` stays a team key so player-only paths
  (HUD, build queue, fog reveal, input/selection) keep working; fog is player-perspective only.
- **The CSP `<meta>` is head-only by design** — it hardens the served file but is ignored inside a
  published Artifact (the platform wraps content in `<body>`). Safe in both; don't "fix" it by moving it.
- **Content-only on purpose** — keep all CSS/JS inline; any external request would break both the Artifact
  CSP and the self-host CSP.
- **Balance & pacing are sim-tuned, not human-playtested.** A headless AI-vs-AI harness (attach an `AI` to
  the `'player'` slot, loop `G.update` to resolution) drove the current numbers (CC 520 HP, turret dmg 11,
  relay income 16/5, sudden-death then at 240 s; a **game-feel pass** then shrank the map + sped units ~30% +
  default speed 1.25 + attack-move so combat actually clashes). Outcome: no more permanent stalemates, 1v1
  resolves via real combat (~200 s), hard 1v1 ~104 s, difficulty gradient intact. Still tune *feel* with the
  user — the harness is symmetric AI-vs-AI, the worst case, not real human play. After the Dec 2026
  battlefield pass, 192 mirrored 1v1s on normal split 99/93 left/right, medians 201–229 s per terrain, 4 reached
  the collapse.

## Status & roadmap
`HANDOFF.md` is the living status doc: what's done and the pending roadmap. **Done:** the Match Setup screen
+ N-team FFA (#24), the 5-item gameplay-analysis pass (feel/veterancy, construction time, parts economy +
turret upgrades, FFA smarts + Relay), a sim-tested balance pass, #16–#19, and the Dec 2026 battlefield pass
(terrain, visuals, controls). Next: a human playtest, then the soft launch in `docs/RELEASE.md`.
