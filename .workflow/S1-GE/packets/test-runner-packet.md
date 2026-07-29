# Test Runner Packet — S1-GE

## Commands
```powershell
Test-Path .\index.html
Select-String -Path .\index.html -Pattern "unpkg\.com|fonts\.googleapis" ; if (Select-String -Path .\index.html -Pattern "unpkg\.com|fonts\.googleapis") { throw "CDN refs" }
Select-String -Path .\index.html -Pattern "collectGem|resetGame|const ST" | Measure-Object | Select-Object -ExpandProperty Count
```

Also attempt VERTICAL_SLICE_PLAYTEST via browser if possible:
title -> guided move -> collect one gem -> warp 3 -> R -> H. Confirm no CDN in network.

## Deliverable
.workflow/S1-GE/results/test-runner-result.md
