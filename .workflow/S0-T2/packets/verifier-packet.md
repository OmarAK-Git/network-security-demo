# Skeptic Verifier Packet — S0-T2

## Role
skeptic-verifier. Fresh context. Treat claims as unevidenced until checked.

## Goal
Provide a readable static fallback when WebGL or module startup fails.

## Acceptance criteria
Forcing fallback with showFallback('test') or a failed WebGL check shows a readable ACME title and findings list container.

## Commands
```powershell
Select-String -Path .\index.html -Pattern "showFallback|webglOK|#fallback" | Measure-Object | Select-Object -ExpandProperty Count
# expect >= 3
```

## Manual
Force showFallback('test') in browser and confirm ACME title + findings list readable.

## Scope
Task-scoped. Do not fail for incomplete Sprint 1+ features.

## Deliverable
`.workflow/S0-T2/results/verifier-result.md` — PASS/FAIL with evidence.
