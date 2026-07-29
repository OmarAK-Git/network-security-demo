# S1-T5 Skeptic Verifier Result

**Task:** S1-T5 — After collecting, R returns to fresh demo state without reload  
**Verifier:** skeptic-verifier (`cursor-grok-4.5-high`)  
**Claim:** Cold reset via `R` restores gems, counter, cards, and hub position without page reload; gem can be re-collected.

---

## Verdict: **PASS**

---

## Checks run

### 1. Pattern gate (required)

```powershell
Select-String -Path .\index.html -Pattern "key === 'r'|KeyR|cold reset|resetGame" -Quiet
```

**Result:** `True`

Hits include help copy (`cold reset`), `function resetGame()`, and `R` keydown calling `resetGame()` (handler is `k === 'r' || k === 'R'`, not literal `key === 'r'` / `KeyR`).

### 2. Browser playtest — `http://localhost:5173/`

| Step | Action | Observed |
|------|--------|----------|
| 1 | Space start → free roam → walk into gem | `#cnum` → `1`, card on, `tlines`: `collected: NMAP draws the real map` (findings **1/8**) |
| 2 | Press `R` (no navigation/reload) | `#cnum` → `0`, card off, `tlines`: `cold reset — gems restored, counter 0` |
| 3 | Walk into gem again | `#cnum` → `1`, card on, same collect message — re-collect works |

Evidence captured in-session via DOM state before/after `R` and after re-collect; screenshot after re-collect shows findings **1/8** and finding card.

No `index.html` / app code changes. Queue not updated.

---

## Skeptic notes

- First collect and re-collect both succeeded after `R` in the same document session (reload not required).
- `resetGame()` overwrites `warpHub()`’s hub line with the cold-reset terminal message; hub warp still runs (code + counter/card/gem restore confirmed in play).
- Pattern regex does not match the exact `key === 'r'` string; gate still passes on `cold reset` / `resetGame`.
