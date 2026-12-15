# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JavaScript Tetris on HTML5 Canvas. There are no dependencies, no `package.json`, no build step, no test suite and no linter. The three source files are `index.html`, `style.css` and `game.js`, and `index.html` loads `game.js` as a classic `<script>` (not a module).

## Running

Open `index.html` directly (`start index.html` on Windows), or serve the folder statically (the README recommends this):

    python -m http.server 8000   # then http://localhost:8000
    npx serve .

To verify a change, load the page in a browser and play. There are no automated tests.

## Architecture (game.js)

- **Global mutable state:** a single `let` line declares the game state as module-level globals (`board, current, next, score, lines, level, paused, gameOver, lastTime, dropAccum, dropInterval, animId`). `init()` resets all of it, and it is also the restart-button handler.
- **Board model:** a `ROWS × COLS` matrix. Each cell is `0` (empty) or a piece type index from 1 to 7. That index is used three ways: it is the key into `PIECES`, the key into `COLORS`, and the value stored in the piece's shape matrix. A new piece type needs matching entries in both arrays, and `randomPiece()` hard-codes `* 7`.
- **Pieces:** `{ type, shape, x, y }`, where `shape` is a square matrix copied from `PIECES`. Rotation is `rotateCW` (transpose plus reverse), and `tryRotate` applies simple horizontal wall kicks `[0,-1,1,-2,2]`. This is not SRS.
- **Collision:** every move goes through `collide(shape, ox, oy)`. Cells with `y < 0` (above the board) are allowed.
- **Lock sequence:** `lockPiece()` runs `merge()`, then `clearLines()` (which updates lines, score, level and `dropInterval`, then the HUD), then `spawn()`. `spawn()` promotes `next` to `current` and calls `endGame()` if the new piece collides immediately.
- **Loop:** `loop(ts)` runs on `requestAnimationFrame`. It adds elapsed time to `dropAccum` and moves the piece down one row (or locks it) once `dropAccum >= dropInterval`, then redraws everything. Pause and game over stop it with `cancelAnimationFrame(animId)`, and `togglePause` restarts it by calling `loop` directly.
- **Rendering:** `draw()` redraws the whole board canvas every frame: grid, locked cells, the ghost piece (`ghostY()`, alpha 0.2), then the current piece. `drawNext()` draws the next-piece canvas, and only on spawn. Both go through `drawBlock(context, x, y, colorIndex, size, alpha)`.
- **Input:** a single `keydown` listener on `document` matches on `e.code` (ArrowLeft/Right/Up/Down, KeyX, Space, KeyP) and calls `updateHUD()` after every key.
- **Scoring:** `LINE_SCORES[cleared] * level`, plus 1 per soft-drop row and 2 per hard-drop row. The level rises every 10 lines, and `dropInterval = max(100, 1000 - (level-1)*90)`.

## Coupling to keep in sync

- `COLS`, `ROWS` and `BLOCK` in `game.js` must match the `width` and `height` of `<canvas id="board">` in `index.html` (300×600 by default).
- `drawNext()` assumes a 4×4 grid of 30px cells, which matches the 120×120 `#next-canvas`.
- `game.js` looks up DOM ids by name: `board`, `next-canvas`, `score`, `lines`, `level`, `overlay`, `overlay-title`, `overlay-score`, `restart-btn`. The overlay is shown and hidden by toggling the `hidden` class.

## Conventions

- User-facing text (UI labels, overlay messages, README) is in Spanish, and the HUD labels are uppercase English (SCORE, LINES, LEVEL, NEXT). Keep this mix.
- Keep the project dependency-free and free of a build step.
