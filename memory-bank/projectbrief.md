# Project Brief

## Product

**ACME Exposure Hunt** is a solo-demo Three.js presentation game for a roughly 10-minute talk. The presenter walks a guided low-poly world while narrating ACME's security discovery sequence:

1. **NMAP** finds live hosts, ports, services, and unknown exposure.
2. **Burp Suite** finds application logic and access-control flaws NMAP cannot see.
3. **Threat Modeling** finds trust-boundary and cross-environment risks neither tool catches.

The experience mirrors the mechanics and structure of Clawd's Quest / `claude-waterloo-game`: title screen, guided tour and free roam, stations, collectible findings, overlay cards, presenter warp keys, terminal narration, and a static fallback.

## Audience and success

- Presenter-controlled projector demo; no audience devices, multiplayer, or scoring competition.
- Eight findings: 3 NMAP, 3 Burp, and 2 Threat Modeling.
- The room should be able to explain why discovery precedes remediation, what each approach reveals, and each approach's blind spots.

## Stack and delivery

- One static `index.html` with JavaScript ES modules.
- Three.js r160 vendored locally, normally at `vendor/three.module.js`.
- No package.json or build step is required for presentation-day play.
- Preferred launch: `start .\index.html`.
- Fallback launch: `npx --yes serve -l 5173 .` if `file://` module loading fails.
- Offline-first: no CDN or runtime network dependency; system/local fonts only.

## Scope and ship target

The must-ship path is Sprint 0 through **S2-GE**, the content-complete demo gate. Sprint 3 polish is optional and should be cut before risking the complete guided run.

## Open risks

- Browser handling of `file://` ES modules versus the local static-server fallback.
- Porting the reference engine versus a minimal rewrite under a next-day deadline.
- WebGL or GPU failure; the static fallback must remain a complete presentation path.
