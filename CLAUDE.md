# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Tetris in vanilla JavaScript with HTML5 Canvas. No dependencies, no `package.json`, no bundler or transpiler; keep it that way unless asked otherwise. The README, UI strings and code comments are in Spanish (the HUD labels `SCORE`/`LINES`/`LEVEL`/`NEXT`/`CONTROLS` are in English).

## Commands

There is no build step, linter or test suite. To run the game, open `index.html` directly or serve the folder:

```powershell
start index.html              # open in the default browser
python -m http.server 8000    # or: npx serve .
```

Verify changes by playing in the browser. `node --check game.js` gives a syntax check only.

## Architecture

`game.js` holds all the logic as top-level functions sharing module-level state (`board`, `current`, `next`, `score`, `dropInterval`, `animId`, etc.). It is loaded as a classic script at the end of `<body>`, grabs DOM elements by ID at load time, and calls `init()` immediately. `init()` is also the restart handler, so any new state must be reset there.

**Color index encoding:** a piece type (1–7) is used as the index into both `PIECES` and `COLORS`, as the non-zero value inside each shape matrix, and as the value stored in `board` cells (`0` = empty). Adding or reordering pieces means updating `PIECES`, `COLORS` and the hardcoded `7` in `randomPiece()` together.

**Piece lifecycle:** `spawn()` promotes `next` to `current` → movement and rotation are validated through `collide()` → `lockPiece()` runs `merge()`, `clearLines()`, `spawn()`. A collision on spawn triggers `endGame()`.

**Two entry points mutate state:** the `requestAnimationFrame` `loop()` (gravity) and the `keydown` listener (input). Both can reach `lockPiece()` and therefore `endGame()`, and pause/game over are implemented by cancelling `animId`. When changing this flow, check both paths: `loop()` schedules its next frame unconditionally at its end, even if `endGame()` ran earlier in the same call.

**HUD updates are manual:** changing `score`, `lines` or `level` requires `updateHUD()` for it to appear. The `#overlay` element is shared by the pause and game-over states and toggled with the `hidden` class.

**Canvas sizes are duplicated:** `#board` in `index.html` must equal `COLS × BLOCK` by `ROWS × BLOCK`. `#next-canvas` (120×120) assumes a 4×4 grid of 30px cells, set by `NB` in `drawNext()`.
