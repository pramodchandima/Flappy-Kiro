# Project Structure

```
AWS/
├── app/                  # Deployable game — all runtime files live here
│   ├── assets/
│   │   ├── ghosty.png    # Player sprite
│   │   ├── jump.wav      # Flap sound effect
│   │   └── game_over.wav # Collision sound effect
│   ├── index.html        # Entry point; defines canvas, overlay, HUD, and loads game.js
│   ├── game.js           # All game logic (single IIFE): state, physics, rendering, input
│   └── style.css         # All visual styling: layout, overlay, HUD, responsive rules
├── img/
│   └── example-ui.png    # Reference screenshot (docs only, not used at runtime)
├── README.md
└── LICENCE.md
```

## Conventions
- **`app/`** is the web root. File references in HTML/JS/CSS use relative paths from there (e.g. `./assets/ghosty.png`).
- New game assets (sprites, audio) belong in `app/assets/`.
- `game.js` is intentionally a single self-contained file. Keep all game logic there unless a deliberate refactor is agreed upon.
- `index.html` should stay minimal — structure and DOM hooks only, no inline scripts or styles.
- `style.css` owns all visual presentation; avoid inline styles.
