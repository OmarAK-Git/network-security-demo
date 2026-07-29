# S1-GE Gate Verdict — Vertical Slice

**Judge:** phase-exit gate judge (claude-opus-5-thinking-high)
**Scope:** independent adjudication of the Sprint 1 phase-exit gate. No app code modified, queue not updated.

## Acceptance restated

From `docs/game-plan.md` S1-GE: five-minute playtest checklist — title → guided move → collect 1 gem → warp `3` → `R` → `H` — with no CDN requests.

## Independent static spot-check

| Check | Method | Result |
|-------|--------|--------|
| No CDN references | `rg -i "unpkg\|jsdelivr\|cdnjs\|fonts\.googleapis\|fonts\.gstatic\|esm\.sh\|skypack\|https?://" index.html` | Only match is the SVG XML namespace inside a `data:` favicon URI. No network-fetching URL. **PASS** |
| `collectGem` present | `rg -n` | line 489 (called at 513) **PASS** |
| `resetGame` present | `rg -n` | line 722 (called at 805) **PASS** |
| `const ST` present | `rg -n` | line 520 **PASS** |
| Three.js vendored | importmap + filesystem | `"three": "./vendor/three.module.js"`; `vendor/three.module.js` present, 1,272,972 bytes **PASS** |
| Static fallback retained | DOM probe | `#fallback` present **PASS** |
| Keybindings wired | `index.html` 782–811 | Space/Enter start, `H` help toggle, `G` mode, `R` reset, `3` → `warpTo('nmap')` **PASS** |

## Independent browser re-run (`http://localhost:5173/`)

Live re-run in a real Chromium tab, not a replay of the test-runner's evidence.

| # | Checklist step | Observed signal | Result |
|---|----------------|-----------------|--------|
| 0 | Clean boot | `__worldBooted=true`, canvas present, `__THREE__="160"` | PASS |
| 1 | Title screen | Title renders; Space hides `#title` (`hidden`), hint → `mode · guided tour` | PASS |
| 2 | Guided move | Held `W`; terminal advanced to `stop: the NMAP sweep` | PASS |
| 3 | Collect one gem | `#cnum` 0 → 1; terminal `collected: NMAP draws the real map`; card opened; HUD `findings 1/8` | PASS |
| 4 | Warp `3` | Terminal `warp: the NMAP sweep` | PASS |
| 5 | `R` cold reset | `#cnum` → 0; terminal `cold reset — gems restored, counter 0`; gem visibly restored in world | PASS |
| 6 | `H` help | Overlay toggles on then off; full keybinding panel renders | PASS |

### Network evidence (the load-bearing offline check)

`performance.getEntriesByType('resource')` on a fresh reload returned exactly:

```
http://localhost:5173/vendor/three.module.js
```

Resources not on `location.origin` and not `data:` — **empty array**, both mid-session and after reload. No `unpkg`, `jsdelivr`, `cdnjs`, or Google Fonts request occurred. Offline-first constraint holds at runtime, not just in source.

## Notes and non-blocking observations

- **`findings 0/8` with one gem in `FINDINGS`.** `TOTAL_FINDINGS = 8` (line 644) while `FINDINGS` has one entry (line 448). This is **explicitly in scope** for Sprint 1: S1-T4 specifies "One finding gem" and "Counter `findings 0/8` UI (can show 0/1 until full content)". Remaining seven arrive in S2-T1. Not a gate defect.
- **Test-runner corroboration.** Its claims reproduced independently on a live run; the 7/7 playtest result and CDN-free finding both hold. No discrepancy found.
- **Testing artifact, not an app bug.** Free-roam movement is camera-relative and `camYaw` auto-rotates behind the movement vector (line 896), which curves a held diagonal. Reaching the gem required using the 2.2s post-drag suppression window (line 895) to hold a straight heading. This is normal behavior under a human's mouse-plus-keyboard control and did not impede the checklist.
- **Sparse world away from the plaza.** Stations beyond the plaza are visually bare. Expected before S2-T2 / S3-T2; out of scope here.

## Conclusion

Every element of the S1-GE checklist was independently reproduced end to end against a live build, and the no-CDN requirement is confirmed by actual runtime network evidence rather than source inspection alone. The single deviation from a "finished" appearance — one gem against a `/8` counter — is the planned Sprint 1 state, not a defect.

GATE_VERDICT: PASS
