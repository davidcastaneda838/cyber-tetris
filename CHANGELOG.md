# Changelog

All notable changes to Cyber Tetris. Dates are development-session dates —
the whole game was built in one day, one bite-size step at a time
(see [`status.md`](status.md) for the full step log).

## [v0.5-ship] — 2026-12-06

### Added

- step 26: High-score persistence — best score kept in `localStorage`
  (`cyber-tetris-hi`, try/catch guarded), live HI-SCORE stat in the HUD that
  updates the moment it is beaten
- step 27: Game-over screen now shows the final score, with a NEW HI-SCORE!
  callout when the stored best was beaten
- step 28: Ship documentation — this changelog and a README that matches the
  finished game
- step 29: Ship end-to-end verification — final user playthrough, including
  confirmation that the high score survives a real browser reload

## [v0.4-sound] — 2026-12-06

### Added

- step 20: SFX core — synthesized Web Audio blips/thud/tick for every action
  (move, rotate, soft drop, hard drop, lock); lazy AudioContext unlocked on
  the first keypress; master gain bus
- step 21: Event SFX — line-clear chimes that grow with the row count
  (E-minor-pentatonic ladder + held Tetris finale), level-up fanfare,
  game-over sting
- step 22: Music — original two-section underground techno loop at 136 BPM
  (peak-time drop with sidechain pump + 303 acid line; stripped hypnotic
  section), alternating automatically with a rising riser into each switch;
  gapless audio-clock scheduling that survives GC and level-ups
- step 23: Volume control + pause behavior — HUD volume slider, M mute,
  pause suspends the audio clock (music holds and resumes exactly),
  game over fades the music under the sting, mute survives restart
- step 24: 7-bag randomizer — pieces dealt from shuffled bags of 7 (modern
  Tetris standard), capping same-piece streaks at 2 after a reported
  1-in-600k seven-I streak
- step 25: Sound end-to-end verification (user playthrough)

## [v0.3-juice] — 2026-12-06

### Added

- step 15: Line-clear flash — completed rows burn out white for 150 ms before
  clearing (pause-aware)
- step 16: Line-clear particles — glowing per-cell particle bursts on an fx
  canvas
- step 17: Lock feedback — locked cells pulse bright for ~120 ms
- step 18: Screen shake — decaying shake on hard drops and clears
- step 19: Juice end-to-end verification (user playthrough)

## [v0.2-theme] — 2026-12-06

### Added

- step 10: Piece colors + glossy PCB-chip blocks with per-piece printed
  circuit motifs
- step 11: Neon glow per block via pre-rendered sprite cache
- step 12: Cyberpunk backdrop — radial gradient, CRT scanlines (backdrop
  only), neon board frame/HUD + animated electron-circuit canvas
- step 13: Monospace neon typography + restyled PAUSED / GAME OVER overlays
- step 14: Theme end-to-end verification (user playthrough)

## [v0.1-mvp] — 2026-12-06

### Added

- step 0: Project scaffold (README, status tracking, git + GitHub)
- step 1: Game page scaffold — 10×20 canvas board
- step 2: Gravity + first tetromino
- step 3: All 7 tetrominoes with rotation and wall kicks
- step 4: Keyboard controls
- step 5: Collision, locking, stacking
- step 6: Line clears (multi-row safe)
- step 7: Score, level, speed-up, next-piece preview
- step 8: Game over + restart
- step 9: MVP end-to-end verification (user playthrough)
