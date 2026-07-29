# Skeptic Verifier Packet — S1-T2

## Acceptance
From title, enter the world; holding Up moves along the rail; G toggles mode; no hard freeze.

## Commands
```powershell
Select-String -Path .\index.html -Pattern "setMode|guided|free roam|CatmullRom|keydown" | Measure-Object | Select-Object -ExpandProperty Count
```

## Manual (REQUIRED — do not accept implementer self-certification alone)
Use browser against http://localhost:5173/ (start `npx --yes serve -l 5173 .` if needed):
1. Press Space/Enter — title dismisses, world playable
2. Hold ArrowUp — player moves along rail
3. Press G — mode toggles (guided/free)
4. No hard freeze

Capture screenshot(s) if possible under .workflow/S1-T2/results/

## Deliverable
`.workflow/S1-T2/results/verifier-result.md` PASS/FAIL with playtest evidence.
