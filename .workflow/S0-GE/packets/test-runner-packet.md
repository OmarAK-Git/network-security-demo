# Test Runner Packet — S0-GE

## Role
test-runner for phase gate S0-GE.

## Commands (cwd = C:\Users\oalan\bilal-presentation)
```powershell
Test-Path .\index.html
Test-Path .\vendor\three.module.js
Select-String -Path .\index.html -Pattern "unpkg\.com|fonts\.googleapis" ; if ($LASTEXITCODE -eq 0 -and (Select-String -Path .\index.html -Pattern "unpkg\.com|fonts\.googleapis")) { throw "CDN references remain" }
```

Also confirm vendor size > 100000 and optionally load title via local serve.

## Deliverable
Write `.workflow/S0-GE/results/test-runner-result.md` with each command, exit/output, and overall PASS/FAIL.
Do not update queue.
