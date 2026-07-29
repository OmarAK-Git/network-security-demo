# Skeptic Verifier Result — S1-T2

**Verdict:** PASS (claim survives)  
**Task:** S1-T2 — Core loop: title → world, hold-Up rail, G mode toggle, no hard freeze  
**Verifier:** skeptic-verifier (independent playtest; implementer transcript not accepted as evidence)  
**Date:** 2026-07-29

---

## Claim restated

From title, enter the world; holding Up moves along the rail; G toggles mode; no hard freeze.

---

## Pattern check

```powershell
Select-String -Path .\index.html -Pattern "setMode|guided|free roam|CatmullRom|keydown" | Measure-Object | Select-Object -ExpandProperty Count
```

**Count:** `20`  
Load-bearing hits include `CatmullRomCurve3`, `setMode`, `guided`/`free roam` UI strings, and `window.addEventListener('keydown', …)` with `G` → `setMode(...)`.

---

## Browser playtest (REQUIRED)

**Serve:** `http://localhost:5173/` (existing `npx --yes serve -l 5173 .`)  
**Tool:** cursor-ide-browser MCP + CDP `Runtime.evaluate` (keydown hold via dispatched events; `browser_press_key` alone cannot sustain hold)

| # | Check | Evidence | Result |
|---|--------|----------|--------|
| 1 | Title → world | Space dismissed `#title`; HUD/terminal appeared; canvas + `window.__worldBooted === true`; no `#fallback` | PASS |
| 2 | Hold ArrowUp along rail | Before term: `hold ↑ or W to walk the stub rail` → after ~6s hold: `stop: ACME plaza`; camera/scene changed vs start | PASS |
| 3 | G toggles mode | After G: hint `mode · free roam · WASD / arrows · G guided`, term `mode: free roam — WASD to wander`. Second G restored guided | PASS |
| 4 | No hard freeze | Free-roam hold W ~1.5s; `requestAnimationFrame` still advancing (`freeRoamHoldMs ≈ 1514`, `rafAlive: true`, `noFreeze: true`); UI continued updating | PASS |

### Screenshots

Saved under `.workflow/S1-T2/results/`:

- `01-after-rail-hold.png` — guided mode, terminal `stop: ACME plaza`
- `02-after-g-free-roam.png` — free roam mode after G
- `03-after-g-back-guided.png` — guided restored after second G

---

## Out of scope (not failed)

Warps 1–6, cards/gems, R reset, full station layout — later tasks.

---

## Strongest reason

Independent browser playtest (not implementer self-cert) showed Space enters play, sustained ArrowUp advances the stub CatmullRom rail to stop text `ACME plaza`, G flips guided↔free with matching HUD/terminal, and the render loop kept ticking with no hard freeze.
