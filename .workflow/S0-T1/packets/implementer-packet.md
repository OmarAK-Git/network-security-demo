# Implementer Packet — S0-T1

## Role
You are the **implementer** for queue item S0-T1. Implement only; do not mark the queue item done.

## Goal
Create the offline-first static shell with a local Three.js r160 module.

## Scope
Sprint 0 task 1 only: create `index.html` and `vendor/` Three.js files; do not implement the game loop.

## Description
Create `index.html` + `vendor/three.module.js` (Three r160, same major as reference). Import map points at `./vendor/three.module.js` only (no unpkg). Stub `#title`, `#app`, `#card`, `#term`, `#help`, `#fallback`, `#counter`. Comment at top: offline checklist + presenter keys. Do not copy the entire reference file blindly; port structure intentionally.

## Files allowed
- `index.html`
- `vendor/`

## Pre-approved actions
1. Download Three r160 ES module into `vendor/three.module.js`:
```powershell
New-Item -ItemType Directory -Force vendor
Invoke-WebRequest -Uri "https://unpkg.com/three@0.160.0/build/three.module.js" -OutFile vendor\three.module.js
```
(or `npm pack three@0.160.0` and extract — whichever works). Verify file >100KB.

2. Reference checkout already at `%TEMP%\claude-waterloo-game` (read-only). You may read it for structure inspiration. Never copy CDN/font URLs. Never clone into the user repo.

## Hard constraints
- No `unpkg.com`, `jsdelivr`, or `fonts.googleapis.com` in `index.html`.
- Use system font stacks.
- No `package.json` / `npm install` into the repo.
- Do not implement game loop, player, gems, etc.
- Title chrome should appear (stub is fine).

## Acceptance criteria
1. vendor/three.module.js exists and is non-trivial size.
2. index.html import map has no unpkg.com, jsdelivr, or Google Fonts URLs.
3. Opening the file or local serve shows title chrome without a console 404 on Three.

## Deliverable
1. Implement the files.
2. Write `.workflow/S0-T1/results/implementer-result.md` with: what you did, files changed, how to verify, any caveats.
3. Do NOT update queue status to done.
4. Do NOT commit (controller commits after verify).
