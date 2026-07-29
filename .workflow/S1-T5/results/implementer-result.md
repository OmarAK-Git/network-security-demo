# Implementer Result — S1-T5

## Task
Cold reset via `R`: gems restored, counter 0, cards hidden, warp hub, clear visited.

## Files changed
| File | Rationale |
|------|-----------|
| `index.html` | Added `visited` Set (station arrivals + warp keys), `resetGame()` cold reset, `R` key handler, help panel row for `R` |

## What was implemented
- **`visited` Set:** Tracks station keys on guided `arriveStop` and numeric warp (`warpTo`).
- **`resetGame()`:** Hides card overlay, sets `collectedCount` to 0 and `#cnum` to `0`, clears `visited`, restores every collectible (`taken`, visibility, scale, halo opacity, shadow), then `warpHub()`.
- **`R` key:** When game is started and title is dismissed, calls `resetGame()` — no page reload.
- **Help panel:** New `<kbd>R</kbd>` row describing cold reset for practice runs.

## Verification
```powershell
Select-String -Path .\index.html -Pattern "key === 'r'|KeyR|cold reset|resetGame" -Quiet
```
**Result:** `True`

Additional spot checks:
```powershell
Select-String -Path .\index.html -Pattern "resetGame|visited\.clear|function resetGame"
```
Hits: `resetGame`, `visited.clear`, `function resetGame`, `resetGame()` in keydown.

## Manual smoke (verifier)
1. `start .\index.html` → Space to start.
2. Walk to gem at `(3.5, 1.8, 11.5)` → collect → card opens, counter `1/8`.
3. Press `R` → card closes, counter `0/8`, Scout at hub, gem visible again.
4. Walk into gem again → card reopens, counter `1/8` (repeatable without reload).
5. Press `H` → help lists `R` cold reset row.

## Unresolved
- None.
