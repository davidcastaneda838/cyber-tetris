# Cyber Tetris — Status

> Single-file HTML Tetris with a cyberpunk neon theme.
> Repo: https://github.com/davidcastaneda838/cyber-tetris · Created: 2026-12-06 · Stack: HTML + CSS + JavaScript (single file, no build tools)

## How to run / verify

- Run: open `F:\Projects\cyber-tetris\index.html` in any modern browser (no build step, no server needed).

## Conventions & decisions

<!-- Stack, folder structure, naming rules, and WHY each decision was made. -->
<!-- New sessions must follow these, not re-litigate these. -->

- Stack: HTML + CSS + JavaScript in ONE file (`index.html`) — no build tools, no dependencies; opens directly in any browser. WHY: keeps the game maximally portable and the project beginner-friendly.
- Rendering: HTML5 `<canvas>`. WHY: fast, well-suited to a tile grid, and gives full pixel control for the neon/glow theme.
- Board: 10 × 20 cells. WHY: the classic Tetris standard.
- Controls (keyboard only for MVP): ← → move, ↑ rotate, ↓ soft drop, Space hard drop, P pause, R restart, M mute (step 23). Touch controls are parked in the backlog.
- Workflow discipline: this project follows the `idea-to-ship` workflow — playable core FIRST (done), theme SECOND (done), juice THIRD (done), sound + polish AFTER. Scope goes into the backlog, never into the current step.
- Git: one commit per step, messages formatted `step N: description`; milestone git tags (v0.1-mvp, v0.2-theme, v0.3-juice)
- Progress is tracked only in this file; a step gets checked off ONLY when it is built, agent-verified, AND approved by the user (review gate, AGENTS.md rule 3) — added 2026-12-06 after steps 4-6 were checked off without user review.
- Visual language (locked in by user review): blocks = glossy PCB "chips" with per-piece printed circuit motifs (PRINTS map) + per-piece neon palette (COLORS map); board cells store the piece NAME so locks keep their color; block sprites pre-rendered to offscreen canvases (SPRITE_PAD glow margin) and stamped with drawImage; scanlines cover the BACKDROP ONLY (user: blocks looked blurry under them); animated electron-circuit backdrop on its own rAF loop; monospace typography with neon glow; overlay text via drawOverlayText().
- Juice architecture (locked in by review): line-clear flash = 150ms pause-aware countdown state (piece null during flash; finishClear() does clear+score+spawn); particles on a transparent fx canvas over the board with shared radial-glow sprites (bgDot); lock pulse 120ms on non-flash locks; screen shake = decaying translate transform on #boardwrap (SHAKE_* constants); fx rAF loop drives particles + shake.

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
- [x] step 10: piece colors + glossy circuit chips — per-piece neon palette (COLORS map); board cells store the piece name so locked cells keep their color; drawBlock() renders every cell as a glossy PCB component: colored base, per-piece printed circuit motif (PRINTS map: I bus traces, O CPU die + pads, T branch, S/Z curves, J/L hooks with pads), strong gloss + specular hot-spot, shaded bottom, component outline; stack dimmed 0.8; falling/stack/preview all share the treatment; agent-verified (pixel-exact colors ×7, per-motif ink landmarks, motif distinctness, gloss delta, dimmed stack) + approved by user review 2026-12-06
- [x] step 11: neon glow — every block casts a neon glow in its own color (shadowBlur under the base fill) + bright rim along the top edge; finished chips pre-rendered once into cached offscreen sprites (SPRITE_PAD margin) and stamped with drawImage, so glow costs ~0 ms/frame instead of live blur on 200+ cells; falling/stack(dimmed)/preview all glow; agent-verified (halo pixels above/left/preview/dimmed-stack, base+motif unchanged, render ≈0 ms) + approved by user review 2026-12-06
- [x] step 12: themed backdrop + animated circuit — dark blue-violet radial gradient (brightened after user feedback), CRT scanline overlay, neon cyan board frame + restyled HUD/preview panels; PLUS user-requested animated circuit backdrop: pre-rendered PCB trace layer (manhattan routing, vias, end pads) with glowing palette-colored electron pulses + trails on an independent rAF loop (auto-suspends when tab hidden); density tuned up to 20 traces / 40 electrons at user request; agent-verified (counts, electron motion at ~69px/s, frameMs ~16.7, playability) + approved by user review 2026-12-06
- [x] step 13: typography + overlays — monospace type stack page-wide; uppercase letter-spaced title with layered cyan neon glow; HUD labels cyan + letter-spaced with glow, values near-white; canvas overlays restyled via drawOverlayText() (PAUSED cyan glow, GAME OVER red glow + cyan PRESS-R-TO-RESTART); scanlines lifted above the backdrop but BELOW the game after user reported blurry blocks; robustness fix: drawStack skips unknown cell values instead of throwing; agent-verified via normal/paused/game-over screenshots, no console errors + approved by user review 2026-12-06
- [x] step 14: theme end-to-end verification — user played a full game on the themed build and approved the complete look; passed 2026-12-06. PHASE 2 (cyberpunk theme) COMPLETE.
- [x] step 15: line-clear flash — locks that complete rows enter a 150ms flash state (FLASH_MS/FLASH_STEP constants, pause-aware flashStep countdown via setInterval): piece goes null, gravity + input hold, full rows burn out white (alpha 0.75→0.25) then clearLines() + scoring + next piece run in finishClear(); flash overlay drawn before pause dimming so a frozen flash stays visible; R cancels cleanly; agent-verified (flash engage/release, exact marker shift III0000III, +100 scoring, pause-hold through the window, plain locks unaffected) + approved by user review 2026-12-06
- [x] step 16: line-clear particles — transparent fx canvas overlaid on the board's paint area (pointer-events none); at finishClear each doomed cell sprays 2-3 glowing particles in its own color (240 cap), upward velocity + gravity + fade over 0.45-0.8s, drawn with the shared radial-glow sprites; own rAF loop (~16.6ms), pause clears the overlay, post-game-over bursts play out; agent-verified (27 particles single clear / 52 double, full fade to zero lit pixels, frame budget) + approved by user review 2026-12-06
- [x] step 17: lock feedback — startLockPulse() records locked cells + color on the non-flash lock path; white overlay on those cells fades over ~120ms (PULSE_MS) via pause-aware 30ms countdown; R/restart cancels; agent-verified (hard-drop pulse 4 cells, gravity-tick pulse caught mid-fade, fade to null, pause-hold with frozen left value) + approved by user review 2026-12-06
- [x] step 18: screen shake — translate transform on #boardwrap (board + fx move together, HUD still) updated in the fx rAF loop with 0.82/frame decay; triggers: hard drop (SHAKE_HARD 3px) and clears (SHAKE_CLEAR_BASE 3px + SHAKE_CLEAR_PER 2px per line); decays even while paused so the board never freezes off-grid; agent-verified (peaks 3.0/4.1/5.7 for hard/1-line/2-line, ordering, transform cleanup) + approved by user review 2026-12-06
- [x] step 19: juice end-to-end verification — user played a full game with all juice active and approved the feel; passed 2026-12-06. PHASE 3 (juice) COMPLETE.
- [x] step 20: SFX core — Web Audio synth (no files): lazy AudioContext + master GainNode (0.5) created/resumed on first keydown (silent no-ops before it); move blip 660Hz square, rotate two-note chirp 520→780, soft-drop 300Hz triangle, hard-drop 180→50Hz sine thud, gravity-lock 1000Hz tick (skipSfx flag on hard drop so the thud replaces the tick); sfx play only on successful actions; __tetris.audio/.audioNodes/.sfxLog debug getters; agent-verified (silent pre-keypress gravity lock, state=running after first key, distinct log signatures per action, analyser peaks 0.038/0.233 matching designed gains, no console errors) + approved by user review 2026-12-06

## In progress

<!-- Exactly where the current/last session stopped, and what to do next. -->

- In progress: step 23 — volume control + pause behavior (M mute toggle, on-screen volume slider, music holds while paused via ctx suspend, music stops on game over, mute preference survives restart). Next after: agent-verify the check, then present for user review.

## Next up

<!-- The next ~10 bite-size steps as checkboxes. One step = few files + one commit. -->
<!-- EVERY step needs a `check:` line — the runnable command or exact manual action that proves it done. -->

- [ ] step 20: SFX core — tiny Web Audio synth (no audio files): blips for move / rotate / soft drop, thud for hard drop, tick for lock; AudioContext created lazily and resumed on the first keydown (autoplay policy); master gain node for later volume control
  check: each action makes its own distinct short sound; no sound before the first keypress; no console errors
- [x] step 21: event SFX — line-clear chime at flash start: ascending E-minor-pentatonic ladder, one extra higher note per cleared row (clear1 2 notes … clear4 5 notes + held G6 finale); lock tick skipped on the flash path so the chime owns it; level-up fanfare in finishClear only when level increases (C-major triad + held top note); game-over sting (3 falling notes + 220→55Hz slide) via new endGame() helper used by both game-over sites; agent-verified (clear1/clear2/clear4 distinct logged note sets, levelup only at the 10-line boundary, sting on forced top-out, restart clean after sting, no console errors) + approved by user review 2026-12-06
- [x] step 22: music — original two-section UNDERGROUND TECHNO loop at 136 BPM in E minor, alternating automatically (A "peak time": 4-on-floor kick + sidechain pump, offbeat/16th hats, rimshots, 303-style resonant acid line, Em7 stabs, sub rumble; B "stripped": kick + rumble + detuned dark drone + sparse metallic perc, no melody) — A 2 loops → B 2 loops → back; section-final bar swaps melody for a rising filtered-noise riser into the switch; all scheduled on the audio clock with a 0.35s lookahead (100ms ticks, stall-skip recovery, deepened lookahead when tab hidden) → gapless, GC/level-up-proof; own musicGain→synth/drums buses under master; musicLog debug log (bulk-trimmed) + music/musicBuses getters; reworked twice from user feedback (chiptune → EDM → underground techno); agent-verified (no music pre-keypress, 40s+ onset grid maxErr 2.5e-15 with 5 wraps, 24-bar structural audit: kick 4/bar everywhere, all kinds in position, zero cross-track leakage, riser exactly at each section-final bar, acid complete 16/16 in non-riser A bars and absent elsewhere, duck min 0.41 in A / 1.0 in B, audible peak 0.18, SFX unaffected, music survives restart, no console errors) + approved by user review 2026-12-06
- [ ] step 23: volume control + pause behavior — M toggles mute, on-screen volume slider, music stops/holds while paused and on game over while SFX stay silent too; state survives restart sensibly
  check: M mutes/unmutes instantly; slider changes loudness; pause silences music; restart keeps the mute preference
- [ ] step 24: sound end-to-end verification — user plays a full game with sound on and approves
  check: user plays one full game with sound and approves the mix

## Backlog

<!-- Coarse phases. Do NOT fully detail these; only break down the next phase when "Next up" empties. -->

- Phase 5: Ship — high-score persistence (localStorage), final polish pass, changelog
- Parking lot (ideas, not committed): touch/on-screen controls for phones, ghost piece, hold piece, T-spin bonuses, prefers-reduced-motion support for backdrop/juice
