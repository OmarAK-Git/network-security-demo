# Active Context

## Current state

Sprint 0 bootstrap is underway. `S0-T1` is done: vendored Three.js r160 and stub `index.html` exist and were skeptic-verified. Next runnable is `S0-T2` (WebGL detect + static fallback skeleton).

## Immediate focus

1. Complete Sprint 0 (`S0-T2` → `S0-GE`).
2. Continue through must-ship path to `S2-GE`.
3. Do not begin Sprint 3 before `S2-GE` passes.

## Locked constraints

- Solo presenter demo, roughly 10 minutes.
- Three stages: NMAP → Burp Suite → Threat Modeling.
- Mirror Clawd's Quest / `claude-waterloo-game` mechanically and structurally.
- No runtime CDN, audience devices, multiplayer, or mandatory package install.
- Preferred launch is `start .\index.html`; local `serve` is a fallback.
- **S1-T1 Path A locked:** surgically fork reference HTML and strip meetup-specific parts.

## Active risks

- Confirm `file://` ES-module behavior on the presentation laptop.
- Keep the static fallback presentation-complete for WebGL failure (S0-T2 / S2-T3).
