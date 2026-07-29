# Workflow Plan — S0-T1

## Goal

Create the offline-first static shell with a local Three.js r160 module.

## Success Criteria

- [ ] vendor/three.module.js exists and is non-trivial size (>100KB).
- [ ] index.html import map has no unpkg.com, jsdelivr, or Google Fonts URLs.
- [ ] Opening the file or local serve shows title chrome without a console 404 on Three.

## Constraints

- Stay within scope and `files_allowed`: `index.html`, `vendor/`.
- Treat `docs/game-spec.md` and `docs/game-plan.md` as the source of truth.
- Do not claim completion without fresh verifier evidence.
- Verification is task-scoped.
- Three.js download is pre-approved; do not npm-install into the repo or create package.json.

## Risks

| Risk | Approval required | Mitigation |
| --- | --- | --- |
| Three.js download fails | no (pre-approved) | Retry unpkg or npm pack extract |
| Accidental CDN/font refs | no | Verifier greps for unpkg/jsdelivr/googleapis |

## Agent Plan

- Researcher: **skipped** — single approved path (vendor Three r160 + stub shell); no ≥2 viable paths for this item.
- Implementer: required (`composer-2.5`).
- Code reviewer: required after code-changing implementation (`frequent_after_implement`).
- Skeptic verifier: required (`cursor-grok-4.5-high`, fresh context).
- Test runner: skipped — not a phase gate.

## Work Packets

| ID | Objective | Ownership | Status |
| --- | --- | --- | --- |
| 01-research | Resolve meaningful path choices when triggered | researcher | skipped |
| 02-implementation | Vendor Three + stub index.html | implementer | pending |
| 03-review | Review code-changing diff | code-reviewer | pending |
| 04-verify | Task-scoped verification | skeptic-verifier | pending |

## Verification

| Check | Command | Required | Status |
| --- | --- | --- | --- |
| Vendor exists | `Test-Path .\vendor\three.module.js` | yes | pending |
| Size >100KB | `(Get-Item .\vendor\three.module.js).Length -gt 100000` | yes | pending |
| No CDN refs | Select-String unpkg/jsdelivr/googleapis must find none | yes | pending |
| Title chrome | Manual/browser: title without Three 404 | yes | pending |
