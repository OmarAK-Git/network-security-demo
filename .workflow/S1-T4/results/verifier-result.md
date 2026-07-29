# Verifier Result — S1-T4

## Verdict: **PASS**

## Claim
Walking into the gem opens Scout/Analyst dialogue, increments counter, Esc closes card.

## Static check
```powershell
Select-String -Path .\index.html -Pattern "showCard|collectGem|findings|function B\(|SO\(" | Measure-Object | Select-Object -ExpandProperty Count
```
**Result:** `16` (patterns present: `showCard`, `collectGem`, `findings`, `B()`, `SO()`)

Code review (read-only): gem at `(3.5, 1.8, 11.5)`; proximity `d < 2.6` → `collectGem` → `showCard` with `B('scout'…)` / `B('analyst'…)`; counter via `cnumEl.textContent = collectedCount`; Esc → `hideCard()` when `cardOwner` set.

## Browser playtest (`http://localhost:5173/`)

| Step | Result |
|------|--------|
| Space / start | PASS — title hidden; world + gem visible; counter `0/8` |
| G free roam | PASS — hint `mode · free roam · WASD / arrows` |
| Walk into gem (~NE of hub) | PASS — held `S`+`D` (+X/+Z at `camYaw≈0`) after Esc warpHub; camera auto-follow briefly suppressed so path stayed on gem |
| Scout/Analyst card | PASS — `#card.on`; who=`scout`,`analyst`; title `NMAP draws the real map`; eyebrow `finding 1 of 8`; SO strip present |
| Counter increments | PASS — `findings 1/8`; terminal `collected: NMAP draws the real map` |
| Esc closes card | PASS — after Esc: `cardOn=false`, computed `opacity:0`, `pointer-events:none`; counter remains `1` |

### Runtime evidence (post-collect)
```json
{
  "counter": "1",
  "cardOn": true,
  "who": ["scout", "analyst"],
  "title": "NMAP draws the real map",
  "eyebrow": "finding 1 of 8",
  "soTag": "so you can",
  "tlines": "collected: NMAP draws the real map"
}
```

### Runtime evidence (post-Esc)
```json
{
  "cardOn": false,
  "opacity": "0",
  "pointerEvents": "none",
  "counter": "1"
}
```

## Screenshots
- `00-started-gem-visible.png` — started; gem near hub; counter `0/8`
- `01-card-open-scout-analyst.png` — card open; scout bubble; `findings 1/8`
- `02-esc-card-closed-counter-1.png` — card gone; counter still `1/8`

## Notes
- No app code modified; queue not updated.
- Automation used DOM `KeyboardEvent` holds (module scope has no test hooks). Prefer real keys; holds were required because single `browser_press_key` does not sustain movement.
- 3D proximity includes gem Y≈1.8, so horizontal catch radius is tighter than 2.6; straight approach from hub works.

## human_needed
None for this claim.
