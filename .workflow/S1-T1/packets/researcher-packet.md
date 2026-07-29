# Researcher Packet — S1-T1 (Path A LOCKED)

## Role
researcher. Path A is **user-locked**. Do NOT compare A vs B open-endedly or recommend B.

## Scope
1. Record the locked decision: Path A — surgically fork reference HTML and strip meetup-specific parts.
2. Inspect `%TEMP%\claude-waterloo-game\index.html` and identify concretely:
   - KEEP: engine systems needed for ACME (player, rail, stations, cards, gems, warps, help, fallback, guided/free mode, etc.)
   - STRIP: meetup-specific (sponsor logos, Luma QR, demo-portal lineup, other speakers, Google Fonts CDN, unpkg Three, etc.)
   - ADAPT: content arrays → ACME GAME object; cast names → Scout/Analyst; offline vendor Three + system fonts.

## Deliverable
Write `.workflow/S1-T1/results/researcher-result.md` with:
- Decision: Path A (locked)
- One-paragraph rationale suitable for index.html header
- KEEP / STRIP / ADAPT lists (concrete)

Do not implement the full fork yet (that's S1-T2+). Do not mark queue done.
