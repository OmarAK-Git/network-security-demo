# Implementer Result — S2-T3

## Status
Done — `showFallback` now renders the full static presentation path from `window.GAME`.

## Changes
| File | Rationale |
|------|-----------|
| `index.html` | Expanded fallback CSS for projector-readable stacked layout; `showFallback` maps all `GAME.findings` (`t` + `explanation`) and appends closing card from `GAME.stages` (`id: 'closing'`) |

## What was implemented
1. **Findings list** — `showFallback` iterates `window.GAME.findings` (8 entries) into `#fallback-findings` rows: numbered label, title (`t`), explanation (`explanation`).
2. **Closing argument** — Looks up `stages` entry with `id === 'closing'`; renders eyebrow, title, dialogue lines (`who` + `text`), and `hand` in a `.close` panel after findings.
3. **Projector typography** — Stacked `.frow` layout with `clamp()` sizes (~24px titles, ~20px explanations) instead of cramped 15px flex row.

## Acceptance evidence
| Check | Result |
|-------|--------|
| `showFallback('manual')` | Browser CDP on `http://localhost:5173/` — `fallbackOn: true` |
| Findings count | **8** rows in `#fallback-findings` |
| All titles present | 8/8 (`NMAP draws the real map` … `The breach that does not stay put`) |
| All explanations present | 8/8 (`.w` nodes per row) |
| Readable size | Title `24px`, explanation `20px` (computed) |
| Closing card | `Know it exists first`, 3 dialogue lines, `questions?` hand |
| Pattern count | `Select-String` → **14** (expect ≥ 1) |

## Manual verify
```powershell
npx --yes serve -l 5173 .
# DevTools: showFallback('manual')
```

## Findings count
**8**

## files_touched
- `index.html`

## Not done (per packet)
- Queue not updated.
- No commit.
