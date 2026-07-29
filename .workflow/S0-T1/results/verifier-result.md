# Skeptic Verifier Result — S0-T1

**Claim:** S0-T1 is complete: offline-first static shell with local Three.js r160 exists and meets all acceptance criteria.

**Verifier stance:** Adversarial; fresh evidence only. Implementer/code-review transcripts ignored as proof.

**Scope note:** Task-scoped. Missing WebGL fallback (S0-T2) and game loop (Sprint 1) are out of scope and not used to fail.

---

## AC1 — `vendor/three.module.js` exists and is non-trivial size

**Verdict: PASS**

Evidence:
- `Test-Path .\vendor\three.module.js` → `True`
- `(Get-Item .\vendor\three.module.js).Length` → `1272972` bytes
- `Length -gt 100000` → `True`
- File header: `const REVISION = '160';` (Three.js r160, not a stub)

---

## AC2 — `index.html` import map has no unpkg.com, jsdelivr, or Google Fonts URLs

**Verdict: PASS**

Evidence:
- `Select-String -Path .\index.html -Pattern "unpkg\.com|jsdelivr|fonts\.googleapis"` → no matches (`NO_MATCHES`)
- Broader grep for `unpkg.com|jsdelivr|fonts.googleapis|cdn.|googleapis|gstatic` in `index.html` → no matches
- Import map at `index.html:104-109`:

```json
{
  "imports": {
    "three": "./vendor/three.module.js"
  }
}
```

- Stub elements present: `#title`, `#app`, `#card`, `#term`, `#help`, `#fallback`, `#counter` (lines 114–143)

---

## AC3 — Opening file or local serve shows title chrome without a console 404 on Three

**Verdict: PASS**

Evidence:
- Existing local serve at `http://localhost:5173` (`npx --yes serve -l 5173 .`)
- `GET /` → HTTP **200**; body includes `#title` chrome (`ACME Exposure Hunt`, boot caret line, Press SPACE/ENTER)
- `GET /vendor/three.module.js` → HTTP **200**, `Content-Length`/`RawContentLength` = `1272972`, body starts with `REVISION = '160'`
- Import path in page matches served asset (`./vendor/three.module.js`), so module resolution cannot 404 for Three when served this way
- No browser MCP available for DevTools console capture; HTTP 200 on the exact import-map target is the strongest available substitute and is sufficient for this AC under task scope

Title chrome snippet (served HTML):
```html
<div id="title">
  <div class="inner">
    <div class="tchrome">~/acme-exposure-hunt $ ./boot …</div>
    <h1><span class="cc">ACME</span> Exposure Hunt</h1>
    …
    <div class="press">Press SPACE or ENTER to start…</div>
  </div>
</div>
```

---

## Commands run + outputs

```powershell
Test-Path .\vendor\three.module.js
# True

(Get-Item .\vendor\three.module.js).Length
# 1272972

(Get-Item .\vendor\three.module.js).Length -gt 100000
# True

Select-String -Path .\index.html -Pattern "unpkg\.com|jsdelivr|fonts\.googleapis"
# (no output / NO_MATCHES)

# Live serve checks
Invoke-WebRequest http://localhost:5173/                 # StatusCode 200
Invoke-WebRequest http://localhost:5173/vendor/three.module.js  # StatusCode 200, len 1272972
```

Also inspected:
- `vendor/three.module.js` first lines → `REVISION = '160'`
- `index.html` for import map + stub IDs (all seven found)

---

## Attempted refutations

| Attack | Result |
|--------|--------|
| Vendor file missing or tiny stub | Refuted — 1.27MB, REVISION 160 |
| Hidden CDN / Google Fonts in HTML | Refuted — pattern search empty |
| Import map points elsewhere | Refuted — `"three": "./vendor/three.module.js"` |
| Serve 404 on Three | Refuted — HTTP 200 on vendor path |
| Title chrome absent | Refuted — `#title` with ACME chrome in served HTML |
| Fail for empty `#fallback` | Out of scope (S0-T2) — ignored |

---

## Final verdict

**PASS** (claim **survives**)

**Strongest reason:** Local Three.js r160 (~1.27MB) is vendored, import-mapped without CDN/Fonts URLs, and localhost:5173 serves both title chrome and `./vendor/three.module.js` with HTTP 200.
