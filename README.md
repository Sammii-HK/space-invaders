# Space Invaders

A browser recreation of the 1978 arcade classic, written in plain JavaScript with no frameworks, no build step and no dependencies. Move, fire, survive the waves.

![MIT licence](https://img.shields.io/badge/licence-MIT-blue)
![Vanilla JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

![Gameplay: a wave of invaders is shot down in level 1](docs/media/hero.gif)

This was a first JavaScript project, built in seven days as the first project of a software engineering course. It is small enough to read in one sitting, which makes it a friendly codebase to learn from or to extend.

## Features

- A 15 by 15 grid of `div` elements, built entirely from JavaScript at load time.
- A wave of 42 invaders that step down, right, down, left across the grid, with a two-frame walk animation.
- Invaders fire back: every half second a random surviving invader drops a bullet.
- Six lives, a score (10 points per invader), an elapsed-time counter and a level counter, all shown beside the grid.
- A win screen with a "Next Level" button and a game over screen with "Play Again".
- Sound effects for firing, kills, hits, the four-note invader march, winning and losing.
- Sprites are positioned from a single sprite sheet with CSS, and a short green flash plays when the page loads and when a round ends.

## Screens

| Start | Playing | Level won |
|-------|---------|-----------|
| ![Start screen with a Start Game button](docs/media/menu.png) | ![Mid-wave with half the invaders cleared](docs/media/gameplay.png) | ![Win screen showing YOU WIN and a Next Level button](docs/media/win.png) |

| Next level | Game over |
|------------|-----------|
| ![Level 2 with a fresh wave and lives reset to 6](docs/media/level-2.png) | ![Game over screen with a Play Again button](docs/media/game-over.png) |

The game over sequence, from the invaders landing to the screen flash:

![Invaders reach the bottom row and the game over screen appears](docs/media/game-over.gif)

## Quick start

There is nothing to install. Serve the folder with any static file server:

```bash
git clone https://github.com/Sammii-HK/space-invaders.git
cd space-invaders
python3 -m http.server 8765
```

Then open <http://localhost:8765> and click **Start Game**.

The page loads the Press Start 2P font from Google Fonts, so you need a network connection to see the arcade typeface. Without it the text falls back to a system font and the game still works.

## Controls

| Key | Action |
|-----|--------|
| Left arrow | Move left |
| Right arrow | Move right |
| Up arrow or space | Fire |
| Mouse click | Start Game, Next Level, Play Again |

Controls are keyboard only; there is no touch support.

## How to play

1. Click **Start Game**.
2. Shoot all 42 invaders before they reach the bottom row.
3. Dodge or survive their fire. You have six lives, and a hit costs one.
4. Clear the wave to win the level, then click **Next Level**. Score, time and lives reset to start values for each level.
5. If you run out of lives, or the invaders reach the bottom row, it is game over. **Play Again** starts again from level 1.

There is no final level: the aim is to survive as many waves as you can.

## How it works

The whole game lives in `app.js`. A few details worth knowing:

- **The grid.** `makeGrid()` appends `width * width` (15 by 15) `div`s to `.gameGrid` and stores them in a `squares` array. Everything on screen is a CSS class toggled on one of those squares: `alien1`, `player`, `fire`, `pop` (a kill flash) and `lifeLost`.
- **Entities are indices.** The invaders are an array of square indices, `aliens`. Moving them means adding an offset to each index: `-1` for left, `1` for right, `width` for down.
- **Movement pattern.** `alienMoveInterval()` runs every 750 ms and walks through the `moves` array (`[-1, width, 1, width]`). A matching sound from `sounds/fastinvader1-4.wav` plays on each step, and a `data-step` attribute alternates the sprite between its two frames.
- **Player bullets.** Pressing fire starts a `setInterval` for that bullet which moves it up one row every 10 ms and checks the square it enters for an `alien1` class. There is no cooldown or bullet limit.
- **Invader bullets.** A second interval, every 500 ms, picks a random surviving invader and drops a bullet down one row every 100 ms. If it reaches the square holding the `player` class, you lose a life and see an explosion sprite for half a second.
- **Win and lose.** The round is won when the `aliens` array is empty, and lost when the last invader's index passes the bottom row or lives reach 0.
- **Rendering.** `style.css` cuts every sprite out of `images/sprite-sheet.png` with `background-position`, so there are no individual image files to load.

### Project structure

```
index.html            page shell: stats panel, empty grid, start button
app.js                all game logic
style.css             layout, colours and sprite positions
images/
  sprite-sheet.png    sprites used by the game
  favicon/            favicon sizes
sounds/               nine .wav sound effects
docs/media/           README screenshots and GIFs
```

## Tech notes

- Plain HTML, CSS and ES6 JavaScript. No bundler, no framework, no `package.json`.
- Timing uses `setInterval`: one each for the clock, the invaders, invader fire, and every bullet in flight.
- Audio uses `new Audio()` with the files in `sounds/`. Browsers block audio until the first user interaction, which the Start button click provides.
- Key handling uses `keyCode` (37, 38, 39, 32).
- Tested by playing it in headless Chrome; the game logged no JavaScript errors apart from the 404 noted below.

## Known issues

These are real behaviours I found while running the game for this README. They are listed rather than fixed.

- **Intervals leak between levels.** After a win, the invader movement interval is never cleared (the `clearInterval` calls target a global variable, but the interval id is held in a local `const`). The march sound keeps playing on the win screen, and each new level adds another movement interval. In my runs the invaders stepped about twice as often on level 2 as on level 1, so the game does get harder level by level, but by accident rather than by design.
- **A win can turn into a loss.** Because that leftover interval keeps checking lives, an invader bullet already in flight when you win can hit you. If that takes you to 0 lives, the screen switches from "YOU WIN!" to "GAME OVER" and the next start goes back to level 1.
- **Missing favicon.** `index.html` links `/favicon-96x96.png` and `/favicon-16x16.png` with absolute paths that do not exist, so the browser logs a 404. The working icon is `images/favicon/favicon-32x32.png`.
- **Flashing.** On load and at the end of a round the screen flashes bright green about five times in one second, which may be uncomfortable for people sensitive to flashing.
- **Fixed layout.** The grid is a fixed 500 by 500 pixels and the controls are keyboard only, so it is not usable on phones.
- **Leftover code.** `style.css` defines `alien2` and `alien3` sprite classes that nothing uses, `images/full-sprite-sheet.png` and `images/invader-emoji.jpg` are not referenced, and `app.js` still has commented-out high score code and `console.log` calls.

## Roadmap

Ideas carried over from the original project notes:

- A leaderboard using `localStorage`.
- Different alien types, worth different points.
- A UFO that crosses the screen at random intervals.
- Barricades, to get closer to the arcade original.
- Keeping score and time across levels.
- Fixing the interval leaks above and making difficulty an explicit setting per level.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to run the game locally and what to check before opening a pull request.

## Licence

The source code is released under the [MIT licence](LICENSE), copyright 2026 Sammii Kellow.
