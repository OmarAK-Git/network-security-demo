# S1-T3 Skeptic Verifier Result

**Verdict: PASS**

**Claim:** Keys 2–6 relocate player/camera to section starts; H toggles help; Esc closes card/help.

**Date:** 2026-07-29  
**URL:** http://localhost:5173/  
**App code modified:** no  
**Queue updated:** no

---

## Pattern count (required)

```powershell
Select-String -Path .\index.html -Pattern "const ST|ORDER|case '1'|warpTo|helpEl" | Measure-Object | Select-Object -ExpandProperty Count
```

**Count: 23**

Note: `ORDER` also matches CSS `border`/`border-radius` substrings, so 23 is inflated. Feature-relevant hits confirmed by inspection: `const ST`, `const ORDER`, `warpTo`, `helpEl` (map uses `if (k === '1')` / digit map, not `case '1'`).

---

## Browser playtest evidence

Server already listening on port 5173. Fresh load of `http://localhost:5173/`.

| Step | Action | Result |
|------|--------|--------|
| 1 | Space | Title dismissed (`#title.hidden`, opacity 0). Terminal: `hold ↑ or W to walk the route`. |
| 2 | Key `2` | Terminal: `warp: ACME briefing` |
| 3 | Key `3` | Terminal: `warp: the NMAP sweep` |
| 4 | Key `4` | Terminal: `warp: the Burp proxy` |
| 5 | Key `5` | Terminal: `warp: the trust map` |
| 6 | Key `6` | Terminal: `warp: the debrief` |
| 7 | Key `H` | `#help` → `on`, `display:flex`, heading “how to drive this thing” |
| 8 | Key `Esc` | `#help` → `on:false`, `display:none` (help closed; terminal still `warp: the debrief`) |
| 9 | `H` then `H` | Help opened then closed again (toggle confirmed both directions) |

Warp messages are distinct and match `ST` labels (plaza / nmap / burp / threat / closing). Screenshots of plaza vs trust-map warps show different camera framings; help open/closed screenshots saved under `results/`.

### Card close via Esc

`keydown` Esc path includes `if (cardOwner) { hideCard(); return; }`. No in-session card open was available (gem/card collect out of S1-T3 scope per implementer). Help-close via Esc verified live; card branch present in code.

---

## Screenshots (optional)

- `results/help-open.png` — H opened help overlay
- `results/help-closed-esc.png` — Esc closed help; terminal still `warp: the debrief`
- `results/warp-2-plaza.png` — after key 2 (`warp: ACME briefing`)
- `results/warp-5-threat.png` — after key 5 (`warp: the trust map`)

---

## Skeptic notes

- Default mode was **guided**; warps still produced correct section labels (addresses prior off-by-one retry concern).
- Did not independently sample live `scout.position` (script `const`s not on `window`); relocation inferred from distinct `warp:` terminal messages + visual camera change + static `warpTo` implementation review.
- No FAIL conditions observed for the stated success criterion.

**PASS**
