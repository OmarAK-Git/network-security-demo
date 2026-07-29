# Workflow Plan — S1-T1

## Goal

Choose the safest engine implementation strategy for the next-day deadline.

## Success Criteria

- [ ] The HTML header comment contains a written Path A or Path B choice with one paragraph of rationale.

## PRE-DECIDED
**Path A is locked by the user** — surgically fork the reference `claude-waterloo-game` HTML and strip meetup-specific parts. Do NOT re-litigate A vs B.

## Agent Plan

- Researcher: **run** — scoped narrowly to *recording* the Path A decision and identifying concretely which parts of the reference to keep vs strip (not open-ended A vs B comparison).
- Implementer: required — write Path A choice + one-paragraph rationale into index.html header comment (and any keep/strip notes researcher produces if needed in comment).
- Code reviewer: **run if index.html changes** (likely yes for header comment).
- Skeptic verifier: required.
- Test runner: skipped.

## files_allowed
index.html, docs/

## Verification
```powershell
Select-String -Path .\index.html -Pattern "PORT STRATEGY|port strategy|Path A|Path B" -Quiet
```
