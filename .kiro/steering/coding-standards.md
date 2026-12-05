# Coding Standards

## JavaScript: Game Patterns

### Module Structure
All game logic lives in a single IIFE to avoid polluting the global scope. Keep this pattern — do not introduce ES modules, classes, or separate files unless explicitly agreed.

```js
// Correct — stays inside the existing IIFE
(() => {
  // all code here
})();
```

### State Object
Game state is held in a single `state` object. Add new state properties here rather than creating free-floating variables.

```js
// Correct
const state = { mode: 'ready', score: 0, player: {}, pipes: [], myNewThing: null };

// Avoid
let myNewThing = null; // top-level variable outside state
```

### Game Loop
The loop follows a strict **update → draw** order driven by `requestAnimationFrame`. Keep these responsibilities separated:
- `update(dt)` — mutates state only; no DOM or canvas calls
- `draw()` — reads state and renders; no state mutation

Delta time (`dt`) is capped at `0.035` seconds to prevent tunnelling on tab restore. Respect this cap for any new physics.

### Input Handling
Input handlers call a single action function (e.g. `flap()`); they do not contain logic themselves. Add new inputs the same way.

```js
// Correct
addEventListener('keydown', e => { if (e.code === 'Space') flap(); });

// Avoid
addEventListener('keydown', e => { state.player.vy = -430; jump.play(); }); // logic in handler
```

---

## Naming Conventions

| Thing | Convention | Example |
|---|---|---|
| Variables & functions | `camelCase` | `addPipe`, `gameOver`, `highEl` |
| Constants (fixed config) | `camelCase` (all are `const`) | `gap`, `margin` |
| DOM element references | noun + `El` suffix | `scoreEl`, `highEl`, `action` |
| Game entity objects | plain noun | `state.player`, `state.pipes` |
| CSS classes | `kebab-case` | `.game-frame`, `.overlay`, `.game-shell` |
| CSS IDs | `camelCase` | `#game`, `#score`, `#overlay` |
| Asset filenames | `snake_case` | `game_over.wav`, `ghosty.png` |

Avoid abbreviations except for well-established ones already in the codebase (`dt`, `vy`, `r`, `ctx`, `dpr`, `W`, `H`).

---

## CSS Conventions

- Use `clamp()` for font sizes and any value that must scale with viewport width.
- Avoid hardcoded pixel breakpoints except where already established (`max-width: 520px`).
- Keep all visual state (visibility, transitions) in CSS classes; toggle them with `classList.add/remove` in JS — do not set `element.style.*` directly.
- CSS custom properties (`--var`) are preferred over magic numbers for any value used in more than one rule.

---

## Performance Guidelines

### Rendering
- **Never allocate inside the render loop.** Avoid `new`, array/object literals, or string concatenation in `update()` or `draw()` per frame.
- Reuse the existing `ctx` transform set in `resize()`. Do not call `ctx.setTransform` inside the loop.
- Batch canvas state changes. Set `fillStyle`, `strokeStyle`, `globalAlpha`, etc. once per logical group, not once per entity.
- Call `ctx.save()`/`ctx.restore()` only when the transform genuinely needs isolating (e.g. rotating the player sprite). Every save/restore pair has overhead.

### DOM
- Cache DOM lookups at module load time (top of the IIFE). Never call `document.querySelector` inside the game loop.
- Minimise layout-triggering reads (`offsetWidth`, `getBoundingClientRect`) in the loop. The `resize` handler already caches `W`, `H`, and `scale` — use those.

### Audio
- Always reset `audio.currentTime = 0` before `play()` to allow rapid re-triggering without cloning the element.
- Wrap all `audio.play()` calls in `.catch(() => {})` to silently handle autoplay policy rejections.

### Physics & Collision
- Keep entity counts small and use early-exit loops. The current `for...of` pipe loop breaks on the first hit — maintain that pattern.
- Use radius-based (circular) collision for the player rather than AABB where it simplifies the check.

### Storage
- Only write to `localStorage` on game-over, never per frame.
- Read from `localStorage` once at startup and cache the result in `state`.
