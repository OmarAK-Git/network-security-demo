# Implementer Result — S0-T2

## Task
WebGL detect + static fallback skeleton (`index.html` only).

## Files changed
| File | Rationale |
|------|-----------|
| `index.html` | Added `window.GAME` stub, early `showFallback`, fallback CSS, `webglOK` gate in module, 8s boot timeout |

## What was implemented
1. **Early classic script** (before ES module): `window.GAME` with `title` + 8 placeholder `findings`; `window.__worldBooted = false`; `window.showFallback(reason)` populates `#fallback` from `GAME` (ACME title chrome, headings, `#fallback-findings` list container); 8s timeout calls fallback if world never boots.
2. **Fallback CSS**: `#fallback.on`, `.wrap`, `.frow`, typography mirroring reference static page.
3. **Module gate**: `webglOK()` canvas probe; on failure calls `showFallback('WebGL unavailable')` then throws so module stops without breaking fallback (already rendered).
4. **Success path**: sets `window.__worldBooted = true` after WebGL check; existing S0-T1 Three.js stub unchanged.

## Verification commands
```powershell
Select-String -Path .\index.html -Pattern "showFallback|webglOK|#fallback" | Measure-Object | Select-Object -ExpandProperty Count
# Result: 20 (expect >= 3) — PASS
```

## Force-test fallback (manual)
1. Open `index.html` (`start .\index.html` or `npx --yes serve -l 5173 .`).
2. DevTools console: `showFallback('test')` — expect full-screen static page with **ACME Exposure Hunt** title and **findings** list (`#fallback-findings` with 8 placeholder rows).
3. **WebGL failure**: temporarily set `webglOK` to `return false` at top of module, reload — same fallback with reason `WebGL unavailable`.
4. **Module throw**: rename import path to break Three load, wait 8s or reload — fallback with `world did not load`.

## Unresolved
- None for S0-T2 scope. Full `GAME` copy and richer fallback content are S2-T1 / S2-T3.

## Queue / commit
Not updated per packet instructions.
