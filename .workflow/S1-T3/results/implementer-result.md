# S1-T3 Implementer Result

**Task:** Add ST/ORDER, warp keys 1–6, Esc, H help panel (ACME-updated)  
**Scope:** `index.html` only  
**Date:** 2026-07-29

---

## What changed

| File | Rationale |
|------|-----------|
| `index.html` | Added ACME `ST` (plaza\|nmap\|burp\|threat\|closing), `ORDER`, `SECTION_STOP`, `HUB`; extended guided rail stops to all five stations; ported `warpTo` / `warpHub` / `warpFX` from reference; wired keys `1`–`6`, `Esc`, `H`; fixed `#help.on { display:flex }` and ACME help table; minimal `hideCard` / `showTitle` for Esc/card shell; guarded `G` until game started. |

---

## Implementation notes

- **ST positions** align with guided-rail `pushStop` waypoints (plaza hub at `(0,0,8)`, then nmap/burp/threat/closing around the stub loop). Full gem placement deferred to S2.
- **`warpTo`** snaps guided mode to `tour.stopS[SECTION_STOP[key]]`; free roam offsets slightly toward hub for a readable camera angle (reference pattern).
- **`Esc`** priority: close help → dismiss title overlay if mid-game → `hideCard()` → `warpHub()`.
- **`G` guard** (`!started || titleShown`) addresses S1-T2 code-review Important #1.
- **S1-T2 review #2** fixed: `#help.on` now toggles visible flex overlay.
- No gem/card collect, proximity triggers, or `R` reset (out of scope).

---

## Verification commands

```text
Select-String -Path .\index.html -Pattern "const ST =|const ORDER =|function warpTo|SECTION_STOP|#help\.on|function hideCard|function warpHub|showTitle"
→ 9 matches (all present)

Select-String -Path .\index.html -Pattern "vendor/three|unpkg|cdn" -CaseSensitive:$false
→ import map points to ./vendor/three.module.js only; CDN mentions are comments only

Test-Path .\vendor\three.module.js
→ True
```

**Manual checks (not run in this session — static HTML; browser key test is verifier scope):**

1. Start game → press `3`–`6` → Scout relocates to nmap/burp/threat/closing section starts; terminal shows `warp: …`.
2. Press `H` → help panel visible; press `H` or click backdrop → hidden.
3. Press `Esc` with help open → help closes; with game running → returns to hub.
4. On title screen, `G` does nothing; after start, `G` toggles mode.

---

## Unresolved / deferred

- Browser playtest not executed in implementer session (verifier task).
- Station zone dressing and visual markers not in S1-T3 scope.
- Full `STOP_KEYS` gem rail (~11 stops) deferred to S2.

---

## Queue / commit

- Queue **not** updated (per packet).
- **No** commit (per packet).

---

## Retry (code-review BLOCK fix)

**Finding:** Guided-mode warp keys 2–5 off-by-one — `SECTION_STOP` / `STOP_KEYS` use 1-based indices (`plaza:1` … `closing:5`) but `stopWp.forEach` wrote rail arc lengths into `stopS[0..4]`, so `warpTo('plaza')` read `stopS[1]` (nmap), etc. Free-roam warps were unaffected (`ST[key].pos`).

**Fix applied (`index.html`):**

1. **Rail stop indexing:** `stopWp.forEach` now assigns `tour.stopS[k + 1]` so plaza→`stopS[1]`, nmap→`stopS[2]`, …, threat→`stopS[4]`; `stopS[0]=0` (hub) and `stopS[5]=tour.len` (closing/end) unchanged. Aligns with `SECTION_STOP` and `STOP_KEYS` without changing warp key map.
2. **Warp terminal message (Important):** Removed `arriveStop(k)` from `warpTo` so `say('warp: …')` is not overwritten by `stop: …`.

**Unchanged:** `SECTION_STOP` values, free-roam `ST[key].pos` path, `warpHub` (`stopS[0]`), guided `arriveStop` on natural rail arrivals.

**Verifier should re-check:** Keys `2`–`6` in default **guided** mode land at plaza/nmap/burp/threat/closing; keys `2`–`6` in free roam still correct; terminal shows `warp: …` after warp.
