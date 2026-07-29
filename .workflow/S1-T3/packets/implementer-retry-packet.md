# Implementer Retry Packet — S1-T3

## Blocking finding from code-review
Guided-mode warp keys 2–5 are off-by-one: `SECTION_STOP` uses 1-based indices but `tour.stopS` is 0-based from rail stops. In guided mode, key 2 lands on wrong station.

## Required fix
Align `SECTION_STOP` ↔ `tour.stopS` so keys 2–6 in **guided** mode place player/camera at the correct section starts (plaza, nmap, burp, threat, closing). Verify free-roam warps still work.

Optional: fix warp terminal message overwrite if easy.

## files_allowed
index.html

## Deliverable
Append/update `.workflow/S1-T3/results/implementer-result.md` with retry notes.
Do not mark queue done. Do not commit.
