# Cyber Tetris

Single-file HTML Tetris with a cyberpunk neon theme and a synthesized
underground-techno soundtrack — no build tools, no dependencies, no assets.

![status](https://img.shields.io/badge/status-playable%20v0.5--ship-00e5ff)

## Run

Open `index.html` in any modern browser. That's it — no server, no build step.

> Browsers only unlock audio after your first keypress, so the sound starts
> with your first input. Your high score persists in a normal browser via
> `localStorage`.

## Controls

| Key | Action |
|-----|--------|
| ← / → | Move piece |
| ↑ | Rotate (with wall kicks) |
| ↓ | Soft drop |
| Space | Hard drop |
| P | Pause (music holds mid-bar and resumes seamlessly) |
| R | Restart |
| M | Mute / unmute |
| Mouse | VOLUME slider in the HUD |

## Features

**Core Tetris**

- Classic 10 × 20 board, all 7 tetrominoes, clockwise rotation with wall kicks
- **7-bag randomizer** (the modern standard): every 7-piece batch is shuffled
  and dealt whole, so streaks like three of the same piece in a row can't
  happen and every piece shows up regularly
- Line clears with standard scoring (100/300/500/800 × level), level-up every
  10 lines, gravity speeds up ~15% per level (floored at 80 ms)
- NEXT preview, pause, restart, game over + high-score persistence
  (`localStorage`) with a live HI-SCORE readout and a NEW HI-SCORE callout on
  the game-over screen

**Cyberpunk look**

- Every block is a glossy PCB "chip" with its piece's own printed circuit
  motif and neon color, glow included (pre-rendered sprites, ~0 ms/frame)
- Animated electron-circuit backdrop: glowing pulses stream along faint PCB
  traces behind the playfield
- CRT scanlines over the backdrop only (the playfield stays crisp),
  monospace neon typography

**Juice**

- Line-clear flash with per-cell particle bursts, lock pulse, and screen
  shake on hard drops and clears

**Sound — 100% synthesized Web Audio, zero audio files**

- SFX: move/rotate/soft-drop blips, hard-drop thud, lock tick, line-clear
  chimes that grow with the number of rows, level-up fanfare, game-over sting
- Music: an original two-section underground techno loop at 136 BPM in
  E minor — "peak time" (four-on-the-floor kick with sidechain pump, 303-style
  acid line, dark stabs) alternating with a "stripped" hypnotic section —
  scheduled on the audio clock so it loops gaplessly and survives GC and
  level-ups

## Tech notes

- One file: `index.html` (HTML + CSS + JS, ~1,500 lines). No frameworks,
  no dependencies, nothing external.
- Canvas rendering with cached block sprites; Web Audio synthesis for all
  sound; everything (code, motifs, music) is original.
- Development is tracked as bite-size steps in [`status.md`](status.md) and
  the release history lives in [`CHANGELOG.md`](CHANGELOG.md).

## Repo

- https://github.com/davidcastaneda838/cyber-tetris
- Created: 2026-12-06
