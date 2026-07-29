# Implementer Packet — S2-T1

## Goal
Load every drafted ACME stage and finding into window.GAME.

## Required
Paste all drafted content from docs/game-spec.md section 6 into window.GAME (title, stages, findings length 8). Mark // EDIT BEFORE THE TALK. Fallback page reads the same object.

## Acceptance
- Three NMAP, three Burp, and two Threat findings present.
- Plaza, NMAP, Burp, Threat, and closing cards present.
- NMAP and Burp stage cards contain blindSpot strings.

## Content source
docs/game-spec.md §6 (authoritative). Finding ids: nmap-what-it-does, nmap-forgotten-exposure, nmap-impact, burp-what-it-does, burp-idor, burp-impact, threat-what-it-does, threat-impact.

## files_allowed
index.html

## Deliverable
.workflow/S2-T1/results/implementer-result.md
Do not mark queue done. Do not commit.
