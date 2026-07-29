# ACME Exposure Hunt — Implementation Plan

Derived from `docs/game-spec.md`. Optimized for a **tomorrow** deadline: vertical slice first, then content, then polish. Degrades gracefully by cutting nice-to-have tasks.

**Format lock:** Mirror [claude-waterloo-game](https://github.com/DisposableByDefault/claude-waterloo-game) engine (single HTML + Three.js stations / guided tour / gems / cards / presenter keys), adapted for ACME content and offline solo demo.

**Reference checkout (read-only):** `%TEMP%\claude-waterloo-game` or re-clone to TEMP — never into this repo.

---

## Conventions

| Field | Meaning |
|-------|---------|
| `id` | Stable task id for autopilot queue |
| `depends_on` | Task ids that must be `done` first |
| `priority` | `must` = ship without these = fail talk; `nice` = cut if timeboxed |
| `code_changing` | Needs code-reviewer after implement |
| `needs_research` | ≥2 viable paths — run researcher first |
| `phase_exit` | Sprint gate — run listed verify commands, then gate model |

Verification on Windows PowerShell. Prefer commands that do not require a global install.

---

## Sprint 0 — Bootstrap runnable shell (offline-first)

### S0-T1 — Vendor Three.js and stub `index.html`
- **priority:** must
- **code_changing:** yes
- **needs_research:** no
- **depends_on:** []
- **description:** Create `index.html` + `vendor/three.module.js` (Three r160, same major as reference). Import map points at `./vendor/three.module.js` only (no unpkg). Stub title `#title`, `#app`, `#card`, `#term`, `#help`, `#fallback`, `#counter`. Comment at top: offline checklist + presenter keys. Do **not** copy the entire reference file blindly — port structure intentionally.
- **acceptance:**
  - `vendor/three.module.js` exists and is non-trivial size
  - `index.html` import map has no `unpkg.com` / `jsdelivr` / Google Fonts URLs
  - Opening the file (or local serve) shows title chrome without console 404 on Three
- **verify:**
  ```powershell
  Test-Path .\vendor\three.module.js
  (Get-Item .\vendor\three.module.js).Length -gt 100000
  Select-String -Path .\index.html -Pattern "unpkg\.com|jsdelivr|fonts\.googleapis" -Quiet; if ($?) { if ((Select-String -Path .\index.html -Pattern "unpkg\.com|jsdelivr|fonts\.googleapis")) { exit 1 } }
  ```

### S0-T2 — WebGL detect + static fallback skeleton
- **priority:** must
- **code_changing:** yes
- **needs_research:** no
- **depends_on:** [S0-T1]
- **description:** Mirror reference `webglOK` / `showFallback`. Fallback must render even if module throws. Populate fallback from `window.GAME` stub (title + placeholder findings list).
- **acceptance:** Forcing fallback (temporary `showFallback('test')` or fake failed WebGL) shows readable ACME title and list container.
- **verify:**
  ```powershell
  Select-String -Path .\index.html -Pattern "showFallback|webglOK|#fallback" | Measure-Object | Select-Object -ExpandProperty Count
  # expect count >= 3
  ```

### S0-GE — Phase exit gate: offline shell
- **type:** phase_exit
- **depends_on:** [S0-T1, S0-T2]
- **priority:** must
- **code_changing:** no
- **description:** Confirm deliverable opens without CDN. Manual: `start .\index.html` OR `npx --yes serve -l 5173 .` and load title screen.
- **verify:**
  ```powershell
  Test-Path .\index.html
  Test-Path .\vendor\three.module.js
  Select-String -Path .\index.html -Pattern "unpkg\.com|fonts\.googleapis" ; if ($LASTEXITCODE -eq 0 -and (Select-String -Path .\index.html -Pattern "unpkg\.com|fonts\.googleapis")) { throw "CDN references remain" }
  ```

---

## Sprint 1 — Vertical slice (playable rail + one stage)

Goal: Presenter can start, walk guided rail, collect **one** gem, open a dialogue card, warp with number keys, reset with `R`. This is the **early playable slice**. If time dies after Sprint 1 + content paste, still better than a polished empty world.

### S1-T1 — Research: port strategy vs rewrite
- **priority:** must
- **code_changing:** no
- **needs_research:** yes (≥2 paths: (A) surgically fork reference HTML and strip meetup bits; (B) rewrite minimal Three scene reusing only patterns/schema)
- **depends_on:** [S0-GE]
- **description:** Researcher compares A vs B for tomorrow deadline. Record decision in a short note at top of `index.html` comment or `docs/` only if needed — prefer comment in `index.html` header. **Recommendation bias:** A if faster to a stable guided rail; B if reference coupling fights offline/solo cuts.
- **acceptance:** Written choice A or B with one paragraph rationale in the HTML header comment.
- **verify:**
  ```powershell
  Select-String -Path .\index.html -Pattern "PORT STRATEGY|port strategy|Path A|Path B" -Quiet
  ```

### S1-T2 — Core loop: player, camera, guided rail stub
- **priority:** must
- **code_changing:** yes
- **needs_research:** no
- **depends_on:** [S1-T1]
- **description:** Implement Clawd-equivalent player (simple low-poly mascot OK), WASD/arrows, guided mode hold-to-travel along a short CatmullRom rail, free roam + `G`, collision basics optional-lite. Title start via `Space`/`Enter`.
- **acceptance:** From title, enter world; hold Up moves along rail; `G` toggles mode; no hard freeze.
- **verify:**
  ```powershell
  Select-String -Path .\index.html -Pattern "setMode|guided|free roam|CatmullRom|keydown" | Measure-Object | Select-Object -ExpandProperty Count
  # manual: 60s playtest by implementer — record PASS in PR/notes
  ```

### S1-T3 — Stations ST/ORDER + warp keys + help
- **priority:** must
- **code_changing:** yes
- **needs_research:** no
- **depends_on:** [S1-T2]
- **description:** Add `ST` with `plaza|nmap|burp|threat|closing`, `ORDER`, number keys `1`–`6`, `Esc`, `H` help panel mirroring reference control table (updated for ACME).
- **acceptance:** Keys `2`–`6` relocate player/camera to section starts; `H` toggles help; `Esc` closes card/help.
- **verify:**
  ```powershell
  Select-String -Path .\index.html -Pattern "const ST|ORDER|case '1'|warpTo|helpEl" | Measure-Object | Select-Object -ExpandProperty Count
  ```

### S1-T4 — Card system + one gem collectible
- **priority:** must
- **code_changing:** yes
- **needs_research:** no
- **depends_on:** [S1-T3]
- **description:** Port `#card` overlay pattern: `B(who,text)`, `SO(text)`, `showCard` / `hideCard`, proximity open. One finding gem using schema `{t,m,c,so}`. Counter `findings 0/8` UI (can show 0/1 until full content). Terminal `say()` line on collect.
- **acceptance:** Walking into gem opens Scout/Analyst dialogue card; counter increments; `Esc` closes.
- **verify:**
  ```powershell
  Select-String -Path .\index.html -Pattern "showCard|collectGem|findings|function B\(|SO\(" | Measure-Object | Select-Object -ExpandProperty Count
  ```

### S1-T5 — Reset key `R`
- **priority:** must
- **code_changing:** yes
- **needs_research:** no
- **depends_on:** [S1-T4]
- **description:** Cold reset: gems restored, counter 0, cards hidden, warp hub, clear visited.
- **acceptance:** After collecting, `R` returns to fresh demo state without reload (reload also OK as backup but `R` required).
- **verify:**
  ```powershell
  Select-String -Path .\index.html -Pattern "key === 'r'|KeyR|cold reset|resetGame" -Quiet
  ```

### S1-GE — Phase exit gate: vertical slice
- **type:** phase_exit
- **depends_on:** [S1-T2, S1-T3, S1-T4, S1-T5]
- **priority:** must
- **code_changing:** no
- **description:** Manual playtest checklist (5 minutes): title → guided move → collect 1 gem → warp `3` → `R` → `H`. No CDN requests in DevTools Network (filter: only `file://` or localhost).
- **verify:**
  ```powershell
  # Automated portion:
  Test-Path .\index.html
  Select-String -Path .\index.html -Pattern "unpkg\.com|fonts\.googleapis" ; if (Select-String -Path .\index.html -Pattern "unpkg\.com|fonts\.googleapis") { throw "CDN refs" }
  Select-String -Path .\index.html -Pattern "collectGem|resetGame|const ST" | Measure-Object | Select-Object -ExpandProperty Count
  # Manual portion (test-runner / human): VERTICAL_SLICE_PLAYTEST=PASS
  ```

---

## Sprint 2 — Full content + full rail (must for talk)

### S2-T1 — Author `window.GAME` content object
- **priority:** must
- **code_changing:** yes (content-only still reviewed lightly)
- **needs_research:** no
- **depends_on:** [S1-GE]
- **description:** Paste all drafted content from `docs/game-spec.md` §6 into `window.GAME` (`title`, `stages`, `findings` length 8). Mark `// EDIT BEFORE THE TALK`. Fallback page reads same object.
- **acceptance:** 3 nmap + 3 burp + 2 threat findings present; plaza/nmap/burp/threat/closing stage cards present; blindSpot strings present on nmap & burp stage cards.
- **verify:**
  ```powershell
  node -e "const fs=require('fs');const h=fs.readFileSync('index.html','utf8'); if(!h.includes('nmap-what-it-does')) process.exit(1); if(!h.includes('burp-idor')) process.exit(1); if(!h.includes('threat-impact')) process.exit(1); if(!h.includes('blindSpot') && !h.includes('blindSpot')) process.exit(1); console.log('content markers ok')"
  ```

### S2-T2 — Place all gems + stage stops on rail
- **priority:** must
- **code_changing:** yes
- **needs_research:** no
- **depends_on:** [S2-T1]
- **description:** Build full guided `STOP_KEYS` for ~10-minute rail per spec §4. Zone dressing light (color tint / simple props) to distinguish NMAP / Burp / Threat. Stage cards trigger at station proximity after gems (or on station pads).
- **acceptance:** Guided tour can reach all 8 gems + plaza + closing without flying into void; counter completes at 8/8.
- **verify:**
  ```powershell
  Select-String -Path .\index.html -Pattern "STOP_KEYS|gem:nmap|gem:burp|gem:threat|collectedCount" | Measure-Object | Select-Object -ExpandProperty Count
  # Manual: full guided run timing aim ≤ 12 min narrating briefly
  ```

### S2-T3 — Fallback page filled from GAME
- **priority:** must
- **code_changing:** yes
- **needs_research:** no
- **depends_on:** [S2-T1]
- **description:** Static fallback lists each finding `t` + `explanation` and closing argument so a GPU failure still supports the talk.
- **acceptance:** `showFallback('manual')` shows all 8 titles and explanations readable at projector distance.
- **verify:**
  ```powershell
  Select-String -Path .\index.html -Pattern "showFallback|explanation|findings\.map|GAME\.findings" | Measure-Object | Select-Object -ExpandProperty Count
  ```

### S2-GE — Phase exit gate: content-complete demo
- **type:** phase_exit
- **depends_on:** [S2-T2, S2-T3]
- **priority:** must
- **code_changing:** no
- **description:** Full dry-run with narration (~10 min). Confirm escalation lines (NMAP blind → Burp; Burp blind → Threat). Confirm `R` between runs. Confirm offline.
- **verify:**
  ```powershell
  node -e "const fs=require('fs');const h=fs.readFileSync('index.html','utf8'); const n=(h.match(/stage:\s*'nmap'/g)||[]).length; const b=(h.match(/stage:\s*'burp'/g)||[]).length; const t=(h.match(/stage:\s*'threat'/g)||[]).length; if(n<3||b<3||t<2){console.error({n,b,t}); process.exit(1)} console.log('stages',{n,b,t})"
  # Manual: DRY_RUN_10MIN=PASS
  ```

---

## Sprint 3 — Polish (nice-to-have; cut in order)

Cut from the **bottom** upward if time runs out. Talk is shippable after S2-GE.

### S3-T1 — Terminal dock + progress sky tint
- **priority:** nice
- **code_changing:** yes
- **needs_research:** no
- **depends_on:** [S2-GE]
- **description:** Collapsible `#term` narration; sky/fog shift warm as stages complete (mirror day→sunset lightly).
- **acceptance:** Terminal shows collect lines; motion respects `prefers-reduced-motion`.
- **verify:**
  ```powershell
  Select-String -Path .\index.html -Pattern "prefers-reduced-motion|#term|progressTarget" -Quiet
  ```

### S3-T2 — Zone props + talkers cast
- **priority:** nice
- **code_changing:** yes
- **needs_research:** no
- **depends_on:** [S2-GE]
- **description:** Simple props: port spikes (NMAP), glass portal rings (Burp), three labeled pads on-site/AWS/Azure (Threat). Sage/sunset talkers at stations.
- **acceptance:** Each zone visually distinct in a screenshot test.
- **verify:** Manual screenshot PASS on three zones.

### S3-T3 — Finale confetti + audio-free juice
- **priority:** nice
- **code_changing:** yes
- **needs_research:** no
- **depends_on:** [S3-T1]
- **description:** Subtle confetti on final threat gem / closing (no sound required — avoid venue audio surprises).
- **acceptance:** Fires once; disabled/damped under reduced motion.
- **verify:**
  ```powershell
  Select-String -Path .\index.html -Pattern "fireConfetti|confetti" -Quiet
  ```

### S3-T4 — Research: file:// vs local serve on presentation laptop
- **priority:** nice
- **code_changing:** no
- **needs_research:** yes
- **depends_on:** [S2-GE]
- **description:** On the **actual** presentation laptop, verify whether `start .\index.html` works with ES modules. If not, document `npx serve` as primary in OPS and pre-cache serve.
- **acceptance:** Written launch line confirmed on target machine.
- **verify:** Manual `LAPTOP_LAUNCH_CONFIRMED=PASS`

### S3-GE — Phase exit gate: polish (optional)
- **type:** phase_exit
- **depends_on:** [S3-T1, S3-T2]  # S3-T3/T4 optional
- **priority:** nice
- **code_changing:** no
- **description:** Only run if polish attempted. Re-run 10-minute dry run; ensure polish did not break reset/warps.
- **verify:**
  ```powershell
  Select-String -Path .\index.html -Pattern "resetGame|collectGem|showFallback" | Measure-Object | Select-Object -ExpandProperty Count
  # Manual: POLISH_DRY_RUN=PASS
  ```

---

## Autopilot queue sketch (machine-translatable)

Execute in order. Skip `nice` if `hours_remaining < 4` after S2-GE.

```json
{
  "implementation_model": "composer-2.5",
  "verification_model": "cursor-grok-4.5-high",
  "gate_model": "claude-opus-5-thinking-high",
  "researcher_policy": "multi_path_opportunity_cost",
  "code_review_policy": "frequent_after_implement",
  "test_runner_policy": "gates_and_major_sections",
  "tasks": [
    { "id": "S0-T1", "title": "Vendor Three.js and stub index.html", "depends_on": [], "priority": "must", "code_changing": true, "needs_research": false },
    { "id": "S0-T2", "title": "WebGL detect + static fallback skeleton", "depends_on": ["S0-T1"], "priority": "must", "code_changing": true, "needs_research": false },
    { "id": "S0-GE", "title": "Gate: offline shell", "depends_on": ["S0-T1", "S0-T2"], "priority": "must", "type": "phase_exit", "code_changing": false, "needs_research": false },
    { "id": "S1-T1", "title": "Research port strategy vs rewrite", "depends_on": ["S0-GE"], "priority": "must", "code_changing": false, "needs_research": true },
    { "id": "S1-T2", "title": "Core loop player camera guided rail", "depends_on": ["S1-T1"], "priority": "must", "code_changing": true, "needs_research": false },
    { "id": "S1-T3", "title": "Stations ST ORDER warp keys help", "depends_on": ["S1-T2"], "priority": "must", "code_changing": true, "needs_research": false },
    { "id": "S1-T4", "title": "Card system + one gem collectible", "depends_on": ["S1-T3"], "priority": "must", "code_changing": true, "needs_research": false },
    { "id": "S1-T5", "title": "Reset key R", "depends_on": ["S1-T4"], "priority": "must", "code_changing": true, "needs_research": false },
    { "id": "S1-GE", "title": "Gate: vertical slice", "depends_on": ["S1-T2", "S1-T3", "S1-T4", "S1-T5"], "priority": "must", "type": "phase_exit", "code_changing": false, "needs_research": false },
    { "id": "S2-T1", "title": "Author window.GAME content object", "depends_on": ["S1-GE"], "priority": "must", "code_changing": true, "needs_research": false },
    { "id": "S2-T2", "title": "Place all gems + stage stops on rail", "depends_on": ["S2-T1"], "priority": "must", "code_changing": true, "needs_research": false },
    { "id": "S2-T3", "title": "Fallback page filled from GAME", "depends_on": ["S2-T1"], "priority": "must", "code_changing": true, "needs_research": false },
    { "id": "S2-GE", "title": "Gate: content-complete demo", "depends_on": ["S2-T2", "S2-T3"], "priority": "must", "type": "phase_exit", "code_changing": false, "needs_research": false },
    { "id": "S3-T1", "title": "Terminal dock + progress sky tint", "depends_on": ["S2-GE"], "priority": "nice", "code_changing": true, "needs_research": false },
    { "id": "S3-T2", "title": "Zone props + talkers cast", "depends_on": ["S2-GE"], "priority": "nice", "code_changing": true, "needs_research": false },
    { "id": "S3-T3", "title": "Finale confetti", "depends_on": ["S3-T1"], "priority": "nice", "code_changing": true, "needs_research": false },
    { "id": "S3-T4", "title": "Research laptop file vs serve launch", "depends_on": ["S2-GE"], "priority": "nice", "code_changing": false, "needs_research": true },
    { "id": "S3-GE", "title": "Gate: polish optional", "depends_on": ["S3-T1", "S3-T2"], "priority": "nice", "type": "phase_exit", "code_changing": false, "needs_research": false }
  ]
}
```

### Dependency graph (summary)

```text
S0-T1 → S0-T2 → S0-GE
                    ↓
                 S1-T1 → S1-T2 → S1-T3 → S1-T4 → S1-T5 → S1-GE
                                                           ↓
                                              S2-T1 → S2-T2 → S2-GE
                                                 ↓       ↑
                                              S2-T3 -----┘
                                                           ↓
                                              ┌────────────┴────────────┐
                                           S3-T1 → S3-T3              S3-T2
                                           S3-T4                      ↓
                                                              S3-GE (optional)
```

**Parallelism:** After S2-T1, `S2-T2` and `S2-T3` may run in parallel. After S2-GE, `S3-T1`, `S3-T2`, `S3-T4` may run in parallel.

---

## Suggested agent routing

| Task pattern | Agent |
|--------------|-------|
| `needs_research: true` | researcher → then implementer |
| `code_changing: true` | implementer → code-reviewer → skeptic-verifier |
| `phase_exit` | test-runner (commands) → gate model |

---

## Timebox guidance (tomorrow)

| If you only have… | Stop after | Audience still gets… |
|-------------------|------------|----------------------|
| ~3 hours | S1-GE + manually narrate from fallback notes | Engine demo + verbal three-pass arc |
| ~5–6 hours | S2-GE | Full 10-minute game |
| ~8+ hours | S3-GE | Juice + laptop launch certainty |

**Do not** start S3 until S2-GE is green.
