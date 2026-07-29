# Implementer Packet — S0-T2

## Role
Implementer for S0-T2. Do not mark queue done. Do not commit.

## Goal
Provide a readable static fallback when WebGL or module startup fails.

## Scope
Sprint 0 task 2 only: WebGL detection and fallback skeleton using the GAME stub.

## Description
Mirror reference webglOK / showFallback. Fallback must render even if module throws. Populate fallback from window.GAME stub (title + placeholder findings list).

## files_allowed
- index.html only

## Acceptance
Forcing fallback with showFallback('test') or a failed WebGL check shows a readable ACME title and findings list container.

## Notes
- Reference at %TEMP%\claude-waterloo-game\index.html for webglOK/showFallback pattern (read-only).
- window.GAME stub is fine (title + placeholder findings); full content is S2-T1.
- Keep offline: no CDN.

## Deliverable
Implement + write `.workflow/S0-T2/results/implementer-result.md`.
