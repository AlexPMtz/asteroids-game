# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A clone of the classic arcade game **Asteroids**, built in a single vanilla JavaScript file (`game.js`) rendered to an HTML5 `<canvas>`. No build step, no bundler, no dependencies, no package.json.

## Running it

Open `index.html` directly in a browser, or serve it locally:

```bash
npx serve .
```

There is no test suite, linter, or build command — verify changes by opening `index.html` in a browser and playing the game.

## Architecture

Everything lives in `game.js` (~420 lines), structured as a classic game-loop:

- **Input**: `keys` / `justPressed` maps populated by `keydown`/`keyup` listeners; `pressed(code)` consumes a one-shot "just pressed" edge (used for shooting and restart) while `keys[code]` gives continuous state (used for rotation/thrust).
- **Entities** (each a class with `update(dt)` and `draw()`): `Bullet`, `Asteroid`, `Ship`, `Particle`. Asteroids have 3 sizes (`size` 1–3) driving radius/speed/points via the `RADII`/`SPEEDS`/`POINTS` arrays indexed by size; `Asteroid.split()` spawns two smaller asteroids when a larger one is destroyed.
- **Global mutable state**: `ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state` (`'playing' | 'dead' | 'gameover'`), `deadTimer` — reset via `initGame()`, advanced per-level via `nextLevel()`.
- **Game loop**: `requestAnimationFrame(loop)` computes `dt` (clamped to 50ms) and calls `update(dt)` then `draw()` each frame. `update()` branches entirely on `state`: `gameover` waits for Space to restart, `dead` runs a respawn timer, `playing` runs normal simulation (movement, bullet/asteroid collision via `dist()`, ship/asteroid collision, level-clear check).
- **World wrapping**: all positions use `wrap(v, max)` so the ship/asteroids/bullets wrap toroidally across the 800×600 canvas (`W`, `H`).
- **Rendering**: `draw()` clears the canvas then draws particles → asteroids → bullets → ship → HUD (score/level/lives), followed by a game-over overlay when applicable. Entities draw themselves in local space via `ctx.save()/translate()/rotate()/restore()`.

Code comments and in-game text (HUD, game-over message) are in Spanish; keep this consistent when editing.

## Notes

- There's no `README.md` build/lint tooling to mirror — the README's "Cómo correr" section is the only documented run method.
- A "shooting star" asteroid variant was removed from the game in a previous change; don't reintroduce it unless asked.
- Triple-shot power-up: `PowerUp` item dropped exactly once per level: `spawnAsteroids()` picks a random `powerUpDropAt` and the item drops when `levelKills` (asteroids destroyed by bullets) reaches it (`powerUpSpawned` resets each level). Picking it up sets `tripleTimer` (10s); `Ship.tryShoot()` fires 3 bullets in a fan while it's > 0.
