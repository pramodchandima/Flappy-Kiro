# Flappy Kiro — Requirements

## Overview

Create a retro endless-scroller browser game named **Flappy Kiro** in the `app` folder. The player guides the supplied Ghosty character through an endlessly scrolling, hand-drawn sky course inspired by `img/example-ui.png`.

## User stories

- As a player, I want to start the game with a clear action so I can understand how to play immediately.
- As a player, I want to flap with Space, mouse click, or touch so the game works on keyboard and mobile devices.
- As a player, I want the character to fall naturally and move upward when I flap so the game feels responsive and arcade-like.
- As a player, I want alternating green pipe obstacles and readable gaps so I can navigate the course.
- As a player, I want my score to increase when I pass obstacles so my progress is obvious.
- As a returning player, I want my high score saved locally so my best run persists between visits.
- As a player, I want jump and game-over feedback sounds so important actions feel satisfying.
- As a player, I want a clear game-over screen with a restart action so I can quickly try again.

## Acceptance criteria

1. `app/index.html` loads the game without external dependencies and references the supplied assets using relative paths.
2. The game renders in a responsive canvas with the visual style of the reference: pale blue sketch-like scene, bright green pipe obstacles, rounded white floating shapes, and a dark score footer.
3. A start screen displays the title “Flappy Kiro” and an instruction to press Space, click, or tap.
4. Space, pointer click, and touch each apply an upward flap; controls do not trigger browser scrolling while playing.
5. Gravity continuously pulls the player downward, and the run ends when the player hits a pipe or the playfield boundary.
6. Obstacles scroll from right to left forever and are generated with a traversable gap.
7. Passing a pipe pair increments the score exactly once.
8. The current score and saved high score are visible during play and use `localStorage` for persistence.
9. `assets/jump.wav` plays on flap and `assets/game_over.wav` plays once when a run ends, subject to normal browser audio rules.
10. The game-over screen shows the final score, high score, and a restart prompt; restarting resets the run without reloading the page.
11. The layout remains usable on narrow screens and high-DPI displays.

