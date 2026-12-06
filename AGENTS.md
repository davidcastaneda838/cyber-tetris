# Cyber Tetris — Session protocol

> Single-file HTML Tetris with a cyberpunk neon theme.
> Repo: https://github.com/davidcastaneda838/cyber-tetris
> Obsidian hub: `F:\MyVault\Projects\cyber-tetris\`
> Progress source of truth: `status.md` in this repo (the vault copy is only a reading snapshot).

## Non-negotiable rules

1. At session start, BEFORE any work: read `status.md` and run `git log --oneline -15`.
   Briefly report where the project stands, then continue from the first unchecked item in "Next up".
2. Work ONE step at a time. A step is small: a few files, one clear outcome, verifiable in one sitting.
   Every step carries a `check:` line — the runnable command or exact manual action that proves
   it done. If a step has no `check:`, write one BEFORE starting the work, and run it after.
3. After completing a step:
   - Present the result to the user — what changed, how it was verified,
     and how to try it — and WAIT for explicit approval. Agent-side checks
     (even all-passing) never make a step done on their own; the user may
     see issues the checks missed.
   - Only AFTER approval: check it off in `status.md` with a one-line note
     of what was actually done, move the next task into "In progress"
     BEFORE starting it, and commit exactly once:
     `step N: <short description>`.
   - If the user reports an issue, reopen the step: fix, re-verify,
     re-present. Never argue a reported issue.
4. If your context is running low or the session is ending: update `status.md` FIRST.
   "In progress" must describe exactly where you stopped and what the next session should do.
   A half-updated `status.md` is the only unforgivable mistake.
5. Never re-litigate decisions recorded in "Conventions & decisions". If a decision must
   change, update the entry with a dated note explaining why.
6. Keep "Next up" to ~10 detailed steps max. Put coarser items in "Backlog". When
   "Next up" empties, break down the next backlog phase.
7. Record any useful build/run/test commands in "How to run / verify" the moment you discover them.
8. Do not create planning documents outside `status.md`; it is the single tracker.
