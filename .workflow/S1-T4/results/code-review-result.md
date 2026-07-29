# S1-T4 Code Review Result

**Task:** S1-T4 — Card system + one gem collectible  
**Reviewer:** code-reviewer  
**Scope reviewed:** `index.html` card overlay (`B`/`SO`/`showCard`/`hideCard`), one `FINDINGS` gem, proximity collect, counter HUD, Esc wiring  
**Spec / packet:** `.workflow/S1-T4/plan.md`, `.workflow/S1-T4/packets/implementer-packet.md`, `docs/game-plan.md` §S1-T4

---

## Verdict: **PASS**

Card system and single-gem collect path are correctly wired. Proximity triggers `collectGem` → Scout/Analyst dialogue card, counter increment, terminal `say()`, and Esc closes via `cardOwner`. One gem only; offline constraints preserved.

---

## Critical

*None.*

---

## Important (non-blocking)

1. **`index.html:833–866` — Movement continues while card is open** — Acceptable for S1-T4 acceptance (not required to pause). Consider freezing player input while `cardOwner` is set in a later polish pass so presenters do not drift during narration.

2. **`index.html:40` (header comment) — `R` cold reset documented but not implemented** — Correctly deferred to S1-T5; help overlay does not advertise `R`, so no presenter-facing mismatch. Track for S1-T5.

3. **Browser walk-in not re-verified in this review** — Automated key/walk simulation did not reach the gem (camera-relative free-roam + synthetic keys). Static review confirms spawn→gem distance ~4.95 m with collect radius 2.6 m and no plaza collider blocking `(3.5, 11.5)`. Skeptic verifier should run the manual smoke from `implementer-result.md`.

---

## Minor (track)

| Location | Note |
|----------|------|
| `index.html:493–494` | `counterEl.style.display = 'block'` in `collectGem` is redundant with `startGame` — harmless. |
| `index.html:447–455` vs `window.GAME.findings` | Runtime `FINDINGS` array drives the gem; `window.GAME` stub unchanged — expected until S2-T1 content paste. |
| `index.html:471–485` | `FINDINGS.forEach` with fixed `(3.5, 11.5)` — ready for multi-gem expansion in S2 without S1-T4 scope creep. |

---

## Spec compliance checklist

| Criterion | Result | Evidence |
|-----------|--------|----------|
| `#card` overlay: `B`, `SO`, `showCard`, `hideCard` | ✅ | `index.html:103–138`, `643–664` |
| Schema `{t,m,c,so}` on one finding | ✅ | `index.html:447–455` |
| One gem only | ✅ | Single `FINDINGS` entry; one `collectibles.push` |
| Walk into gem → Scout/Analyst dialogue | ✅ | `collectGem` → `gemCardHTML` → `B('scout'…)` + `B('analyst'…)` at `488–496`, `646–650` |
| Counter increments (`findings N/8`) | ✅ | `#counter` / `#cnum`; `collectedCount++` at `492–494`; shown on start at `756` |
| Terminal `say()` on collect | ✅ | `say('collected: ' + c.F.t)` at `496` |
| `Esc` closes card | ✅ | `cardOwner` set in `showCard`; `hideCard()` on Escape at `774–777` |
| Proximity collect | ✅ | `collectTick` distance `< 2.6` at `511–512`; called from rAF at `897` |
| Offline preserved | ✅ | Local import map `./vendor/three.module.js`; halo via canvas texture; CDN grep `0` |
| S1-T3 rail/warp/help preserved | ✅ | `ST`/`ORDER`/`warpTo`/help/Esc chain intact |

---

## Verification run

```text
Select-String showCard|collectGem|findings|B(|SO( → Count: 16  (plan expects ≥ hit)

FINDINGS entries: 1
collectibles.push calls: 1
Spawn (0,8) → gem (3.5,11.5) distance: 4.95 m (collect radius 2.6 m)
CDN/runtime URL grep (excl. w3.org/svg comment): 0

Browser (http://localhost:5173):
  Space → game start, counter visible 0/8
  G → free roam mode message
  Synthetic walk did not trigger collect (automation limitation)
  Esc/cardOwner path: wired in keydown handler (static)
```

---

**Recommendation:** **PASS** — proceed to skeptic verifier for manual walk-into-gem, counter `1/8`, dialogue content, and Esc close.
