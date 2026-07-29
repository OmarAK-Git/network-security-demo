# Active Context

## Current state

Sprint 0 complete (`S0-GE` PASS). `S1-T1` done — Path A locked and recorded in `index.html` header. Next: `S1-T2` core loop (player, camera, guided rail stub).

## Immediate focus

1. Build vertical slice through `S1-GE`.
2. Then Sprint 2 content through `S2-GE`.
3. Do not start Sprint 3 before `S2-GE`.

## Locked constraints

- Path A: surgically fork reference, strip meetup bits, vendor Three, system fonts.
- Solo ~10 min presenter demo; NMAP → Burp → Threat.
- Offline-first; prefer `npx --yes serve -l 5173 .` if `file://` modules fail.

## Active risks

- Path A fork of large reference HTML must stay offline and ACME-scoped.
- Interactive ACs need browser playtesting, not assertion-only.
