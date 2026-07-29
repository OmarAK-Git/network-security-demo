# Gate Verdict — S0-GE (Sprint 0 phase exit: offline shell)

**Judge:** phase-exit gate judge (claude-opus-5-thinking-high)
**Date:** 2026-07-29
**CWD:** C:\Users\oalan\bilal-presentation
**Acceptance:** The title screen loads from local files with local Three.js and no CDN dependency.
**Depends on:** S0-T1 (verifier PASS), S0-T2 (verifier PASS)

---

## 1. Evidence reviewed

### Documents read
- `.workflow/S0-GE/packets/gate-verdict-packet.md`
- `.workflow/S0-GE/results/test-runner-result.md` — overall **PASS** (5/5 checks)
- `.workflow/S0-T1/results/verifier-result.md` — **PASS**
- `.workflow/S0-T2/results/verifier-result.md` — **PASS**
- `docs/game-plan.md` §S0-GE — manual check defined as `start .\index.html` **OR** `npx --yes serve -l 5173 .`

### Independent evidence gathered by this judge
Reported task/test-runner results were treated as claims, not proof. All of the
following was re-collected first-hand.

**Artifact existence and integrity**

| Check | Command / method | Result |
|-------|------------------|--------|
| `index.html` exists | `Get-Item .\index.html` | 13,011 bytes, mtime 2026-07-29 13:05:22 |
| `vendor/three.module.js` exists | `Get-Item .\vendor\three.module.js` | 1,272,972 bytes, mtime 2026-07-29 12:59:33 |
| Vendor is real Three.js r160 | file header read | `Copyright 2010-2023 Three.js Authors` / `const REVISION = '160';` — not a stub |
| Vendor is self-contained | `Select-String "^\s*(import\|export)\s+.*from ['\"]"` | **0** matches — bundle has no external module edges |

**CDN / remote-origin audit (broader than the packet's pattern)**

- Grep of `index.html` for `https?://|unpkg|jsdelivr|cdnjs|googleapis|gstatic|skypack|esm\.sh|cdn\.` (case-insensitive)
  returned exactly **one** hit: line 26, the `<link rel="icon">` `data:image/svg+xml` favicon, whose only
  URL is the inert SVG namespace literal `http://www.w3.org/2000/svg` inside a data URI. **Not a network fetch.**
- Grep of `vendor/three.module.js` for `https?://` returned 46 hits after excluding spec/vendor domains.
  Each was manually listed and inspected: all 46 are source-comment citations
  (Wikipedia, StackOverflow, euclideanspace.com, PDF papers, etc.). **Zero runtime fetches.**
- Fonts are system stacks only (`ui-monospace, Consolas`, `system-ui, "Segoe UI"`, `Georgia`) — no webfont request.
- Import map (`index.html:119-125`) resolves `"three"` to `"./vendor/three.module.js"` and nothing else.

**Live load — the decisive check**

Served via the existing local `serve` instance (the plan-sanctioned manual path):

- `GET http://localhost:5173/` → **200**
- `GET http://localhost:5173/vendor/three.module.js` → **200**, 1,272,972 bytes
- Loaded the page in a real browser and enumerated `performance.getEntriesByType('resource')`:

```json
{
  "origin": "http://localhost:5173",
  "resources": ["http://localhost:5173/vendor/three.module.js"],
  "remoteResources": [],
  "worldBooted": true,
  "canvasCount": 1,
  "titleVisible": true,
  "titleText": "ACME Exposure Hunt",
  "pressText": "Press SPACE or ENTER to start",
  "fallbackOn": false
}
```

The complete subresource set for a full page load is a **single same-origin request** for the
vendored Three.js bundle. `remoteResources` is empty — this is direct runtime proof of no CDN
dependency, stronger than the static pattern grep the packet asked for.

- Screenshot confirmed the rendered title screen: coral `ACME` + `Exposure Hunt` wordmark, boot-caret
  chrome line, `three passes · NMAP · Burp · Threat Modeling`, the italic theme line, and the blinking
  `Press SPACE or ENTER to start` prompt, drawn over the live WebGL cream ground plane.
- `window.__worldBooted === true` with one `<canvas>` under `#app` proves the ES module import
  actually resolved and `THREE.WebGLRenderer` constructed — the title screen is backed by working
  local Three.js, not merely static HTML that happens to render.

**Dependency regression check (S0-T2 still intact in the current file)**

Forced `window.showFallback('gate-check')` on the live page:
`{ on: true, h1: "ACME Exposure Hunt", rows: 8, remoteAfter: 0 }` — the static fallback still
produces a readable ACME title and an 8-row findings list, and triggering it fetches nothing remote.
`index.html` was modified at 13:05, after some upstream verification, so this re-check confirms no
regression was introduced by the later edit.

---

## 2. Acceptance criteria

| # | Criterion | Verdict | Basis |
|---|-----------|---------|-------|
| AC1 | Title screen loads | **PASS** | Live load: `titleVisible: true`, full ACME title chrome and start prompt rendered; screenshot confirms |
| AC2 | Loads from local files | **PASS** | Only subresource is same-origin `./vendor/three.module.js`; `remoteResources: []` |
| AC3 | Uses local Three.js | **PASS** | Import map → `./vendor/three.module.js`; genuine r160, 1.27 MB, 0 external module edges; `__worldBooted: true` with a live WebGL canvas |
| AC4 | No CDN dependency | **PASS** | Broad grep clean in HTML (only inert SVG-namespace literal in a data URI) and in vendor (46 comment citations only); runtime resource list has zero remote origins |
| AC5 | Depends_on satisfied (S0-T1, S0-T2) | **PASS** | Both task verifiers PASS; S0-T2 fallback re-verified live post-edit |

**All five criteria PASS.**

---

## 3. Residual risks (noted, not gate-failing)

1. **`file://` path unverified.** `docs/game-plan.md` offers `start .\index.html` **OR** the local serve,
   and the serve path was verified end-to-end, so acceptance is met. But Chrome blocks ES-module loading
   over `file://` (opaque `null` origin), so double-clicking `index.html` will very likely render the
   title screen while the Three.js import fails, leaving the 8-second watchdog to swap in the static
   fallback. This judge could not test `file://` directly (the browser tool refuses `file://` URLs).
   **Presentation-day recommendation:** drive the talk from `npx --yes serve -l 5173 .`, and confirm that
   command runs from cache offline before the session. This belongs in `OPS.md`, not in this gate.
2. **Fallback content is stub copy.** Placeholder findings are correct for Sprint 0 and scheduled for S2-T1.
3. **`npx serve` may need a one-time network fetch** if the package is not already cached — a delivery-day
   logistics item, not an `index.html` CDN dependency.

None of these contradict the S0-GE acceptance criterion.

---

## 4. Rationale

Sprint 0's gate asks one narrow question — does the shell come up entirely from local files with local
Three.js and no CDN — and the runtime evidence answers it unambiguously. Rather than rely on the
test-runner's pattern greps, I loaded the page in a real browser and enumerated every resource the
document fetched: exactly one same-origin request for `vendor/three.module.js`, with an empty remote
list, while `window.__worldBooted` flipped true and a WebGL canvas mounted under `#app`. That single
observation simultaneously establishes local-only loading, a functioning local Three.js import, and the
absence of any CDN edge, and it is corroborated statically by a self-contained genuine r160 bundle with
zero external module edges, an import map pointing only at the vendored path, system-font-only styling,
and a broadened CDN grep whose sole hits are an inert SVG-namespace literal inside a data-URI favicon and
46 documentation comments inside the Three.js source. I also re-forced the S0-T2 static fallback on the
live page because `index.html` was edited after the upstream task verification, and it still renders the
ACME title with an 8-row findings list without touching the network. The one open item — that
double-clicking `index.html` over `file://` will likely fall back to static mode because Chrome refuses
ES modules from an opaque origin — is explicitly not disqualifying, since the plan defines the manual
check as `start .\index.html` **OR** `npx --yes serve -l 5173 .` and the serve path passed end-to-end;
it is recorded above as an operational note for presentation day. Sprint 0 is clear to close and S1-T1
is unblocked.

GATE_VERDICT: PASS
