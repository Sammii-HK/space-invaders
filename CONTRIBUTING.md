# Contributing to Space Invaders

Thanks for helping. Bug reports, fixes and small focused improvements are all welcome.

## Reporting a problem

[Open an issue](https://github.com/Sammii-HK/space-invaders/issues). For a bug, say what you did, what you expected, what happened, and which browser you used. The [known issues](README.md#known-issues) section of the README lists problems that are already understood.

## Set up

There is no build step and no dependencies. You need a browser and any static file server.

```bash
git clone https://github.com/Sammii-HK/space-invaders.git
cd space-invaders
python3 -m http.server 8765
```

Then open <http://localhost:8765>. For a pull request, fork the repository first and clone your fork.

## Before you open a pull request

There is no automated test suite, so play the game and check your change by hand:

- Start a game, move, fire, lose a life and reach both game over and the win screen.
- Check the browser console for errors.
- Keep each pull request to one change, and say why it is needed.
- Write interface text and documentation in UK English.
- If a change alters what the README media shows, update the files in `docs/media/`.

## Where things live

| File | What |
|------|------|
| `index.html` | Page shell: the stats panel, the empty grid and the start button |
| `app.js` | All game logic |
| `style.css` | Layout, colours and sprite positions |
| `images/sprite-sheet.png` | The sprites used by the CSS |
| `sounds/` | The `.wav` sound effects |

## Licence

By contributing you agree that your contribution is released under the [MIT licence](LICENSE).
