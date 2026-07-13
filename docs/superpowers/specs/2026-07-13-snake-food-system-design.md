# Snake - Multiple Food System Design

## Overview

Add a tiered food system to the existing Snake game (single-file `snake.html`), giving
the player strategic choices during gameplay. The core snake mechanics remain unchanged.

## Food Types

| Food | Score | Effect | Spawn Rule | Visual |
|---|---|---|---|---|
| Red | +1 | None | Always 1 on the map | Red circle with glow (existing) |
| Gold | +3 | None, but relocates every 8 seconds | Always 1 on the map | Gold circle with a subtle star outline, pulsing brightness |
| Blue | +0 | Snake length halves (floor) | Spawns after every 5th Red eaten | Blue diamond / sharp rhombus |
| Purple | +2 | Next wall-pass granted (one use) | Spawns after every 3rd Red eaten | Purple circle with faint halo |

- The map always shows 1 Red + 0-2 special foods (Gold, Blue, Purple) at a time.
- Wall-pass: snake wraps to the opposite side on collision instead of dying; consumed on use.

## Visual Design

- Red: same rendering as current (filled red arc with shadow blur).
- Gold: golden fill, small star drawn at center, `shadowBlur` pulses slightly (simulated by
  alternating radius every other frame).
- Blue: deep-sky-blue fill, drawn as a diamond (rotated square via `ctx.rotate(45)`).
- Purple: `#ce93d8` fill, drawn as a circle with a faint outer halo (second arc with
  reduced alpha + larger radius).

**Wall-pass indicator on snake head:** head segment rendered with a purple outer glow /
border (second `roundRect` pass with `strokeStyle` purple) while the effect is active.

## HUD & Feedback

- **Floating score text:** on eating any food, a small piece of text (e.g. `+1`, `+3`,
  `+0`, `🛡️`) spawns at the food's cell center and drifts upward for ~600 ms, fading out.
  Rendered in a distinct queue that does not interfere with game state.
- **Wall-pass badge:** a small `🛡️` icon + text label shown below the score row, visible
  only when the player has an active wall-pass charge. Removed on use.
- **Gold-fruit warning:** in the last 2 seconds before Gold relocates, it blinks
  (alternating visible/hidden each tick) as a visual urgency cue.

## Directional Input Queue

Current input model stores only `nextDir`. To prevent dropped inputs during fast
consecutive key presses (especially relevant as speed increases), add a small queue
(FIFO, max depth 3). Each tick dequeue one direction if available instead of reading
a single cached value.

## Implementation Changes (snake.html)

All changes live inside the existing IIFE. No new files, no external dependencies.

### State additions

```js
const effects = {
  wallPassCount: 0,        // remaining wall-passes
  goldTimer: 0,            // ms since gold respawn
  foods: { red: {}, gold: {}, blue: {}, purple: {} },
  specialCooldowns: { blueSpawnCounter: 0, purpleSpawnCounter: 0 },
};
const floatingTexts = [];  // { text, x, y, alpha, vy }
const dirQueue = [];       // max 3 directions
```

### Functions to add / modify

- `spawnFoods()` — replaces `spawnFood()`; spawns Red unconditionally, then checks
  cooldown counters to decide if Blue / Purple should also exist; manages Gold
  relocation timer.
- `eatFood(type)` — applies score and effect, pushes floating text, increments
  spawn counters.
- `collideWall()` — new helper; if `wallPassCount > 0` consume one charge and wrap
  head to opposite side, otherwise call `endGame()`.
- `draw()` — add per-type food rendering; render floating texts with alpha decay;
  add wall-pass glow on head.
- `tick()` — integrate `dirQueue`, wall-pass check, food respawn timers.
- `resetGame()` — reset all new state fields.

### Modified drawing order

1. Grid lines
2. Foods (Gold may blink, then Red, Blue, Purple)
3. Snake body + head (head may have wall-pass glow)
4. Floating texts (on top of everything)

## Edge Cases

- **Mid-air eating:** if Blue/Purple spawn on the same frame the snake's body occupies
  all free cells, skip spawn that cycle (no crash).
- **Gold despawn:** if Gold relocates onto a cell already occupied (by snake or another
  food), re-roll.
- **Rapid wall-pass chaining:** eating a Purple while still having a charge sets count
  back to 1 (no stacking) — consistent with "one use at a time."
- **Blue with length 1:** halving 1 length yields 1 (floor), snake does not die.

## Non-Goals

- No difficulty selection, obstacles, score multiplier, or game-mode system.
- No network requests, analytics, or external assets.
- No changes to the high-score persistence (`localStorage` key `snake_best`).
