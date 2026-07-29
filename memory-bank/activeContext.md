# Active Context

## Current state

Must-ship drain reached **S2-GE**. Tasks through `S2-T3` are done. `S2-GE` test-runner **PASS** (stages 3/3/2, offline, blindSpots, R, 8/8, fallback). Gate verdict from `claude-opus-5-thinking-high` is **blocked by API usage limit** after three Task attempts — queue item left `in_progress`; do not treat as ship-complete until Opus returns `GATE_VERDICT: PASS`.

## Immediate focus

1. Re-dispatch S2-GE Opus gate when API limit clears.
2. Human: timed ~10-min narration dry run + projector check.
3. Do not start Sprint 3 until S2-GE Opus PASS.

## Launch

Prefer: `npx --yes serve -l 5173 .` then http://localhost:5173/
Fallback: `start .\index.html` (Chrome may block ES modules on file://).

## Locked

Path A; offline Three r160; NMAP→Burp→Threat with blindSpot handoffs.
