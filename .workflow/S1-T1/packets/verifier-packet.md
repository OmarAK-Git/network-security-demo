# Skeptic Verifier Packet — S1-T1

## Acceptance
The HTML header comment contains a written Path A or Path B choice with one paragraph of rationale.

## Command
```powershell
Select-String -Path .\index.html -Pattern "PORT STRATEGY|port strategy|Path A|Path B" -Quiet
```
Also read the header comment and confirm Path A + paragraph rationale present.

## Deliverable
`.workflow/S1-T1/results/verifier-result.md` PASS/FAIL
