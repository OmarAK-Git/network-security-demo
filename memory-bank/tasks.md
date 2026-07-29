# Tasks

The machine-readable task source is `.workflow/autopilot-queue.json`; detailed wording and verification remain authoritative in `docs/game-plan.md`.

## Must-ship path

- **Sprint 0:** vendor Three.js, create the static shell, and prove offline/fallback behavior.
  - `S0-T1` **done** — vendor + stub shell (evidence: `.workflow/S0-T1/results/verifier-result.md`)
  - `S0-T2` pending — WebGL detect + fallback skeleton
  - `S0-GE` pending — offline shell gate
- **Sprint 1:** playable vertical slice with guided movement, stations, cards, one collectible, warps/help, and reset.
- **Sprint 2:** load all ACME content, place all eight findings, complete the rail, and fill the static fallback.
- **Ship gate:** `S2-GE` — full narrated dry run, escalation handoffs, reset, and offline operation.

## Optional polish

- **Sprint 3:** terminal/sky progression, zone props/talkers, reduced-motion finale, and presentation-laptop launch research.
- Cut optional work if it threatens `S2-GE`.

## Execution policy

- Normal tasks use task-scoped verification.
- Only explicit `phase_exit` queue items run sprint/phase gate verification.
- Order: research when triggered → implement → code review after code changes → fresh skeptic verification.
- Never mark an item done without verifier evidence.
- S1-T1 Path A is user-locked (surgical fork of reference).
