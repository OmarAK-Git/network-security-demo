# Workflow Plan — S1-T2

## Goal
Create the early playable movement slice with guided and free-roam modes.

## Success Criteria
- [ ] From title, enter the world; holding Up moves along the rail; G toggles mode; no hard freeze.

## Agent Plan
- Researcher: **skipped** — Path A already decided in S1-T1; this task implements the chosen path.
- Implementer: required (Path A surgical port of player/camera/rail/modes).
- Code reviewer: required.
- Skeptic verifier: required (browser playtest).
- Test runner: skipped.

## files_allowed
index.html

## Verification
```powershell
Select-String -Path .\index.html -Pattern "setMode|guided|free roam|CatmullRom|keydown" | Measure-Object | Select-Object -ExpandProperty Count
```
Manual: 60s playtest PASS (browser: title → Space → hold Up along rail → G toggle).
