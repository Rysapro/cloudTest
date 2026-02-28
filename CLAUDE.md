# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

This repository contains **Sonic Rush** — a Sonic-inspired HTML5 Canvas platformer game implemented as a single self-contained file: `sonic-rush/index.html`.

No build system, package manager, or external dependencies. Open the file directly in a browser to play.

## Architecture

Everything lives in `sonic-rush/index.html` with three sections:

- **`<style>`** — minimal CSS centering the canvas on a black background
- **`<canvas id="c">`** — 800×450 game surface
- **`<script>`** — all game logic (~700 lines of vanilla JS)

### Script structure (in order)

| Section | What it does |
|---|---|
| Constants | Physics values (`GRAV`, `JUMP_PWR`, `BOOST_SPD`, etc.) and level metadata |
| State globals | `state`, `score`, `lives`, `boostGauge`, `cameraX/Y`, `frameCount` |
| Player object `P` | Position, velocity, animation counters, rings, iframes |
| World arrays | `platforms`, `rings`, `enemies`, `springs`, `particles`, `ringSparks` |
| `generateLevel()` | Populates all world arrays from hard-coded data (call to reset the level) |
| `overlap()` | AABB collision helper used everywhere |
| `updatePlayer()` | Input → physics → collision → ring/enemy interaction → animation frames |
| `damagePlayer()` / `scatterRings()` / `loseLife()` | Damage chain |
| `updateEnemies()` | Patrol AI + gravity + platform collision |
| `updateScatteredRings()` | Physics for rings knocked loose by damage |
| `spawnParticles()` / `spawnRingSpark()` / `updateParticles()` | Particle system |
| `updateCamera()` | Smooth-follow camera with parallax offset values |
| `draw*` functions | One per visual layer: BG, platforms, rings, springs, enemies, player, particles, HUD, menu, stage-clear, game-over |
| `drawSonicBody()` | Central Sonic renderer — handles `'idle'`, `'run'`, `'spin'` modes with lean and leg animation |
| `resetGame()` | Resets all state and calls `generateLevel()` |
| `loop()` | `requestAnimationFrame` main loop — branches on `state` (`menu` | `playing` | `stageclear` | `gameover`) |

### Key mechanics

- **Boost gauge** fills (+5 per ring, +18 per enemy defeated); depleted at `BOOST_DRAIN` per frame while `Shift`/`Z` held. When active: speed cap raises from `MAX_SPEED` (9) to `BOOST_SPD` (16), jump power increases, afterimage trail renders, screen tints blue.
- **Damage flow**: hit → scatter rings → 120 iframe window; if 0 rings → `loseLife()`.
- **Camera**: exponential ease (`* 0.12`) toward player, clamped to level bounds.
- **Level end**: `LEVEL_END = 3900` — crossing it triggers `stageclear` state.
- All drawing uses `cameraX`/`cameraY` offsets; parallax layers multiply `cameraX` by fractional factors (0.25×, 0.4×, 0.65×).
