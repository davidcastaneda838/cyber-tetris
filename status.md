# Cyber Tetris — Status

> Single-file HTML Tetris with a cyberpunk neon theme.
> Repo: https://github.com/davidcastaneda838/cyber-tetris · Created: 2026-12-06 · Stack: HTML + CSS + JavaScript (single file, no build tools)

## How to run / verify

- Run: open `F:\Projects\cyber-tetris\index.html` in any modern browser (no build step, no server needed).

## Conventions & decisions

<!-- Stack, folder structure, naming rules, and WHY each decision was made. -->
<!-- New sessions must follow these, not re-litigate them. -->

- Stack: HTML + CSS + JavaScript in ONE file (`index.html`) — no build tools, no dependencies; opens directly in any browser. WHY: keeps the game maximally portable and the project beginner-friendly.
- Rendering: HTML5 `<canvas>`. WHY: fast, well-suited to a tile grid, and gives full pixel control for the later neon/glow theme.
- Board: 10 × 20 cells. WHY: the classic Tetris standard.
- Controls (keyboard only for MVP): ← → move, ↑ rotate, ↓ soft drop, Space hard drop, P pause. Touch controls are parked in the backlog.
- Workflow discipline: this project follows the `idea-to-ship` workflow — MVP (plain styling, playable core) FIRST, cyberpunk theme and polish AFTER the core is done. Scope goes into the backlog, never into the current step.
- Git: one commit per step, messages formatted `step N: description`
- Progress is tracked only in this file; every completed step gets checked off below

## Done

<!-- Format: - [x] step 1: <what> — <one-line note of what was actually done> -->

- [x] step 0: project scaffold — README, status.md, AGENTS.md, .gitignore, git init, GitHub repo created

## In progress

<!-- Exactly where the current/last session stopped, and what to do next. -->

- Step 7 not started. Next: score/level/speed-up + next-piece preview (HUD, gravity accelerates per level, preview panel); check: clear lines — score increases; over successive level-ups the fall speed is visibly faster; the preview panel always shows the next piece.

## Next up

<!-- The next ~10 bite-size steps as checkboxes. One step = few files + one commit. -->
<!-- EVERY step needs a `check:` line — the runnable command or exact manual action that proves it done. -->

- [x] step 1: game page scaffold — `index.html` created: 10×20 canvas board (300×600, 30px cells), black background, faint cell grid, styled border; verified in browser, no console errors
- [x] step 2: gravity + first tetromino — board model (occupied-cell grid), collision check, 500ms game tick, I-piece spawns at top and falls to the floor; verified by pixel-scanning the piece's column at spawn / mid-fall / floor, no console errors
- [x] step 3: all 7 tetrominoes — full set (I, O, T, S, Z, J, L) with random spawn + centered x, CW rotation with basic wall kicks (try 0/-1/+1); temporary click-to-rotate trigger until keyboard arrives; verified: random variety across 6 reloads, rotation correct, right-wall I rotates, true kick case (vertical T at x=8 → x=7), no console errors
- [x] step 4: keyboard controls — keydown handler (← → move with wall clamp, ↑ rotate, ↓ soft drop = 1 row, Space hard drop to floor, P pause with PAUSED overlay); pause freezes gravity AND input; temporary click-to-rotate removed; verified via dispatched keydowns in-browser (exact one-row soft drop, hard drop → y=18, wall clamp at x=0, frozen y over 1.5s paused, resumed after), no console errors; real-key manual pass left open in the app browser tab
- [x] step 5: collision + locking + stacking — lockPiece() writes the matrix into the board grid and spawns the next piece; locks on gravity tick when descent is blocked AND immediately on hard drop; drawStack() renders locked cells (dimmer gray); verified: T hard-dropped at cols 4-6 → exact cells rows 18-19, O hard-dropped same columns rests at rows 16-17 (8 unique filled cells, no overlap/overwrite), I forced at floor locked by tick alone; no console errors
  check: drop several pieces in the same columns — they stack on top of each other with no overlap
- [x] step 6: line clears — clearLines() keeps non-full rows in order, pads empty rows on top (handles multi-row clears); runs on every lock; verified: single clear (I fills row-19 gap cols 3-6 → row vanishes, marker row 17 → 18 exactly "1110000111"), double clear (O completes rows 18+19 → both vanish, board empty); no console errors
  check: fill one row completely — it vanishes and the rows above move down by one
- [ ] step 7: score, level, speed-up + next-piece preview — HUD shows score/level; gravity accelerates per level; next piece is previewed
  check: clear lines — score increases; over successive level-ups the fall speed is visibly faster; the preview panel always shows the next piece
- [ ] step 8: game over + restart — reaching the top ends the game; a restart control resets everything
  check: stack pieces to the top — a game-over state appears; restart clears the board and starts a fresh game
- [ ] step 9: MVP end-to-end verification — full manual playthrough of the finished core (plain styling)
  check: play one full game start → game over: movement, rotation, drops, line clears, score/level, game over, and restart all work without errors

## Backlog

<!-- Coarse phases. Do NOT fully detail these; only break down the next phase when "Next up" empties. -->

- Phase 2: Cyberpunk theme — neon palette, glow effects, grid backdrop, scanlines, styled HUD
- Phase 3: Juice — line-clear flash/particles, screen shake, lock/landing animations
- Phase 4: Sound — Web Audio chiptune SFX + music (moves on pause, volume control)
- Phase 5: Ship — high-score persistence (localStorage), final polish pass, changelog
- Parking lot (ideas, not committed): touch/on-screen controls for phones, ghost piece, hold piece, T-spin bonuses
