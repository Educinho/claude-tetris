# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no build, no tests, no linter. README and UI text are in Spanish.

## Run

- `open index.html`, or serve statically: `python3 -m http.server 8000` → http://localhost:8000

## Architecture

Three files: `index.html` (canvas `#board` 300x600, `#next-canvas` 120x120, HUD spans, `#overlay`), `style.css`, `game.js` (all logic, loaded as classic script, `'use strict'`).

`game.js` uses module-level mutable globals (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `animId`...) reset by `init()` (also the restart button handler).

- Board: `ROWS x COLS` 2D array; 0 = empty, 1–7 = piece type index. The same index selects the shape in `PIECES` and the color in `COLORS` (index 0 is `null` in both).
- Pieces: `{type, shape, x, y}`; rotation via `rotateCW` on the matrix, with horizontal kicks `[0,-1,1,-2,2]` in `tryRotate`.
- Flow: `requestAnimationFrame` `loop` accumulates `dropAccum` and gravity-drops at `dropInterval`. `lockPiece` → `merge` → `clearLines` (updates lines/score/level/`dropInterval`) → `spawn` (promotes `next`; calls `endGame` if spawn collides).
- Input: single `keydown` listener (arrows, X, Space, P). Soft drop +1/cell, hard drop +2/cell; line score `LINE_SCORES[n] * level`; level = lines/10 + 1.
- Pause/game over cancel the rAF loop (`cancelAnimationFrame`) and show `#overlay`; resuming restarts `loop`.
