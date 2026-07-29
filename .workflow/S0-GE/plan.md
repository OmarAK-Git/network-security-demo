# Workflow Plan — S0-GE (phase exit)

## Goal

Confirm the deliverable shell opens without CDN dependencies.

## Success Criteria

- [ ] The title screen loads from local files with local Three.js and no CDN dependency.

## Constraints

- Verify-only; do not implement features.
- files_allowed: `.workflow/S0-GE/`, `memory-bank/`
- Gate model: claude-opus-5-thinking-high (in_session_opus)
- Test runner first, then Opus verdict

## Agent Plan

- Researcher: skipped — gate verify-only
- Implementer: skipped — gate verify-only
- Code reviewer: skipped — no implementation
- Test runner: required
- Gate verdict: Opus via Task (claude-opus-5-thinking-high)

## Verification commands

```powershell
Test-Path .\index.html
Test-Path .\vendor\three.module.js
Select-String -Path .\index.html -Pattern "unpkg\.com|fonts\.googleapis" ; if ($LASTEXITCODE -eq 0 -and (Select-String -Path .\index.html -Pattern "unpkg\.com|fonts\.googleapis")) { throw "CDN references remain" }
```

Manual: start .\index.html OR npx serve -l 5173 and load title screen.
