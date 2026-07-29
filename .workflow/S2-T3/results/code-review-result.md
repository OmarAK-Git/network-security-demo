# S2-T3 Code Review Result

**Task:** S2-T3 — Fallback page filled from GAME  
**Reviewer:** code-reviewer  
**Scope reviewed:** `index.html` fallback CSS (`#fallback .frow`, `#fallback .close`), `showFallback`, `window.GAME` consumption  
**Spec / packet:** `.workflow/S2-T3/plan.md`, `.workflow/S2-T3/packets/implementer-packet.md`, `docs/game-plan.md` §S2-T3

---

## Verdict: **PASS**

`showFallback` now renders the full static presentation path from `window.GAME`: all 8 findings with `t` + `explanation`, plus the closing stage card (`id: 'closing'`). Browser verification of `showFallback('manual')` confirms 8/8 titles and explanations match `GAME.findings`, readable projector typography, and closing copy present. Diff is scoped to fallback layout and population only; offline vendor path intact.

---

## Critical

*None.*

---

## Important (non-blocking)

1. **`index.html:432` — unescaped `innerHTML` from `GAME` fields** — `fd.t`, `fd.explanation`, and closing `lines` are concatenated into HTML without escaping. Same presenter-authored pattern as S0-T2/S2-T1; acceptable for static copy edited before the talk. Revisit only if content source becomes untrusted.

2. **`index.html:422` — idempotent guard** — `if (f.classList.contains('on')) return` prevents re-invoking fallback after first show. Fine for WebGL-fail and boot-timeout paths; manual re-test requires page reload.

---

## Minor (track)

| Location | Note |
|----------|------|
| `index.html:170–181` | Stacked `.frow` layout with `clamp()` sizes (~24px titles, ~20px explanations) improves projector readability vs prior 15px flex row. |
| `index.html:434–448` | Closing lookup by `stages[].id === 'closing'` is clear and matches `GAME` schema. |

---

## Spec compliance checklist

| Criterion | Result | Evidence |
|-----------|--------|----------|
| Each finding `t` rendered | ✅ | 8 `.frow .n` nodes; titles match `GAME.findings[].t` |
| Each finding `explanation` rendered | ✅ | 8 `.frow .w` nodes; explanations match `GAME.findings[].explanation` |
| Closing argument from `GAME.stages` | ✅ | `.close` with title **Know it exists first**, 3 dialogue lines, hand **questions?** |
| `showFallback('manual')` acceptance | ✅ | CDP on `http://localhost:5173/` → `fallbackOn: true`, `rowCount: 8` |
| Readable at projector distance | ✅ | Computed title `24px`, explanation `20px` |
| Fallback outside module (module throw safe) | ✅ | Classic script `showFallback` at `index.html:420–465` before `<script type="module">` |
| Pattern count ≥ 1 | ✅ | `Select-String` → **14** |
| No CDN regression | ✅ | Import map `./vendor/three.module.js`; no remote script/font URLs |
| Scope limited to S2-T3 | ✅ | `git diff` — fallback CSS + `showFallback` closing/findings mapping only |

---

## Verification run

```text
Select-String showFallback|explanation|findings\.map|GAME\.findings → 14

Browser CDP (showFallback('manual')):
  fallbackOn: true
  rowCount: 8
  allTitlesPresent: true
  allExplanationsPresent: true
  titlesMatch GAME.findings: true
  explanationsMatch GAME.findings: true
  closeTitle: Know it exists first
  closeLines: 3
  closeHand: questions?
  titleSize: 24px
  explSize: 20px

Titles rendered:
  1. NMAP draws the real map
  2. Something is listening that nobody booked
  3. If they find it first
  4. Burp sits in the middle
  5. Same URL shape, wrong member's order
  6. PII without entering the datacenter
  7. Ask what goes wrong before it does
  8. The breach that does not stay put
```

---

**Recommendation:** **PASS** — proceed to skeptic verifier.
