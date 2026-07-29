# S1-T3 Code Review Result (re-review)

**Task:** S1-T3 — Stations ST/ORDER + warp keys + help  
**Reviewer:** code-reviewer (re-review after off-by-one fix)  
**Scope reviewed:** `index.html` rail indexing fix (`stopS[k+1]`), `warpTo` message fix  
**Spec / packet:** `.workflow/S1-T3/plan.md`, `.workflow/S1-T3/packets/implementer-retry-packet.md`

---

## Verdict: **PASS**

The prior **BLOCK** finding is resolved. `stopWp.forEach` now writes `tour.stopS[k + 1]`, aligning 1-based `SECTION_STOP` / `STOP_KEYS` with rail arc stops: plaza→`stopS[1]`, nmap→`stopS[2]`, burp→`stopS[3]`, threat→`stopS[4]`, closing→`stopS[5]`. Hub remains `stopS[0]=0`. Guided `warpTo` reads the correct arc for keys 2–6. `arriveStop(k)` was removed from `warpTo`, so terminal shows `warp: …` as intended.

---

## Prior critical — resolved

1. **`index.html:460–470` + `index.html:562–582` — Guided warp off-by-one (keys 2–5)**  
   **Was:** `tour.stopS[k]` filled indices 0–4; `SECTION_STOP` 1-based reads landed one section ahead.  
   **Now:** `tour.stopS[k + 1]` matches `SECTION_STOP` and `STOP_KEYS` indexing. Static replay of rail build confirms each section warp lands nearest its `ST[key].pos` (all five `ok: true`). Browser smoke: keys `2`–`6` in default guided mode emit `warp: ACME briefing` … `warp: the debrief` (no `stop:` overwrite).

---

## Important (unchanged — non-blocking)

1. **`index.html:425` — `ORDER` declared but unused** — acceptable S1-T3 stub; wire in S2.
2. **`index.html:535–544` — Esc card path** — `cardOwner` never set until S1-T4; wiring present.
3. **`index.html:644` — `H` before start** — intentional; help on title screen is useful.

---

## Minor (track)

| Location | Note |
|----------|------|
| `stopS[0]` and `stopS[1]` both `0` | Plaza waypoint coincides with hub/rail start; warp key `2` and hub `Esc` share arc 0 — expected for stub layout. |
| `index.html:172` | Counter HUD still hidden; S1-T4 scope. |

---

## Spec compliance checklist

| Criterion | Result | Evidence |
|-----------|--------|----------|
| `ST` five stations + labels/keys | ✅ | `index.html:418–424` |
| `ORDER` present | ✅ | `index.html:425` |
| Key `1` title / press-start | ✅ | `showTitle()` at `index.html:656` |
| Keys `2`–`6` relocate player/camera (guided) | ✅ | `stopS[k+1]` fix + static nearest-key check + browser keys 2–6 |
| Keys `2`–`6` relocate (free roam) | ✅ | Unchanged `ST[key].pos` path |
| `H` toggles help | ✅ | `#help.on` + handler |
| `Esc` closes help / hub recovery | ✅ | Priority chain intact |
| `G` guarded until started | ✅ | `index.html:644–646` |
| Offline preserved | ✅ | Local import map; no CDN |
| S1-T2 movement preserved | ✅ | `guidedTick`, `setMode`, rAF loop intact |

---

## Verification run

```text
# Static rail replay (vendor three.module.js) — guided warp destinations
stopS: [0, 0, 27.51, 53.10, 96.55, 116.41]
plaza→nearest plaza ✅  nmap→nearest nmap ✅  burp→nearest burp ✅
threat→nearest threat ✅  closing→nearest closing ✅  allOk: true

Select-String ST/ORDER/warpTo/help patterns → Count: 10
CDN grep → 0 matches

Browser (http://localhost:56150, guided default):
  Space → "hold ↑ or W to walk the route"
  2 → "warp: ACME briefing"
  3 → "warp: the NMAP sweep"
  4 → (burp warp)
  5 → (threat warp)
  6 → "warp: the debrief"
```

---

**Recommendation:** **PASS** — proceed to skeptic verifier for full browser key/camera checks on keys 2–6 in guided mode.
