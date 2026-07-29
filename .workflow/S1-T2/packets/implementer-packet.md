# Implementer Packet — S1-T2

## Role
Implementer. Path A locked.

## Goal
Create early playable movement: player, camera, guided rail stub, free roam + G, title start.

## Scope
Sprint 1 task 2 ONLY. Do NOT yet add full ST/ORDER warp table (S1-T3), cards/gems (S1-T4), or R reset (S1-T5). A short stub rail is enough.

## Description
Implement Clawd-equivalent player (simple low-poly mascot OK), WASD/arrows, guided mode hold-to-travel along a short CatmullRom rail, free roam + G, collision basics optional-lite. Title start via Space/Enter.

## Path A guidance
Surgically port from `%TEMP%\claude-waterloo-game\index.html`:
- KEEP: player mesh, camera follow, guided/free modes, CatmullRom curve travel, keydown handlers, title dismiss
- STRIP: meetup content, CDN, sponsors, QR, demo portals
- PRESERVE: offline vendor Three import map, showFallback/webglOK from S0, PORT STRATEGY header, window.GAME stub, system fonts

## files_allowed
index.html ONLY

## Acceptance
From title, enter the world; holding Up moves along the rail; G toggles mode; no hard freeze.

## Deliverable
`.workflow/S1-T2/results/implementer-result.md` including how you playtested.
Do not mark queue done. Do not commit.
