# Skeptic Verifier Result — S0-T2

**Verdict: PASS** (claim survives)

## Claim under test
S0-T2 is complete — WebGL detect + static fallback skeleton meets acceptance: forcing fallback with `showFallback('test')` or a failed WebGL check shows a readable ACME title and findings list container.

## Evidence gathered (fresh; not from implementer transcript)

### 1. Pattern count command
```powershell
cd C:\Users\oalan\bilal-presentation
Select-String -Path .\index.html -Pattern "showFallback|webglOK|#fallback" | Measure-Object | Select-Object -ExpandProperty Count
```
**Result: 20** (expect ≥ 3). Matches include `#fallback` CSS, `window.showFallback`, `webglOK()`, and `if(!webglOK()){ window.showFallback(...) }`.

### 2. Source inspection (`index.html`)
- `#fallback` container at L158; CSS `#fallback` / `#fallback.on` at L99–103 (fixed overlay, `z-index:90`).
- `window.showFallback` at L184–207 builds ACME `h1` + `#fallback-findings` rows from `window.GAME`.
- `webglOK()` at L214–219; failure path calls `showFallback('WebGL unavailable')` at L220.
- 8s boot watchdog also calls `showFallback` if `__worldBooted` stays false (L208).

### 3. Browser force `showFallback('test')`
- Serve already on `http://localhost:5173/`.
- Navigated fresh, then CDP `Runtime.evaluate`: `window.showFallback('test')`.
- Returned after-state:
  - `fallbackOn: true`, `display: "block"`, `zIndex: "90"`
  - `h1Text: "ACME Exposure Hunt"`
  - `hasFindingsContainer: true`, `rowCount: 8`
  - `whyText: "static mode (test). the playable world needs WebGL and local Three.js."`
- Accessibility snapshot on `#fallback` showed headings **ACME Exposure Hunt** and **findings**.
- Screenshot confirmed readable ACME title, findings list 01–08, and static-mode reason `(test)`.

### 4. Adversarial checks considered
- Pattern count alone is weak; browser force was required and done.
- Acceptance is OR (`showFallback('test')` **or** failed WebGL). Forced `showFallback('test')` path verified; WebGL-fail path present in source (L220) but not hardware-forced.
- Early-return when `#fallback` already has `.on` (L186) does not block the acceptance path on a fresh page.
- Stub finding copy is in-scope for S0-T2 skeleton; out of scope for Sprint 1+.

## Strongest reason for PASS
Forced `showFallback('test')` on the live page produced a visible `#fallback.on` overlay with readable **ACME Exposure Hunt** title and a populated `#fallback-findings` list (8 rows), matching acceptance.

## Out of scope (not used to fail)
Sprint 1+ gameplay, full findings copy, queue updates, app code changes.
