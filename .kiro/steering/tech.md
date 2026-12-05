# Tech Stack

## Core Technologies
- **HTML5 Canvas** — game rendering via the 2D context API
- **Vanilla JavaScript (ES2020+)** — no frameworks, no bundler, no npm
- **CSS3** — layout and UI styling; uses CSS custom properties and `clamp()` for responsiveness
- **Web Audio API** — sound effects via `<Audio>` elements

## Fonts & Assets
- Google Fonts: `Fredoka` (loaded via `@import` in CSS)
- Sprites: `app/assets/ghosty.png`
- Sounds: `app/assets/jump.wav`, `app/assets/game_over.wav`

## Build & Tooling
There is **no build system**. The project is plain static files — open `app/index.html` directly in a browser or serve the `app/` folder with any static file server.

```bash
# Quick local server (Python)
python -m http.server 8080 --directory app

# Quick local server (Node)
npx serve app
```

## Browser Storage
`localStorage` key `flappyKiroHigh` stores the high score as a string.

## Code Style
- All game logic lives inside a single IIFE in `game.js`
- Terse, single-line variable declarations are intentional — keep the compact style when editing
- No external dependencies should be added
