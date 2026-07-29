# S3-T4 Researcher Result

**Model:** `cursor-grok-4.5-high`  
**Item:** S3-T4 — file:// vs local serve  
**Date:** 2026-07-29

## Paths compared

| Path | Pros | Cons |
| --- | --- | --- |
| A) `start .\index.html` / `file://` | Zero deps; one double-click | Chrome commonly blocks ES modules on `file://` (CORS); import map + `vendor/three.module.js` may fail silently |
| B) `npx --yes serve -l 5173 .` → `http://localhost:5173/` | Stable module loading; proven in this drain (S1-GE / S2-GE Playwright + serve) | Needs Node/`npx`; first uncached fetch may need network |

## Choice

**Primary: Path B** — `npx --yes serve -l 5173 .` then open `http://localhost:5173/`.

**Optional try-first: Path A** — only if Chrome allows modules on that machine.

## Evidence (this drain)

- Multiple terminals ran `npx --yes serve -l 5173 .` successfully.
- S2-GE test-runner loaded `http://localhost:5173/` with vendored Three (HEAD 200 ~1.27MB), zero CDN.
- Cannot physically verify the presentation laptop → **LAPTOP_LAUNCH = provisional**.

## Opportunity cost

Choosing file:// as primary risks a blank stage on talk day. Serve as primary costs one `npx` pre-cache before the talk; runtime stays offline after cache.

## Recommendation for OPS

Document serve as **primary**; file:// as **optional try-first**; mark laptop confirmation as human residual.
