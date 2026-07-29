# Workflow Plan — S3-T4

## Goal

Confirm the presentation laptop's reliable launch path.

## Success Criteria

- [ ] Research file:// vs local serve with evidence from this environment
- [ ] OPS.md documents confirmed primary launch command
- [ ] LAPTOP_LAUNCH marked provisional unless file:// verified in browser tools

## Constraints

- Cannot physically use presentation laptop.
- Files allowed: `OPS.md`, `index.html` (prefer OPS only).
- Prefer documenting `npx --yes serve -l 5173 .` as primary; file:// as try-first optional.

## Risks

| Risk | Approval required | Mitigation |
| --- | --- | --- |
| file:// CORS/module blocks in Chrome | no | Document serve as primary |

## Agent Plan

- Researcher: required — file:// vs serve opportunity cost.
- Implementer: document OPS from research choice.
- Code reviewer: skipped unless index.html changed.
- Skeptic verifier: required.
- Test runner: skipped.

## Work Packets

| ID | Objective | Ownership | Status |
| --- | --- | --- | --- |
| 01-research | file:// vs serve | researcher | pending |
| 02-implementation | Update OPS.md launch | implementer | pending |
| 03-review | skipped if OPS-only | code-reviewer | skipped |
| 04-verify | Launch line documented | skeptic-verifier | pending |
