# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no build, no tests, no linter. UI text and README are in Spanish.

## Run

- `open index.html`, or serve locally (e.g. `python3 -m http.server`) and open in browser.

## Architecture

Three files: `index.html` (DOM + canvases `#board` 300x600, `#next-canvas` 120x120, `#overlay`), `style.css`, `game.js` (all logic, loaded as classic script, `'use strict'`).

`game.js` uses module-level mutable globals (`board`, `current`, `next`, `score`, `lines`, `level`, `dropInterval`, `animId`, ...) assigned in `init()`; functions read/mutate them directly.

- Board: `ROWS x COLS` 2D array; `0` = empty, `1..7` = piece type index into `COLORS`/`PIECES` (index 0 is `null`). Piece cells store their type index, so shape matrices double as color data.
- Loop: `requestAnimationFrame` `loop(ts)` accumulates `dropAccum` against `dropInterval` for gravity, then `draw()`. Pause/game over `cancelAnimationFrame(animId)`; unpause resets `lastTime` and restarts `loop`.
- Piece flow: `lockPiece()` = `merge()` → `clearLines()` → `spawn()`. `spawn()` promotes `next`, makes a new one, ends game if spawn collides.
- `clearLines()` owns scoring (`LINE_SCORES * level`), level (every 10 lines) and `dropInterval` (`max(100, 1000 - (level-1)*90)`). Soft/hard drop add points separately.
- Rotation: `rotateCW` + `tryRotate` wall kicks horizontal only (`[0,-1,1,-2,2]`).
- Input: single `keydown` listener (arrows, X, Space, P); calls `updateHUD()` after each key.
