# Active Context

## Current state

Sprint 0 tasks complete through `S0-T2`. Next is gate `S0-GE` (offline shell). Vendored Three.js r160, stub shell, and WebGL/static fallback skeleton are skeptic-verified.

## Immediate focus

1. Pass `S0-GE`, then Sprint 1 vertical slice through `S1-GE`.
2. Continue must-ship path to `S2-GE`.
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
- Keep the static fallback presentation-complete for WebGL failure (S2-T3 fills content).
