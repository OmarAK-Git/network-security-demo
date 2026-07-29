# Implementer Result — S1-T4

## Task
Card system + one finding gem (Scout/Analyst dialogue, proximity collect, counter, Esc close).

## Files changed
| File | Rationale |
|------|-----------|
| `index.html` | Ported `#card` overlay CSS (bubbles, SO strip, `.on`/`.gold`), `B()`/`SO()`/`showCard`/`hideCard`/`gemCardHTML`, one plaza-area gem with `{t,m,c,so}` schema, `collectGem`/`collectTick`, counter HUD on start, gem idle animation + pop-on-collect |

## What was implemented
- **Card overlay:** `B(who,text)`, `SO(text)`, `showCard(owner,html,gold)`, `hideCard()` — class-based `.on` toggle; Esc handler already closes when `cardOwner` is set.
- **One gem:** Finding N1 (`NMAP draws the real map`) at **(3.5, 1.8, 11.5)** — ~3 m northeast of plaza spawn (Scout starts at 0,0,8). Coral icosahedron + halo sprite; proximity radius 2.6.
- **On collect:** Opens Scout/Analyst dialogue card, increments counter (`findings 1/8`), `say('collected: …')` in terminal, gem pops and hides.
- **Counter:** `#counter` shown when game starts (0/8); updates to 1/8 on collect.

## Verification
```powershell
Select-String -Path .\index.html -Pattern "showCard|collectGem|findings|function B\(|SO\(" | Measure-Object | Select-Object -ExpandProperty Count
```
**Result:** `16` (≥ expected pattern hits)

Manual smoke (verifier):
1. `start .\index.html` → Space to start.
2. Press `G` for free roam (or hold W in guided) and walk toward **+X / +Z** from plaza — gem glows ahead-right.
3. Walk into gem → card opens with scout/analyst lines + “so you can” strip; counter shows `1/8`; terminal says `collected: NMAP draws the real map`.
4. Press Esc → card closes.

## Gem location hint for verifier
**World coords (x, y, z): `(3.5, 1.8, 11.5)`** — short walk from hub/plaza spawn toward positive X and Z. Visible coral icosahedron with orange halo ~3 units from start.

## Unresolved
- None. Full 8-gem rail and `R` reset deferred to S1-T5/S2-T2 per plan.
