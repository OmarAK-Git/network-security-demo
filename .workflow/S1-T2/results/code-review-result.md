# S1-T2 Code Review Result

**Task:** S1-T2 — Core loop: player, camera, guided rail stub  
**Reviewer:** code-reviewer (fresh review, no implementer loyalty)  
**Scope reviewed:** `git diff HEAD -- index.html` (+ blast-radius: `vendor/three.module.js` presence, offline import map)  
**Spec / packet:** `.workflow/S1-T2/plan.md`, `.workflow/S1-T2/packets/implementer-packet.md`, `docs/game-plan.md` §S1-T2

---

## Verdict: **PASS**

No blocking bugs found. The diff implements the approved S1-T2 slice: title → world entry, guided CatmullRom rail stub with hold-to-travel, `G` mode toggle, and a live render loop with no hard-freeze path identified. Offline vendor Three and S0 shell (`showFallback`, `webglOK`, `window.GAME`, PORT STRATEGY header) are preserved. Out-of-scope systems (warp `1`–`6`, cards/gems, `R` reset, full `ST`/`ORDER`) are correctly absent.

---

## Critical (blocks)

*None.*

---

## Important (fix before proceeding — non-blocking for S1-T2)

1. **`index.html:551` — `G` toggles mode while title is still visible**  
   `setMode` runs even when `titleShown === true`, so a presenter can flip to free roam before `Space`/`Enter`. Default guided start is still the common path, but pre-start `G` is a footgun.  
   **Fix:** Guard `if (k === 'g' || k === 'G')` with `if (!started || titleShown) return;` (or ignore until `startGame()`).

2. **`index.html:108–116` vs `index.html:552–555` — `H` help toggle has no visible effect**  
   Handler toggles `.on` on `#help`, but CSS never defines `#help.on { display:flex; }` (only `display:none` on `#help`). Help content is unreachable in the UI.  
   **Fix:** Defer to S1-T3 per plan, or add `#help.on { display:flex; }` now if early rehearsal needs it.

3. **`index.html:172` — Stale pre-start terminal copy**  
   Boot line still reads *"shell ready — game loop arrives in Sprint 1"* until `startGame()`. Cosmetic only; does not break acceptance.  
   **Fix:** Replace with a neutral boot line or hide `#term` until start (already `display:none` until start).

---

## Minor (track)

| Location | Note |
|----------|------|
| `index.html:81` | `#title.hidden` uses `opacity:0` only; title layer remains in DOM (acceptable; `pointer-events:none` set). |
| `index.html:503–506` | `say()` replaces terminal text in place; full scroll queue deferred (documented in implementer result). |
| `index.html:461–488` | Guided `tour.lock` while drive keys held at stops is intentional auto-stop (mirror reference), not a freeze. |

---

## Spec compliance checklist

| Criterion | Result | Evidence |
|-----------|--------|----------|
| Title → world (`Space`/`Enter`/click) | ✅ | `startGame()` at `index.html:533–542`; reviewer: Space hides title, shows term/hint |
| Hold Up moves along rail | ✅ | `THREE.CatmullRomCurve3` + `guidedTick()` at `index.html:408–488`; implementer playtest to first stop; code path sound |
| `G` toggles guided ↔ free | ✅ | `setMode()` at `index.html:513–530`; reviewer: `G` updated hint + terminal |
| No hard freeze intent | ✅ | `tick()` always `requestAnimationFrame`; `blur` clears keys/`tour.lock`; movement gated on `started && !titleShown` |
| Offline preserved | ✅ | Import map → `./vendor/three.module.js`; no runtime CDN; system font stacks; `vendor/three.module.js` exists |
| Scope: no warps/cards/gems yet | ✅ | No `ST`/`ORDER`, `warpTo`, card/gem collect logic in diff |

---

## Correctness / security / simplicity

- **Correctness:** Rail stop indexing, `tourPos` interpolation, free-roam collision + world bounds, and camera follow logic are coherent. No concurrency hazards (single-threaded rAF loop).
- **Security:** No new injection surfaces; `showFallback` still uses existing `window.GAME` HTML assembly from S0.
- **Simplicity:** Surgical port structure matches Path A; no speculative abstractions beyond task needs.
- **Tests:** No automated tests (plan: manual 60s playtest). Implementer recorded browser playtest; reviewer independently confirmed title start + `G` toggle via local serve.

---

## Verification run

```text
Select-String -Path .\index.html -Pattern "setMode|guided|free roam|CatmullRom|keydown" | Measure-Object
→ Count: 20 (plan threshold: presence check only)

Reviewer playtest: npx serve -l 5173 → Space (title dismiss) → G (mode flip confirmed)
Implementer playtest: hold ↑ ~6s to first stub stop (recorded in implementer-result.md)
```

---

**Recommendation:** Proceed to skeptic verification (browser hold-to-travel playtest). Address Important items in S1-T3 or a small follow-up if presenter rehearsal needs help overlay pre-warp.
