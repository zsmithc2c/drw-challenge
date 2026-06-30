# Code2College × DRW Challenge

A browser based **Chessboard API Trainer** built for the Code2College × DRW STEM Case Competition.

Players steer a piece around an 8×8 board to collect coins and reach an exit. The twist is pedagogical: you start with **no information** and only a movement command. As you turn on more "API" commands (nearest coin, what is at a square, counts, and so on), you learn to design an interface, reason under uncertainty, and optimize a query/decide/move loop.

It is a single self contained `index.html` file with no build step and no dependencies.

## Play

Open `index.html` in any modern browser, or visit the hosted version (see Deploy below).

### Goal

Collect coins, then reach an exit. Touching an exit anywhere along a move ends the game immediately.

### Commands

| Command | What it does |
| --- | --- |
| `Move <direction> <n>` | Move 1 to 7 steps along a rank, file, or diagonal |
| `What is at <coord>?` | Reveal the contents of one square (for example `D6`) |
| `Nearest coin` / `Nearest exit` | Report the closest coin or exit by Chebyshev (queen) distance |
| `Nearest coin/exit in <direction>` | Report the first coin or exit along a single ray |
| `How many coins/exits remain?` | Return a count |
| `Undo` | Reverse the last move |

Directions: `up`, `down`, `left`, `right`, `ne`, `nw`, `se`, `sw`. Coordinates use chess style, A to H across and 1 to 8 up, with the player starting at `A1`.

### Scoring

* +20 points per coin collected
* -1 point per command issued
* Undo costs 3 points total (1 command plus a 2 point penalty)

The learning objective is to maximize score, which means collecting coins while issuing as few commands as possible.

## Teaching flow

1. **Start with no API.** Every query command is off by default. Play a round with movement only so students feel the cost of acting blind.
2. **Enable commands one at a time** using the toggles in the left panel, and watch how each new piece of information changes the optimal strategy.
3. **Discuss the tradeoffs.** Every query costs a point, so more information is not always worth it.

### Instructor controls

* **Reveal / Hide Board** shows or hides all coins and exits for demonstration.
* **Seed** makes a board reproducible. Enter the same seed to regenerate the same layout.
* **Coins** and **Exits** set how many of each are placed.

## Develop

There is nothing to install. Edit `index.html` and refresh the browser.

Built in self tests cover the direction based "nearest" logic. They run in the console only and are off by default. Append `?test` to the URL to run them:

```
index.html?test
```

A passing run logs `Dev tests passed` to the browser console.

## Deploy

This repo is ready for GitHub Pages. Once Pages is enabled for the `main` branch, the game is served at the repository's Pages URL, with `index.html` as the entry point.

## Credits

Code2College × DRW STEM Case Competition.
