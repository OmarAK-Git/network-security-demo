# S1-T5 Code Review Result

**Task:** S1-T5 — Reset key `R`  
**Reviewer:** code-reviewer  
**Scope reviewed:** `index.html` cold reset (`visited`, `resetGame`, `R` keydown, help row)  
**Spec / packet:** `.workflow/S1-T5/plan.md`, `.workflow/S1-T5/packets/implementer-packet.md`, `docs/game-plan.md` §S1-T5, `docs/game-spec.md` §Reset

---

## Verdict: **PASS**

Cold reset is correctly implemented in a focused diff. `resetGame()` restores collectible state, zeroes the counter, hides cards, clears `visited`, and warps to hub without reload. `R` is gated to an active game (started, title dismissed) and documented in the help panel. S1-T3/T4 behavior is preserved.

---

## Critical

*None.*

---

## Important (non-blocking)

1. **`index.html:722–737` — `visited` is write-only today** — Populated in `arriveStop` and `warpTo`, cleared in `resetGame`, but no reader yet. Matches reference scaffolding and spec; future station/gating logic can consume it without changing reset semantics.

2. **`index.html:736–737` — Terminal message overwrite** — `warpHub()` emits hub copy, then `resetGame()` overwrites with `cold reset — gems restored, counter 0`. Intentional and presenter-friendly; not a bug.

3. **Browser collect→reset→re-collect not re-verified in this review** — Static review confirms reset restores `taken`, visibility, scale, halo opacity, and shadow so proximity collect can fire again. Skeptic verifier should run the manual smoke from `implementer-result.md` (collect → `R` → walk gem → counter `1/8` again).

---

## Minor (track)

| Location | Note |
|----------|------|
| `index.html:722–736` | `hideCard()` called in both `resetGame()` and `warpHub()` — harmless redundancy. |
| `index.html:664–667` | `hideCard()` does not clear `#cardbody` innerHTML — card is visually hidden; same pattern as S1-T4. |
| `index.html:803–806` | Verify regex expects `key === 'r'`; handler uses `k === 'r' \|\| k === 'R'` — plan `Select-String` still passes via `cold reset` / `resetGame`. |
| `index.html:33` header | `R` cold reset was documented pre-S1-T5; help row now matches — S1-T4 deferred item resolved. |

---

## Spec compliance checklist

| Criterion | Result | Evidence |
|-----------|--------|----------|
| Gems restored (flags, meshes, halo, shadow) | ✅ | `resetGame` loop: `taken=false`, `popT=0`, `visible=true`, `scale.setScalar(1)`, halo `opacity=0.7` at `722–735` |
| Counter 0 | ✅ | `collectedCount = 0`; `#cnum` → `'0'` at `724–725` |
| Cards hidden | ✅ | `hideCard()` first in `resetGame`; removes `#card.on` / `cardOwner` at `664–667`, `723` |
| Warp hub | ✅ | `warpHub()` at end of `resetGame` — hub position, camera yaw/pitch/dist, guided `tour.s = stopS[0]` at `711–720`, `736` |
| Clear visited | ✅ | `visited` Set at `528`; `visited.clear()` at `726`; populated at `594`, `692` |
| `R` without reload | ✅ | `keydown` handler `803–806` calls `resetGame()`; no `location.reload` |
| Gated to active play | ✅ | `if(!started \|\| titleShown) return` at `804` |
| Help documents `R` | ✅ | Help table row at `234` |
| Scope / offline preserved | ✅ | Only `index.html` changed; no CDN refs; S1-T3 warps/Esc and S1-T4 collect/card paths intact |

---

## Verification run

```text
Select-String -Pattern "key === 'r'|KeyR|cold reset|resetGame" -Quiet → True

Select-String -Pattern "resetGame|visited\.clear|function resetGame":
  index.html:722:function resetGame(){
  index.html:726:  visited.clear();
  index.html:805:    resetGame();

Git diff (S1-T5 scope): +visited, +resetGame, +R handler, +help row, +visited.add in arriveStop/warpTo — no unrelated churn

Hub (0,8) → gem (3.5,11.5) distance: ~4.95 m (collect radius 2.6 m) — reset at hub will not instant re-collect
CDN grep: 0
```

---

**Recommendation:** **PASS** — proceed to skeptic verifier for live collect → `R` → re-collect and help-panel `R` row check.
