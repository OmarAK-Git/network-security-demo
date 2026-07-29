# Tasks

The machine-readable task source is `.workflow/autopilot-queue.json`; detailed wording and verification remain authoritative in `docs/game-plan.md`.

## Must-ship path

- **Sprint 0:** vendor Three.js, create the static shell, and prove offline/fallback behavior.
  - `S0-T1` **done** — evidence `.workflow/S0-T1/results/verifier-result.md`
  - `S0-T2` **done** — evidence `.workflow/S0-T2/results/verifier-result.md`
  - `S0-GE` **done** — offline shell gate
- **Sprint 1:** playable vertical slice (Path A locked for S1-T1).
- **Sprint 2:** full ACME content + rail + fallback fill.
- **Ship gate:** `S2-GE`.

## Optional polish

- **Sprint 3:** cut if it threatens `S2-GE`.

## Execution policy

- Task-scoped verification by default; phase gates only as explicit `phase_exit` items.
- Order: research? ? implement ? code-review? ? skeptic-verify.
- Never mark done without verifier evidence.
- S1-T1 Path A is user-locked.

