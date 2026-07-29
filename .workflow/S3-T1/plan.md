# Workflow Plan — S3-T1

## Goal

Add lightweight narration and visual progression polish.

## Success Criteria

- [ ] Collapsible `#term` narration dock
- [ ] Sky/fog shifts warmer as stages complete (`progressTarget`)
- [ ] Motion respects `prefers-reduced-motion`
- [ ] Terminal shows collect lines via existing `say()`

## Constraints

- Stay within scope and `files_allowed`: `index.html` only.
- Do not break reset/warps/cards.
- Opus unavailable; verification uses Grok.

## Risks

| Risk | Approval required | Mitigation |
| --- | --- | --- |
| Sky lerp fights fog color | no | Keep subtle day→sunset; clamp progress 0..1 |
| Collapse UX hides narration mid-talk | no | Default expanded; click bar to collapse |

## Agent Plan

- Researcher: skipped — single clear path, no fork.
- Implementer: required (`composer-2.5`).
- Code reviewer: required after code change.
- Skeptic verifier: required (`cursor-grok-4.5-high`).
- Test runner: skipped — not a gate.

## Work Packets

| ID | Objective | Ownership | Status |
| --- | --- | --- | --- |
| 01-research | skipped | researcher | skipped |
| 02-implementation | Collapsible term + progress sky/fog | implementer | pending |
| 03-review | Review diff | code-reviewer | pending |
| 04-verify | Task-scoped verify | skeptic-verifier | pending |

## Verification

| Check | Command | Required | Status |
| --- | --- | --- | --- |
| Markers | `Select-String -Path .\index.html -Pattern "prefers-reduced-motion\|#term\|progressTarget" -Quiet` | yes | pending |
