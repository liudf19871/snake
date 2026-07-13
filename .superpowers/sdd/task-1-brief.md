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

