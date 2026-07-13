# Multiple Food System Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add four food types with distinct effects to the Snake game, giving the player strategic choices during gameplay.

**Architecture:** All changes go into `snake.html` (~430 lines), the single file that contains the complete game. The IIFE-wrapped JavaScript adds new state (food types, effects, direction queue), a spawning system that manages cooldown-based special food appearance, eating mechanics that apply score/effect per food type, wall-pass collision wrap-around, and new rendering paths for each food type plus floating text feedback.

**Tech Stack:** Vanilla JS (ES2020+), HTML5 Canvas, CSS3, no dependencies.

## Global Constraints

- All changes must stay inside the existing IIFE in `snake.html`.
- No external dependencies, no build steps, no new files.
- Manual testing only: open `snake.html` in a browser after each change.
- 2-space indentation, `camelCase` naming.
- High score persists via `localStorage` key `snake_best` — do not change.
- Chinese-language game (existing text remains).

---

### Task 1: State, Direction Queue, and Reset

**Files:**
- Modify: `snake.html` (JS inside IIFE, after existing constant declarations)

**Interfaces:**
- Consumes: existing IIFE structure (`GRID_SIZE`, `CELL_SIZE`, `TICK_MS`)
- Produces: `FOOD_CONFIGS` constant, `effects` object, `floatingTexts` array, `dirQueue` array, direction queue integration in keydown handler and `tick()`, updated `resetGame()`

- [ ] **Step 1: Add FOOD_CONFIGS constant after existing constants (after the TICK_MS line)**

```js
const FOOD_CONFIGS = {
  red:    { score: 1,  color: '#ef5350', glow: '#ef5350', label: '+1'    },
  gold:   { score: 3,  color: '#ffd54f', glow: '#ffd54f', label: '+3'    },
  blue:   { score: 0,  color: '#4fc3f7', glow: null,      label: '+0'    },
  purple: { score: 2,  color: '#ce93d8', glow: '#ce93d8', label: '🛡️'  },
};
```

- [ ] **Step 2: Add new state variables after existing state declarations**

After `let gameOver = false;` and `let timer = null;`, add:

```js
let effects = {
  wallPassCount: 0,
  goldTimer: 0,         // ms since gold last relocated
  blueEatCounter: 0,    // reds eaten since last blue spawned
  purpleEatCounter: 0,  // reds eaten since last purple spawned
};
let floatingTexts = [];  // { text, x, y, alpha, vy }
let dirQueue = [];        // max 3 queued directions
```

- [ ] **Step 3: Clean up `nextDir` from state declarations**

Remove `let nextDir = 'right';` from the state section. This variable is replaced by `dirQueue`.

- [ ] **Step 4: Update `resetGame()` to initialize new state**

Inside `resetGame()`, after `score = 0;`, add:

```js
effects = { wallPassCount: 0, goldTimer: 0, blueEatCounter: 0, purpleEatCounter: 0 };
floatingTexts = [];
dirQueue = [];
document.getElementById('wallpass-badge').classList.remove('active');
```

Also remove `nextDir = 'right';` from `resetGame()`.

- [ ] **Step 5: Replace keydown handler with direction queue**

Replace the entire `document.addEventListener('keydown', ...)` block with:

```js
document.addEventListener('keydown', (e) => {
  if (!running) return;
  const k = e.key;
  let dir = null;
  switch (k) {
    case 'ArrowUp':    case 'w': case 'W': dir = 'up';    break;
    case 'ArrowDown':  case 's': case 'S': dir = 'down';  break;
    case 'ArrowLeft':  case 'a': case 'A': dir = 'left';  break;
    case 'ArrowRight': case 'd': case 'D': dir = 'right'; break;
  }
  if (!dir) return;
  e.preventDefault();
  const opposites = { up: 'down', down: 'up', left: 'right', right: 'left' };
  if (dirQueue.length === 0 && dir === opposites[direction]) return;
  if (dirQueue.length > 0 && dir === opposites[dirQueue[dirQueue.length - 1]]) return;
  if (dirQueue.length >= 3) dirQueue.shift();
  dirQueue.push(dir);
});
```

- [ ] **Step 6: Integrate direction queue at top of `tick()`**

Add at the very top of `tick()`, before any other logic:

```js
if (dirQueue.length > 0) {
  direction = dirQueue.shift();
}
```

Remove the old `direction = nextDir;` line if it exists elsewhere in `tick()`.

- [ ] **Step 7: Manual verification**

Open `snake.html` in a browser. Press arrow keys rapidly in different orders — verify the snake changes direction as expected and doesn't skip a turn or reverse into itself.

---

### Task 2: Multi-Food Spawning System

**Files:**
- Modify: `snake.html` (JS inside IIFE)

**Interfaces:**
- Consumes: `FOOD_CONFIGS`, `effects` counters, `snake` positions, `GRID_SIZE`
- Produces: `foods` object replacing `food`, `spawnFoods()` function replacing `spawnFood()`

- [ ] **Step 1: Replace `food` state with `foods` object**

Change the state declaration from:
```js
let food = null;
```
to:
```js
let foods = { red: null, gold: null, blue: null, purple: null };
```

- [ ] **Step 2: Replace `spawnFood()` with `spawnFoods()`**

Remove the old `spawnFood()` function entirely. Add this new function in its place:

```js
function spawnFoods() {
  const occupied = new Set(snake.map(c => `${c.x},${c.y}`));
  for (const key of Object.keys(foods)) {
    if (foods[key]) occupied.add(`${foods[key].x},${foods[key].y}`);
  }

  function randomFree() {
    const free = [];
    for (let y = 0; y < GRID_SIZE; y++) {
      for (let x = 0; x < GRID_SIZE; x++) {
        if (!occupied.has(`${x},${y}`)) free.push({x, y});
      }
    }
    if (free.length === 0) return null;
    const idx = Math.floor(Math.random() * free.length);
    const cell = free[idx];
    occupied.add(`${cell.x},${cell.y}`);
    return cell;
  }

  if (!foods.red) foods.red = randomFree();
  if (!foods.gold) foods.gold = randomFree();

  if (effects.blueEatCounter >= 5 && !foods.blue) {
    foods.blue = randomFree();
    effects.blueEatCounter = 0;
  }
  if (effects.purpleEatCounter >= 3 && !foods.purple) {
    foods.purple = randomFree();
    effects.purpleEatCounter = 0;
  }
}
```

- [ ] **Step 3: Add Gold timer logic in `tick()`**

After the direction queue processing at the top of `tick()`, add:

```js
effects.goldTimer += TICK_MS;
if (effects.goldTimer >= 8000 && foods.gold) {
  foods.gold = null;
  effects.goldTimer = 0;
}
```

- [ ] **Step 4: Call `spawnFoods()` at end of `tick()`**

After the draw call area, add a call if the game is still running:

```js
spawnFoods();
```

(See Task 3 for where the eating detection fits in `tick()` — `spawnFoods()` should run after eating logic clears any eaten food.)

- [ ] **Step 5: Update `resetGame()` food initialization**

Replace `food = spawnFood();` with:

```js
foods = { red: null, gold: null, blue: null, purple: null };
effects.blueEatCounter = 0;
effects.purpleEatCounter = 0;
effects.goldTimer = 0;
spawnFoods();
```

- [ ] **Step 6: Manual verification**

Open `snake.html` in a browser. Let the snake eat several red foods — verify Blue appears after ~5 reds, Purple after ~3 reds. Verify Gold stays on the map and relocates after ~8 seconds. Verify no food overlaps the snake body.

---

### Task 3: Eating Mechanics & Wall-Pass Collision

**Files:**
- Modify: `snake.html` (JS inside IIFE)

**Interfaces:**
- Consumes: `eatenType` from Task 2 detection, `effects`, `snake`, `score`
- Produces: `eatFood(type)` function, wall-pass collision in `tick()`

- [ ] **Step 1: Add `eatFood(type)` function**

Add this function after `spawnFoods()`:

```js
function eatFood(type) {
  const config = FOOD_CONFIGS[type];
  score += config.score;
  scoreEl.textContent = score;

  if (score > best) {
    best = score;
    bestEl.textContent = best;
    localStorage.setItem('snake_best', String(best));
  }

  if (type === 'blue') {
    const half = Math.max(1, Math.floor(snake.length / 2));
    snake.splice(half);
  } else if (type === 'purple') {
    effects.wallPassCount = 1;
    document.getElementById('wallpass-badge').classList.add('active');
  }

  floatingTexts.push({
    text: config.label,
    x: foods[type].x * CELL_SIZE + CELL_SIZE / 2,
    y: foods[type].y * CELL_SIZE,
    alpha: 1,
    vy: -1.5,
  });

  if (type === 'red') {
    effects.blueEatCounter++;
    effects.purpleEatCounter++;
  }

  foods[type] = null;
}
```

- [ ] **Step 2: Update `tick()` eating detection logic**

In `tick()`, after computing `nh` and before the wall collision check, add eating detection:

```js
let eatenType = null;
for (const type of ['red', 'gold', 'blue', 'purple']) {
  if (foods[type] && nh.x === foods[type].x && nh.y === foods[type].y) {
    eatenType = type;
    break;
  }
}
```

Then replace the `willEat` / `else` block with:

```js
if (eatenType) {
  eatFood(eatenType);
} else {
  snake.pop();
}
```

Remove the old `willEat` variable and the old score/`spawnFood` logic.

- [ ] **Step 3: Replace wall collision check in `tick()`**

Replace the existing wall-collision if-block with:

```js
if (nh.x < 0 || nh.x >= GRID_SIZE || nh.y < 0 || nh.y >= GRID_SIZE) {
  if (effects.wallPassCount > 0) {
    effects.wallPassCount--;
    if (effects.wallPassCount === 0) {
      document.getElementById('wallpass-badge').classList.remove('active');
    }
    if (nh.x < 0) nh.x = GRID_SIZE - 1;
    else if (nh.x >= GRID_SIZE) nh.x = 0;
    else if (nh.y < 0) nh.y = GRID_SIZE - 1;
    else if (nh.y >= GRID_SIZE) nh.y = 0;
  } else {
    endGame();
    return;
  }
}
```

- [ ] **Step 4: Manual verification**

Open `snake.html` in a browser. Eat a purple fruit, then deliberately steer into a wall — verify the snake wraps to the opposite side. Eat a blue fruit with a medium-length snake and verify the length is halved. Verify normal wall collision still causes game over.

---

### Task 4: Visual Rendering — Food, Floating Text, and HUD

**Files:**
- Modify: `snake.html` (CSS + HTML + JS)

- [ ] **Step 1: Add wall-pass badge HTML**

Inside the `.score-box` div, after the `#best-score` span and its label, add:

```html
<span class="badge-wallpass" id="wallpass-badge">🛡️ 穿墙</span>
```

- [ ] **Step 2: Add CSS for the badge**

Add before the `@media` rule:

```css
.badge-wallpass {
  display: none;
  font-size: 13px;
  color: #ce93d8;
  background: rgba(206, 147, 216, 0.12);
  padding: 2px 8px;
  border-radius: 6px;
  font-weight: 500;
  letter-spacing: 0.3px;
}
.badge-wallpass.active {
  display: inline-block;
}
```

- [ ] **Step 3: Replace food rendering in `draw()`**

Replace the entire food-drawing block (where `food` was checked) with multi-food rendering:

```js
// Food rendering
for (const [type, f] of Object.entries(foods)) {
  if (!f) continue;

  if (type === 'gold' && effects.goldTimer >= 6000) {
    const blink = Math.floor(effects.goldTimer / TICK_MS) % 2 === 0;
    if (blink) continue;
  }

  const cfg = FOOD_CONFIGS[type];
  const cx = f.x * CELL_SIZE + CELL_SIZE / 2;
  const cy = f.y * CELL_SIZE + CELL_SIZE / 2;

  if (cfg.glow) {
    ctx.shadowColor = cfg.glow;
    ctx.shadowBlur = type === 'gold' ? 8 + Math.sin(Date.now() / 300) * 3 : 10;
  } else {
    ctx.shadowBlur = 0;
  }

  if (type === 'blue') {
    ctx.fillStyle = cfg.color;
    ctx.beginPath();
    const s = CELL_SIZE / 2 - 4;
    ctx.moveTo(cx, cy - s);
    ctx.lineTo(cx + s, cy);
    ctx.lineTo(cx, cy + s);
    ctx.lineTo(cx - s, cy);
    ctx.closePath();
    ctx.fill();
  } else if (type === 'gold') {
    ctx.fillStyle = cfg.color;
    ctx.beginPath();
    ctx.arc(cx, cy, CELL_SIZE / 2 - 3, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = '#fff8e1';
    ctx.font = '11px sans-serif';
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText('★', cx, cy + 1);
  } else if (type === 'purple') {
    ctx.fillStyle = 'rgba(206, 147, 216, 0.25)';
    ctx.beginPath();
    ctx.arc(cx, cy, CELL_SIZE / 2 - 1, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = cfg.color;
    ctx.beginPath();
    ctx.arc(cx, cy, CELL_SIZE / 2 - 4, 0, Math.PI * 2);
    ctx.fill();
  } else {
    ctx.fillStyle = cfg.color;
    ctx.beginPath();
    ctx.arc(cx, cy, CELL_SIZE / 2 - 3, 0, Math.PI * 2);
    ctx.fill();
  }
  ctx.shadowBlur = 0;
}
```

- [ ] **Step 4: Add floating text rendering in `draw()`**

After the snake body + eyes drawing in `draw()`, add:

```js
// Floating texts
for (let i = floatingTexts.length - 1; i >= 0; i--) {
  const ft = floatingTexts[i];
  ctx.globalAlpha = ft.alpha;
  ctx.fillStyle = '#fff';
  ctx.font = 'bold 14px sans-serif';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.fillText(ft.text, ft.x, ft.y);

  ft.y += ft.vy;
  ft.alpha -= 0.02;
  if (ft.alpha <= 0) floatingTexts.splice(i, 1);
}
ctx.globalAlpha = 1;
```

- [ ] **Step 5: Add wall-pass indicator on snake head in `draw()`**

Inside the snake body loop, after the eyes drawing code and its closing brace, add:

```js
if (i === 0 && effects.wallPassCount > 0) {
  ctx.strokeStyle = '#ce93d8';
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.roundRect(x + pad - 1, y + pad - 1, CELL_SIZE - pad * 2 + 2, CELL_SIZE - pad * 2 + 2, 6);
  ctx.stroke();
}
```

- [ ] **Step 6: Manual verification**

Open `snake.html` in a browser. Verify each food type has distinct visuals. Eat each type and verify the floating text appears. When wall-pass is active, verify the purple border on the snake head and the badge in the HUD. Watch gold blink before relocating.

---

### Task 5: Chinese Text Fix & Final Polish

**Files:**
- Modify: `snake.html` (HTML body)

- [ ] **Step 1: Fix HTML title and header**

Replace `<title>璐悆铔?/title>` with `<title>贪吃蛇</title>`.
Replace `<h1>馃悕 璐悆铔?/h1>` with `<h1>🐍 贪吃蛇</h1>`.

- [ ] **Step 2: Fix overlay Chinese text**

Replace the overlay inner text: `娓告垙缁撴潫` → `游戏结束`, and the button text `鍐嶆潵涓€灞€` → `再来一局`.

- [ ] **Step 3: Fix footer Chinese text**

Replace the footer hint area — set inner text to proper Chinese.

- [ ] **Step 4: Fix footer restart button text**

Replace `閲嶆柊寮€濮?` with `重新开始`.

- [ ] **Step 5: Fix overlay score format**

In `endGame()`, change `overlayScore.textContent = ` to use proper Chinese: `得分: ${score}`.

- [ ] **Step 6: Final full manual test**

Open `snake.html` and play through the full experience. Verify all four food types, effects, wall-pass, floating text, game-over overlay, restart, direction queue, and touch input all work correctly.
