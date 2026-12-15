# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no package.json, no build, no lint, no tests. README and UI text are in Spanish.

## Gotchas

- `game.js` grabs DOM elements by id at load (`board`, `next-canvas`, `score`, `lines`, `level`, `overlay`, `overlay-title`, `overlay-score`, `restart-btn`). Renaming ids in `index.html` breaks it.
- Changing `COLS`/`ROWS`/`BLOCK` requires updating canvas `width`/`height` in `index.html` (`COLS*BLOCK` × `ROWS*BLOCK`). Next-piece canvas is a fixed 120×120 (4×4 cells of 30px).
