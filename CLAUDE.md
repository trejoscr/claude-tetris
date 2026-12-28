# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no `package.json`, no build, no lint, no tests. The README and UI text are in Spanish.

## Running

Open `index.html` directly, or serve statically (e.g. `python -m http.server 8000`) and visit `http://localhost:8000`.

## Architecture

Three files: `index.html` (DOM + two canvases), `style.css`, and `game.js` (all logic, one global script, `'use strict'`, no modules).

Things that span the code and are easy to miss:

- **Piece/color encoding**: `PIECES[type]` and `COLORS[type]` share indices 1–7; the cell value inside a shape matrix *is* its type index, so the board stores the color index directly (0 = empty). Adding or reordering a piece means updating both arrays (`randomPiece` uses `PIECES.length`). Exception: the nut (`NUT = 8`, a 3×3 ring) uses cell values 8–15, one per ring position, so `drawBlock` can cut its round hole even after line clears; it must stay the last piece, and `tryRotate` skips it.
- **Global mutable state**: `board, current, next, score, lines, level, paused, gameOver, lastTime, dropAccum, dropInterval, animId` are module-level `let`s, reset in `init()`. The restart button calls `init()`.
- **Game loop**: `loop(ts)` (requestAnimationFrame) accumulates `dropAccum` and gravity-drops or calls `lockPiece()` (`merge` → `clearLines` → `spawn`). `spawn()` triggers `endGame()` if the new piece collides immediately. Pause/game-over work by `cancelAnimationFrame(animId)`; unpausing restarts `loop` manually with a fresh `lastTime`.
- **Rotation**: `rotateCW` + horizontal-only kicks `[0,-1,1,-2,2]` in `tryRotate` (no vertical kicks, no SRS).
- **Canvas size is coupled to constants**: `index.html` hardcodes `#board` as 300×600 (`COLS*BLOCK` × `ROWS*BLOCK`) and `#next-canvas` as 120×120 (4 cells × 30px `NB` in `drawNext`). Changing `COLS`/`ROWS`/`BLOCK` requires editing the HTML too.
- **Scoring/speed**: `LINE_SCORES[cleared] * level`; soft drop +1/row, hard drop +2/row; level = `floor(lines/10)+1`; `dropInterval = max(100, 1000 - (level-1)*90)`.
