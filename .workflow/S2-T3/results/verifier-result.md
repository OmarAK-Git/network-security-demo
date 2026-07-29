# Skeptic Verifier Result — S2-T3

**Verdict: PASS** (claim survives)

## Claim under test
`showFallback('manual')` shows all eight titles and explanations at readable projector distance.

## Evidence gathered (fresh; not from implementer transcript)

### 1. Pattern count
```powershell
Select-String -Path .\index.html -Pattern "showFallback|explanation|findings\.map|GAME\.findings" | Measure-Object | Select-Object -ExpandProperty Count
```
**Result: 14**

Matches include: 8 `explanation:` fields in `GAME.findings`, `window.showFallback`, `findings.map(...)`, `fd.explanation` in row HTML, boot/WebGL `showFallback` call sites, and `window.GAME.findings` alias.

### 2. Source inspection (`index.html`)
- Fallback typography: stacked `.frow` with title `clamp(19px,2.4vw,24px)`, explanation `clamp(17px,2vw,20px)` (L171–174).
- `showFallback` (L420–465) maps `g.findings` → `#fallback-findings` rows (`t` + `explanation`), appends closing stage (`id: 'closing'`), sets `#fallback.on`.
- Eight findings present in `window.GAME.findings` (L326–400), each with non-empty `t` and `explanation`.

### 3. Browser — `showFallback('manual')` on `http://localhost:5173/`
Fresh navigate → CDP `Runtime.evaluate` (cleared prior `.on`, then called `window.showFallback('manual')`):

| Check | Result |
|---|---|
| `fallbackOn` / `display` | `true` / `block` |
| `rowCount` | **8** |
| `titlesMatch` vs `GAME.findings[].t` | **true** |
| `explanationsMatch` vs `GAME.findings[].explanation` | **true** |
| `nonEmptyTitles` / `nonEmptyExplanations` | 8 / 8 |
| Closing present | **true** — title `Know it exists first`, 3 lines, hand `questions?` |
| Computed sizes | title **24px**, explanation **20px**, closing h2 **30px** |
| `whyText` | `static mode (manual). the playable world needs WebGL and local Three.js.` |

Titles verified:
1. NMAP draws the real map
2. Something is listening that nobody booked
3. If they find it first
4. Burp sits in the middle
5. Same URL shape, wrong member's order
6. PII without entering the datacenter
7. Ask what goes wrong before it does
8. The breach that does not stay put

Screenshots:
- Top viewport: findings **01–04** (titles + explanations) visible at large type.
- Scrolled viewport: findings **05–08** + **closing** debrief + `static mode (manual)` footer visible.
- List is scrollable (`overflow:auto` on `#fallback`); all eight content items exist in DOM and render when scrolled.

### 4. Projector-distance readability
- **CSS/computed size gate:** PASS — titles ~24px, explanations ~20px, stacked layout with clear contrast on cream background.
- **Physical room/projector distance:** `human_needed` — cannot judge real wall projection from CDP; not used to fail per task instructions.

### 5. Adversarial checks
- Early-return when `#fallback` already has `.on` — mitigated by clearing `.on` / fresh navigate before force.
- Screenshot-only would miss below-fold items 05–08; CDP row count + scroll + second screenshot required and done.
- Closing is separate from the eight findings; both present.

## Strongest reason for PASS
Live `showFallback('manual')` rendered `#fallback.on` with **8/8** titles and explanations matching `GAME.findings`, plus visible closing card, at computed projector-oriented sizes (24px / 20px).

## Out of scope (not used to fail)
App code changes, queue updates, physical projector walkthrough, Sprint 3 polish.
