# Active Context

## Current state

Repository initialization and workflow scaffolding are in progress. The product and implementation sources of truth are locked in `docs/game-spec.md` and `docs/game-plan.md`. The game itself has not been implemented.

## Immediate focus

1. Keep the autopilot queue aligned with every task and gate in `docs/game-plan.md`.
2. Start implementation at `S0-T1`; do not begin Sprint 3 before `S2-GE` passes.
3. Preserve the single-HTML, vendored Three.js r160, offline-first delivery constraint.

## Locked constraints

- Solo presenter demo, roughly 10 minutes.
- Three stages: NMAP → Burp Suite → Threat Modeling.
- Mirror Clawd's Quest / `claude-waterloo-game` mechanically and structurally.
- No runtime CDN, audience devices, multiplayer, or mandatory package install.
- Preferred launch is `start .\index.html`; local `serve` is a fallback.

## Active risks

- Confirm `file://` ES-module behavior on the presentation laptop.
- Decide port versus rewrite in `S1-T1`.
- Keep the static fallback presentation-complete for WebGL failure.
