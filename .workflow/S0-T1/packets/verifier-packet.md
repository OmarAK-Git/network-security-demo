# Skeptic Verifier Packet — S0-T1

## Role
You are the **skeptic-verifier**. Treat all implementation claims as unevidenced until you check them yourself. Fresh context — ignore any implementer reasoning you might see elsewhere.

## Goal
Create the offline-first static shell with a local Three.js r160 module.

## Acceptance criteria (must all pass)
1. vendor/three.module.js exists and is non-trivial size.
2. index.html import map has no unpkg.com, jsdelivr, or Google Fonts URLs.
3. Opening the file or local serve shows title chrome without a console 404 on Three.

## Changed files to inspect
- index.html
- vendor/three.module.js

## Verification commands (PowerShell, cwd = repo root)
```powershell
Test-Path .\vendor\three.module.js
(Get-Item .\vendor\three.module.js).Length -gt 100000
Select-String -Path .\index.html -Pattern "unpkg\.com|jsdelivr|fonts\.googleapis" -Quiet; if ($?) { if ((Select-String -Path .\index.html -Pattern "unpkg\.com|jsdelivr|fonts\.googleapis")) { exit 1 } }
```

## Manual checks
Open the file or local serve and confirm title chrome appears without a Three.js 404.
Prefer: `npx --yes serve -l 5173 .` then http://localhost:5173/
You may use browser MCP tools or browser-use.

## Scope
Task-scoped only. Do NOT fail for missing S0-T2 fallback behavior or Sprint 1 game features.

## Deliverable
Write `.workflow/S0-T1/results/verifier-result.md` with:
- Each AC: PASS/FAIL + evidence
- Commands run + outputs
- Final verdict: PASS or FAIL
- If FAIL: exact gaps

Do not modify application code. Do not update queue (controller does that).
