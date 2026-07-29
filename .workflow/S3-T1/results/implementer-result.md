# S3-T1 Implementer Result

## What changed (`index.html` only)

### 1. Collapsible `#term` narration dock
- **HTML:** Bar now has `role="button"`, `aria-expanded`, `aria-controls="tlines"`, a `.term-path` span, and a `.term-chev` (▾) cue.
- **CSS:** Bar is clickable (`cursor:pointer`). Collapsed state hides `.lines` via `max-height`/`opacity`. Chevron rotates −90° when collapsed. Cream/coral palette only.
- **JS:** `toggleTerm()` toggles `#term.collapsed` on bar click or Enter/Space. `say()` unchanged — still writes to `#tlines`.

### 2. Sky/fog warmer as findings are collected
- **`progressTarget`** (0..1) set in `collectGem()` as `collectedCount / TOTAL_FINDINGS`.
- **`progress`** lerps toward `progressTarget` each frame via `applySkyProgress()` (sky shader `top`/`bottom` uniforms + `scene.fog.color`).
- Warm palette: cream → peach/sunset (`#fde8c4` / `#e8945a` sky, `#e4a872` fog).
- **`resetGame()`** sets `progressTarget` and `progress` to 0 and snaps sky/fog to base colors.

### 3. `prefers-reduced-motion`
- Existing `@media (prefers-reduced-motion: reduce)` extended to disable `#term` chevron/lines CSS transitions.
- Existing `RM` flag: when true, `progress` snaps to `progressTarget` each frame (no animated lerp).

## How to verify

1. **Static grep (acceptance):**
   ```powershell
   Select-String -Path index.html -Pattern "prefers-reduced-motion|#term|progressTarget"
   ```
   Expect matches for `#term` CSS, `progressTarget` assignments, and reduced-motion rules.

2. **Terminal dock:**
   - `start .\index.html` (or serve fallback).
   - Start game — `#term` appears bottom-left.
   - Collect a gem — `say()` line shows `collected: …` in `.lines`.
   - Click bar — lines collapse; chevron rotates; click again to expand.

3. **Sky progression:**
   - Collect gems — sky gradient and fog shift subtly warmer over time.
   - Press reset key (`R` per help) — sky/fog return to cool cream baseline.

4. **Reduced motion:** Enable OS “reduce motion”, reload — sky snaps per collection (no smooth drift); term collapse has no CSS transition.

## Risks / notes

- `TOTAL_FINDINGS` is referenced in `collectGem()` before its `const` declaration in source order; safe at runtime because `collectGem` only runs after module init.
- Sky warmth is subtle by design; full warm tint only at 8/8 findings.
- Collapsed terminal still occupies bar height; narration text remains in DOM (only visually hidden).
