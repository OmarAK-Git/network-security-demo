# Workflow Plan — S0-T2

## Goal

Provide a readable static fallback when WebGL or module startup fails.

## Success Criteria

- [ ] Forcing fallback with showFallback('test') or a failed WebGL check shows a readable ACME title and findings list container.

## Constraints

- Stay within `files_allowed`: `index.html` only.
- Task-scoped verification.
- Mirror reference webglOK / showFallback; fallback must render even if module throws.
- Populate from window.GAME stub (title + placeholder findings list).

## Risks

| Risk | Approval required | Mitigation |
| --- | --- | --- |
| Fallback only works inside module | no | Wire showFallback outside/early so module throw still shows it |

## Agent Plan

- Researcher: **skipped** — single clear path (mirror reference webglOK/showFallback); no multi-path opportunity cost.
- Implementer: required (`composer-2.5`).
- Code reviewer: required after code change.
- Skeptic verifier: required (`cursor-grok-4.5-high`).
- Test runner: skipped — not a gate.

## Work Packets

| ID | Objective | Ownership | Status |
| --- | --- | --- | --- |
| 01-research | Path choice | researcher | skipped |
| 02-implementation | WebGL + fallback skeleton | implementer | pending |
| 03-review | Review diff | code-reviewer | pending |
| 04-verify | Task verify | skeptic-verifier | pending |

## Verification

| Check | Command | Required | Status |
| --- | --- | --- | --- |
| Markers | Select-String showFallback\|webglOK\|#fallback count >= 3 | yes | pending |
| Force fallback | Manual/browser showFallback('test') readable | yes | pending |
