# S1-GE Test Runner Result

**Overall: PASS**

**VERTICAL_SLICE_PLAYTEST=PASS**

## Static verification (PowerShell)

| Command | Exit | Result |
|---------|------|--------|
| `Test-Path .\index.html` | 0 | `True` |
| `Select-String` CDN guard (`unpkg.com`, `fonts.googleapis`) | 0 | No matches; guard did not throw |
| `Select-String` symbols (`collectGem`, `resetGame`, `const ST`) count | 0 | **7** matches |

## Offline / CDN

- `index.html` contains **no** `unpkg.com` or `fonts.googleapis` URL references (comments mention CDN removal only).
- Browser playtest network capture: **no** requests to `unpkg.com`, `fonts.googleapis`, or `cdn.jsdelivr`.

## Vertical slice playtest (`http://localhost:5173/`)

Automated via Playwright (Chromium headless, synthetic `KeyboardEvent` on `window` for game input).

Flow exercised:

1. Title → **Space** start (`#title` hidden, `window.__worldBooted`).
2. Guided **ArrowUp** ~600ms, then **W** hold to advance route (terminal `tlines` → stop at NMAP sweep).
3. **G** free roam, walk to collect gem (`#cnum` > 0).
4. **3** warp to NMAP section (`tlines` contains `nmap`).
5. **R** cold reset (`#cnum` → 0, gems restored).
6. **H** toggle help overlay on/off.

| Check | Status |
|-------|--------|
| worldBoot | PASS |
| titleStart | PASS |
| guidedMove | PASS |
| gemCollect | PASS |
| warp3 | PASS |
| reset | PASS |
| help | PASS |

## Notes

- Local static server on port **5173** was already running (`npx serve`).
- Playwright used a temp install under `%TEMP%\s1ge-pt` (not committed).

## Counts

- Static checks: **3 passed**, **0 failed**, **0 skipped**
- Playtest checks: **7 passed**, **0 failed**
