# Decisions

## Locked product decisions

1. **Solo demo:** Omer plays on a projector; viewers do not use devices.
2. **Reference shape:** mirror Clawd's Quest / `claude-waterloo-game` mechanics and structure, adapting content to ACME.
3. **Three-pass narrative:** NMAP → Burp Suite → Threat Modeling, with each stage naming the previous lens's blind spot.
4. **Ten-minute cap:** eight findings plus briefing and closing; do not add content without cutting content.
5. **Offline-first static delivery:** one HTML deliverable with local Three.js r160 and local/system fonts; no CDN.
6. **No required build:** presentation-day play must not depend on package installation.
7. **Graceful degradation:** a static fallback contains the same core findings and closing argument.
8. **Ship after S2-GE:** Sprint 3 is optional polish.

## Open implementation decisions

- `S1-T1` chooses a surgical reference port or a minimal rewrite after comparing deadline risk.
- `S3-T4` confirms whether `file://` or a local server is the primary launch path on the actual laptop.
