# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the game

No build step required. Open `index.html` directly in a browser, or serve it locally:

```bash
npx serve .
# visit http://localhost:3000
```

## Architecture

This is a vanilla JavaScript Asteroids clone — no framework, no bundler, no dependencies. All game logic lives in a single file (`game.js`), loaded by `index.html` which provides an 800×600 canvas.

**`game.js` structure (top to bottom):**

- **Input** — `keys` and `justPressed` maps updated by `keydown`/`keyup` listeners; `pressed(code)` consumes a one-frame edge event.
- **Utils** — `wrap` (toroidal boundary), `dist`, `rand`, `randInt`.
- **Classes** — `Bullet`, `Asteroid`, `Ship`, `Particle`. Each has `update(dt)` and `draw()` methods; objects mark themselves `dead = true` when they should be removed.
- **Game state** — module-level variables: `ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state` (`'playing' | 'dead' | 'gameover'`), `deadTimer`.
- **`update(dt)`** — central game loop tick: state machine dispatch, input → shoot, physics updates, bullet/asteroid collision (with splits and score), ship/asteroid collision, level-clear check.
- **`draw()`** — clears canvas, draws all entities, HUD (score, level, life icons), and game-over overlay.
- **Main loop** — `requestAnimationFrame` loop capped at 50 ms max delta to prevent large jumps on tab re-focus.

**Key constants in `game.js`:**

| Symbol | Location | Meaning |
|---|---|---|
| `W`, `H` | top | Canvas dimensions (800 × 600) |
| `RADII[1..3]` | Asteroid | Collision radii by size |
| `SPEEDS[1..3]` | Asteroid | Base speed by size |
| `POINTS[1..3]` | Asteroid | Score awarded by size (100/50/20) |
| `ROT`, `THRUST`, `DRAG` | Ship.update | Ship physics constants |

**Collision model:** circle vs circle using `dist()`. Ship collision uses `a.radius * 0.82` for a slightly forgiving hitbox. Invincibility timer on ship respawn prevents instant re-death.

**Asteroid splitting:** `Asteroid.split()` spawns two size−1 asteroids at the same position. Size 1 asteroids return `[]` (no further split).
