# Cyber Tetris — Status

> Single-file HTML Tetris with a cyberpunk neon theme.
> Repo: https://github.com/davidcastaneda838/cyber-tetris · Created: 2026-12-06 · Stack: HTML + CSS + JavaScript (single file, no build tools)

## How to run / verify

- Run: open `F:\Projects\cyber-tetris\index.html` in any modern browser (no build step, no server needed).

## Conventions & decisions

<!-- Stack, folder structure, naming rules, and WHY each decision was made. -->
<!-- New sessions must follow these, not re-litigate these. -->

- Stack: HTML + CSS + JavaScript in ONE file (`index.html`) — no build tools, no dependencies; opens directly in any browser. WHY: keeps the game maximally portable and the project beginner-friendly.
- Rendering: HTML5 `<canvas>`. WHY: fast, well-suited to a tile grid, and gives full pixel control for the later neon/glow theme.
- Board: 10 × 20 cells. WHY: the classic Tetris standard.
- Controls (keyboard only for MVP): ← → move, ↑ rotate, ↓ soft drop, Space hard drop, P pause, R restart. Touch controls are parked in the backlog.
- Workflow discipline: this project follows the `idea-to-ship` workflow — MVP (plain styling, playable core) FIRST, cyberpunk theme and polish AFTER the core is done. Scope goes into the backlog, never into the current step.
- Git: one commit per step, messages formatted `step N: description`
- Progress is tracked only in this file; a step gets checked off ONLY when it is built, agent-verified, AND approved by the user (review gate, AGENTS.md rule 3) — added 2026-12-06 after steps 4-6 were checked off without user review.

## Done

<!-- Format: - [x] step 1: <what> — <one-line note of what was actually done> -->

- [x] step 0: project scaffold — README, status.md, AGENTS.md, .gitignore, git init, GitHub repo created
- [x] step 1: game page scaffold — `index.html` created: 10×20 canvas board (300×600, 30px cells), black background, faint cell grid, styled border; verified in browser, no console errors
- [x] step 2: gravity + first tetromino — board model (occupied-cell grid), collision check, 500ms game tick, I-piece spawns at top and falls to the floor; verified by pixel-scanning the piece's column at spawn / mid-fall / floor, no console errors
- [x] step 3: all 7 tetrominoes — full set (I, O, T, S, Z, J, L) with random spawn + centered x, CW rotation with basic wall kicks (try 0/-1/+1); temporary click-to-rotate trigger until keyboard arrives; verified: random variety across 6 reloads, rotation correct, right-wall I rotates, true kick case (vertical T at x=8 → x=7), no console errors
- [x] step 4: keyboard controls — keydown handler (← → move with wall clamp, ↑ rotate, ↓ soft drop = 1 row, Space hard drop, P pause with PAUSED overlay that freezes gravity AND input); temporary click-to-rotate removed; agent-verified via dispatched keydowns in-browser + approved by user review 2026-12-06
- [x] step 5: collision + locking + stacking — lockPiece() writes the matrix into the board grid and spawns the next piece; locks on gravity tick when descent is blocked AND immediately on hard drop; drawStack() renders locked cells (dimmer gray); agent-verified (exact stack cells, no overlap) + approved by user review 2026-12-06
- [x] step 6: line clears — clearLines() keeps non-full rows in order, pads empty rows on top (handles multi-row clears); runs on every lock; agent-verified (single clear with shift-down, double clear) + approved by user review 2026-12-06
- [x] step 7: score, level, speed-up + next-piece preview — HUD panel (SCORE/LEVEL/LINES) + 4×4 NEXT preview canvas; scoring 100/300/500/800 × level (triggering line scores at old level, standard); level = 1 + floor(lines/10); gravity 500ms × 0.85^(level-1), floor 80ms, via self-scheduling timeout; agent-verified (score math incl. double clear, level-up boundary, 261ms ticks at level 5 → 5 rows/1.5s vs 3 at level 1, preview queue rotation) + 2 layout bugs fixed + approved by user review 2026-12-06
- [x] step 8: game over + restart — gameOver set when a freshly spawned piece immediately collides after a lock; ticks + input freeze (except R; P ignored); GAME OVER overlay with "press R to restart"; restart() wipes board and resets score/lines/level/speed/piece queue; agent-verified (forced top-out, frozen input+gravity, full restart state, input live again) + approved by user review 2026-12-06
- [x] step 9: MVP end-to-end verification — user played a full game start → game over in the browser: movement, rotation, drops, stacking, line clears, score/level/speed, preview, pause, game over + restart all confirmed working; passed 2026-12-06. MVP (plain-styling playable core) COMPLETE.

## In progress

<!-- Exactly where the current/last session stopped, and what to do next. -->

- Step 14: theme end-to-end verification — the USER plays one full game on the themed build (fresh game loaded in their browser tab) and approves the complete look: neon chips, glow, backdrop, electrons, scanlines (backdrop only), typography, overlays — plus the full game loop. Passed = Phase 2 complete; then Phase 3 (juice) gets broken down into "Next up".

## Next up

<!-- The next ~10 bite-size steps as checkboxes. One step = few files + one commit. -->
<!-- EVERY step needs a `check:` line — the runnable command or exact manual action that proves it done. -->

- [x] step 10: piece colors + glossy circuit chips — per-piece neon palette (COLORS map); board cells store the piece name so locked cells keep their color; drawBlock() renders every cell as a glossy PCB component: colored base, per-piece printed circuit motif (PRINTS map: I bus traces, O CPU die + pads, T branch, S/Z curves, J/L hooks with pads), strong gloss + specular hot-spot, shaded bottom, component outline; stack dimmed 0.8; falling/stack/preview all share the treatment; agent-verified (pixel-exact colors ×7, per-motif ink landmarks, motif distinctness, gloss delta, dimmed stack) + approved by user review 2026-12-06
- [x] step 11: neon glow — every block casts a neon glow in its own color (shadowBlur under the base fill) + bright rim along the top edge; finished chips pre-rendered once into cached offscreen sprites (SPRITE_PAD margin) and stamped with drawImage, so glow costs ~0 ms/frame instead of live blur on 200+ cells; falling/stack(dimmed)/preview all glow; agent-verified (halo pixels above/left/preview/dimmed-stack, base+motif unchanged, render ≈0 ms) + approved by user review 2026-12-06
- [x] step 12: themed backdrop + animated circuit — dark blue-violet radial gradient (brightened after user feedback), CRT scanline overlay, neon cyan board frame + restyled HUD/preview panels; PLUS user-requested animated circuit backdrop: pre-rendered PCB trace layer (manhattan routing, vias, end pads) with glowing palette-colored electron pulses + trails on an independent rAF loop (auto-suspends when tab hidden); density tuned up to 20 traces / 40 electrons at user request; agent-verified (counts, electron motion at ~69px/s, frameMs ~16.7, playability) + approved by user review 2026-12-06
- [x] step 13: typography + overlays — monospace type stack page-wide; uppercase letter-spaced title with layered cyan neon glow; HUD labels cyan + letter-spaced with glow, values near-white; canvas overlays restyled via drawOverlayText() (PAUSED cyan glow, GAME OVER red glow + cyan PRESS-R-TO-RESTART); scanlines lifted above the backdrop but BELOW the game after user reported blurry blocks; robustness fix: drawStack skips unknown cell values instead of throwing; agent-verified via normal/paused/game-over screenshots, no console errors + approved by user review 2026-12-06
- [ ] step 14: theme end-to-end verification — full visual pass + full manual game on the themed build
  check: user plays one full game on the themed build and approves the look

## Backlog

<!-- Coarse phases. Do NOT fully detail these; only break down the next phase when "Next up" empties. -->

- Phase 3: Juice — line-clear flash/particles, screen shake, lock/landing animations
- Phase 4: Sound — Web Audio chiptune SFX + music (moves on pause, volume control)
- Phase 5: Ship — high-score persistence (localStorage), final polish pass, changelog
- Parking lot (ideas, not committed): touch/on-screen controls for phones, ghost piece, hold piece, T-spin bonuses
