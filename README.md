# Tower Defense

A 2D tower defense game in a single HTML file. Build towers, stop waves of
enemies from reaching the base, and clear all 3 levels.

![Level 1 — start](screenshots/l1.png)

## Run it

No build step, server, or dependencies are needed:

```sh
open index.html        # macOS
# or double-click index.html, or serve it locally:
python3 -m http.server 8000
```

Then open <http://localhost:8000> in any modern browser.

## How to play

You start each run with **$120** and **20 lives**. Pick a tower from the
**BUILD** panel, then click an open tile to build it. Enemies follow the dirt
path from the green gate(s) to the green base. If an enemy reaches the base
you lose lives — lose all 20 and the run ends.

- Clear all **5 waves** in a level to advance. Money and lives carry over
  to the next level; towers are cleared.
- Each cleared wave pays a bonus of **$20 + $5 × wave number**.
- Click a placed tower to see its stats, **promote** it (up to 3 times,
  tiers I → IV), or **sell** it for 60% of what you invested.
- Towers target the enemy furthest along the path within range.

## Controls

| Input | Action |
| --- | --- |
| Click a build card / keys `1`, `2`, `3` | Select Cannon / Frost / Sniper |
| Click an open tile | Build the selected tower |
| Click a placed tower | Show its stats, promote or sell |
| Right-click or `Esc` | Cancel selection / placement |
| `Speed` button | Cycle game speed 1x → 2x → 3x |
| `Start wave` button | Start the next wave |

## Towers

| Tower | Cost | Damage | Range | Fire rate | Notes |
| --- | --- | --- | --- | --- | --- |
| Cannon | $50 | 20 | 105 | 1.11/s | Balanced all-rounder |
| Frost | $60 | 6 | 95 | 1.00/s | Slows enemies 40% for 1.5s |
| Sniper | $90 | 80 | 220 | 0.50/s | Long range, big hits |

Promotion costs (I→II, II→III, III→IV):

| Tower | I→II | II→III | III→IV |
| --- | --- | --- | --- |
| Cannon | $45 | $65 | $90 |
| Frost | $50 | $70 | $95 |
| Sniper | $75 | $105 | $140 |

Each promotion increases damage, range, and fire rate; Frost also gains
+8% slow (capped at 65%).

## Enemies

| Enemy | HP (wave 1) | Speed | Reward | Lives lost |
| --- | --- | --- | --- | --- |
| Normal | 32 | 78 px/s | $5 | 1 |
| Fast | 22 | 128 px/s | $4 | 1 |
| Tank | 165 | 46 px/s | $12 | 3 |

HP scales up with each wave and each level.

## Levels

| Level | Gates | Layout |
| --- | --- | --- |
| 1 | 1 (west) | Simple serpentine: across the top, down, back, down, across to the base |
| 2 | 1 (west) | Longer switchback with tighter turns and more fast/tank enemies |
| 3 | 3 (west, north, south) | Three bent routes converge on a single eastbound trunk to the base |

The board is a 16×10 grid of 80px tiles (1280×800 canvas).

## Project structure

```
index.html     The entire game — HTML, CSS, and JavaScript (no dependencies)
screenshots/   Reference screens used to design the UI (l1.png, l2.png, l3.png)
```

## Implementation notes

- Vanilla HTML/CSS/JavaScript with Canvas 2D — no frameworks or build tools.
- Game data lives at the top of the script in `index.html`: `TOWERS`,
  `ENEMIES`, and `LEVELS` (waypoints + wave compositions as
  `[normal, fast, tank]` counts). Edit those tables to rebalance or add levels.
- Enemies move along precomputed waypoint polylines; towers use
  furthest-along-path targeting; projectiles are homing.
- The layout is responsive: the sidebar stacks below the board on narrow
  screens.
