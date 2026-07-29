# S2-GE Test Runner Result

**Overall: PASS**

**Run:** 2026-07-29 (test-runner subagent)  
**Target:** `http://localhost:5173/` (static serve)  
**Packet:** `.workflow/S2-GE/packets/test-runner-packet.md`

## Command checks

| Check | Result | Evidence |
|-------|--------|----------|
| Stage counts (`nmap`≥3, `burp`≥3, `threat`≥2) | **PASS** | `node -e "…"` → `stages { n: 3, b: 3, t: 2 }` (exit 0) |

## Browser checks (Playwright, network blocked except localhost)

| Check | Result | Evidence |
|-------|--------|----------|
| Offline / no CDN | **PASS** | Route handler aborted all non-localhost HTTP(S); **0** external requests during load and play. `importmap` → `./vendor/three.module.js`; HEAD `http://localhost:5173/vendor/three.module.js` → **200** (~1.27MB). No `cdn.`, `unpkg`, `jsdelivr`, or `googleapis` in `index.html` (only `data:` SVG icon). |
| NMAP/Burp `blindSpot` in content | **PASS** | `window.GAME.stages`: `nmap.blindSpot` starts with "NMAP cannot see insecure direct object reference…"; `burp.blindSpot` starts with "Burp and NMAP look at individual systems…". Stage cards render via `stageCardHTML` (`blind spot` tag when `S.blindSpot` set). |
| **R** cold reset | **PASS** | After collecting gems: **R** → `#cnum` **0**; message includes cold reset / gems restored (earlier run: "cold reset — gems restored, counter 0"). |
| Counter **8/8** collectibles | **PASS** | Warp keys **3/4/5** + guided **ArrowUp** holds, then **G** free-roam nudge at NMAP/Burp stations (warps OK to speed) → `#cnum` **8**. `TOTAL_FINDINGS = 8` in source. |
| `showFallback` lists 8 findings | **PASS** | `window.showFallback('S2-GE test-runner')` → `#fallback-findings .frow` count **8** with titles: NMAP draws the real map; Something is listening…; If they find it first; Burp sits in the middle; Same URL shape…; PII without entering the datacenter; Ask what goes wrong…; The breach that does not stay put. |
| `DRY_RUN_10MIN` escalation path | **FUNCTIONAL_PASS_TIMING_HUMAN** | Functional dry-run: warps **3→4→5→6** show labels "the NMAP sweep", "the Burp proxy", "the trust map", "the debrief". `GAME.stages` chain nmap→burp→threat→closing with handoffs ("the web app is the next surface", "zoom out before the migration…", "three lenses, one argument"). Closing analyst line references risks escalating in Lab 3 order. **Wall-clock 10-minute narration not measured** in this automated run. |

## Notes

- `window.__worldBooted === true` within 25s in headless Chromium (ANGLE WebGL).
- Gem collection automation: dismiss gem/station cards with **Escape** only when `#card.on` (avoid hub warp).
- Queue **not** updated (per instructions).

## Verdict

**PASS** — All S2-GE test-runner packet checks satisfied; `DRY_RUN_10MIN=FUNCTIONAL_PASS_TIMING_HUMAN` for timing.
