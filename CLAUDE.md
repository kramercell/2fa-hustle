# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-file browser game (`index.html`) that trains numpad muscle memory. No build step, no dependencies — open the file directly in any browser.

## Architecture

Everything lives in `index.html` as three sections:

- **CSS** — custom properties drive the dark theme; all component styles are co-located in `<style>`
- **HTML** — three screen divs (`#s-menu`, `#s-game`, `#s-results`) toggled via the `show()` helper; only one has `class="active"` at a time
- **JS** — a single mutable `G` object holds all game state; replaced wholesale on each `start()` call

### Game modes

| Mode | End condition | Key mechanic |
|------|--------------|--------------|
| Practice | 50 keystrokes | Single random target, no timer |
| Sprint | Sequence of 30 complete | Pre-generated sequence, timed |
| Blitz | 30-second countdown | Random targets, max score |

### Key detection

Numpad keys are identified by `event.code` (e.g. `Numpad7`, `NumpadDecimal`). Regular number-row keys (`Digit0`–`Digit9`) trigger a toast warning instead of registering as input. This distinction is the core mechanic — the game only accepts genuine numpad input.

### State lifecycle

```
start(mode) → G = {...} → nextTarget() → onKey() loop → endGame()
```

`endGame(aborted=true)` skips results and returns to menu. `endGame()` (natural finish) shows the results screen and saves `savedMode` in closure for the "Play Again" button.

## Running

```
# Just open in browser — no server needed
start index.html
```

Or serve locally if needed:
```
npx serve .
python -m http.server
```
