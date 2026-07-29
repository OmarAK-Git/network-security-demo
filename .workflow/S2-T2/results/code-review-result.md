# S2-T2 Code Review Result

**Task:** S2-T2 — Place all gems + stage stops on rail  
**Reviewer:** code-reviewer  
**Scope reviewed:** `index.html` — `STOP_KEYS`, rail build, `GEM_WORLD`, `SECTION_STOP`, `arriveStop`, `stageCardHTML`, `stationProxTick`, zone dressing, warp/reset handlers  
**Spec / packet:** `.workflow/S2-T2/plan.md`, `.workflow/S2-T2/packets/implementer-packet.md`, `docs/game-spec.md` §4, `docs/game-plan.md` §S2-T2

---

## Verdict: **PASS**

Full 14-stop guided rail delivers plaza → 8 gems → nmap/burp/threat station cards → closing. Gems are world-placed (not hub-stacked), stage cards read `window.GAME.stages`, zone dressing distinguishes NMAP / Burp / Threat, offline vendor path intact, `R` cold reset works. Browser smoke: guided hold-forward run reached **8/8** and terminal `stop: the debrief`.

---

## Critical

*None.*

---

## Important (non-blocking)

1. **`index.html:790` — `SECTION_STOP.threat` off-by-one** — `threat: 11` maps to `STOP_KEYS[11]` = `gem:threat:1` (finale gem), not `gem:threat:0` at index 10. Keys `3` and `4` correctly land on first gems in their sections (`nmap: 2`, `burp: 6`); key `5` skips the first threat finding. Browser: after `R`, pressing `5` auto-collected *"The breach that does not stay put"* (counter 0→1) instead of *"Ask what goes wrong before it does"*. **Fix:** `threat: 10`.

2. **`index.html:790` + help `index.html:231–234` — Warp labels vs rail targets** — Help and `ST[key].label` still describe keys `3`–`5` as station names ("the NMAP sweep", etc.), but `SECTION_STOP` warps to first-gem rail positions (by design for skip-ahead). Presenter-facing mismatch only; guided tour order is correct. Consider aligning help copy or warping to `ST` pad positions if station landings are preferred.

3. **Warp proximity auto-collect** — Landing warp keys `3`/`4`/`5` near gems triggers `collectTick` immediately (expected). Presenter jumping mid-run may increment counter before narrating; acceptable for skip-ahead keys but worth knowing for rehearsal.

---

## Minor (track)

| Location | Note |
|----------|------|
| `index.html:602–624` | Zone dressing is lightweight (patches, racks, portals, threat pads) — sufficient for §4 scope. |
| `index.html:957–970` | `stationProxTick` only in free roam; guided cards come from `arriveStop` — correct split. |
| Implementer packet | Queue not updated / no commit — out of code-review scope. |

---

## Spec compliance checklist

| Criterion | Result | Evidence |
|-----------|--------|----------|
| Full `STOP_KEYS` rail (hub → plaza → 8 gems → 3 station cards → closing) | ✅ | 14 entries at `index.html:779–789` |
| 8 gems world-placed | ✅ | `GEM_WORLD` `index.html:672–681`; distinct XZ per finding |
| Stage cards from `GAME.stages` | ✅ | `stageCardHTML` + `STAGES` map `index.html:669–670,948–955` |
| Guided: plaza + all gems + closing reachable | ✅ | Browser: `cnum` 8/8, term `stop: the debrief` |
| Counter reaches 8/8 | ✅ | `collectedCount` / `#cnum` after full forward guided run |
| Zone dressing NMAP / Burp / Threat | ✅ | `zonePatch`, `serverRack`, `glassPortal`, `threatPads` `index.html:602–624` |
| Station pads at `ST` positions | ✅ | `ORDER.forEach` cylinders `index.html:761–776` |
| `blindSpot` on nmap & burp cards | ✅ | Rendered in `stageCardHTML` when present |
| Offline / no CDN | ✅ | Import map `./vendor/three.module.js`; CDN grep 0 |
| `R` cold reset preserved | ✅ | Browser: `cold reset — gems restored, counter 0` |
| Warp keys 1–6 wired | ⚠️ | Keys fire; key `5` section start off-by-one (Important #1) |
| game-plan grep verify (≥6) | ✅ | PowerShell count: **10** |

---

## Verification run

```text
Static (node parse):
  STOP_KEYS: 14 stops (hub + plaza + 8 gems + nmap + burp + threat + closing)
  GEM_WORLD: 8 positions, all within WORLD_R - 4
  gem stop order: gem:nmap:0..2, gem:burp:0..2, gem:threat:0..1

CDN guard:
  unpkg|jsdelivr|fonts.googleapis|cdnjs|fonts.gstatic → 0 matches

Browser (http://localhost:5173/):
  guided forward holds → cnum 8/8, term "stop: the debrief"
  R → cnum 0, "cold reset — gems restored, counter 0"
  warp 2 → "warp: ACME briefing"
  warp 3 → auto-collect "NMAP draws the real map"
  warp 4 → auto-collect "Burp sits in the middle"
  warp 5 → auto-collect "The breach that does not stay put" (should be first threat gem)
  warp 6 → "warp: the debrief"
```

---

**Recommendation:** **PASS** — proceed to skeptic verifier. Fix `SECTION_STOP.threat: 10` before presentation if presenter relies on key `5` for threat section skip-ahead.
