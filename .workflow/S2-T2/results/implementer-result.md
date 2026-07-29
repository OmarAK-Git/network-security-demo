# Implementer Result — S2-T2

## Status
Done — full guided rail, 8 gem placements, stage cards, and zone dressing in `index.html`.

## STOP_KEYS (14 stops, indices 0–13)

| Index | Key | Beat |
|-------|-----|------|
| 0 | `null` | hub / leave title |
| 1 | `plaza` | ACME briefing stage card |
| 2 | `gem:nmap:0` | NMAP finding 1 |
| 3 | `gem:nmap:1` | NMAP finding 2 |
| 4 | `gem:nmap:2` | NMAP finding 3 (stage final) |
| 5 | `nmap` | NMAP station card + blind spot |
| 6 | `gem:burp:0` | Burp finding 1 |
| 7 | `gem:burp:1` | Burp finding 2 |
| 8 | `gem:burp:2` | Burp finding 3 (stage final) |
| 9 | `burp` | Burp station card + blind spot |
| 10 | `gem:threat:0` | Threat finding 1 |
| 11 | `gem:threat:1` | Threat finding 2 (finale gem) |
| 12 | `threat` | Threat station card |
| 13 | `closing` | Closing debrief card |

**Warp map (`SECTION_STOP`):** `2`→plaza, `3`→`gem:nmap:0`, `4`→`gem:burp:0`, `5`→`gem:threat:0`, `6`→closing.

## Gem placement (world XZ)

| Index | Stage | ID | Position (x, z) |
|-------|-------|-----|-----------------|
| 0 | nmap | nmap-what-it-does | (-5, 5) |
| 1 | nmap | nmap-forgotten-exposure | (-12, 1) |
| 2 | nmap | nmap-impact | (-19, -5) |
| 3 | burp | burp-what-it-does | (-15, -12) |
| 4 | burp | burp-idor | (-11, -17) |
| 5 | burp | burp-impact | (-6, -21) |
| 6 | threat | threat-what-it-does | (6, -14) |
| 7 | threat | threat-impact | (16, -6) |

Gem colors: nmap = cool blue, burp = coral, threat = sunset gold.

## Zone dressing

- **NMAP (west):** blue ground patch, two metal server racks with LED accents.
- **Burp (southwest):** coral-tinted patch, two translucent “proxy glass” portals.
- **Threat (east):** sunset patch, three linked pads (on-site / AWS / Azure colors) with connector bars.
- **Stations:** colored cylinder pads + ring at each `ST` position.

## Stage cards

- `stageCardHTML()` reads `window.GAME.stages` (Scout/Analyst dialogue, blind spot, hand footer).
- **Guided:** `arriveStop()` opens plaza / nmap / burp / threat / closing cards; gem stops auto-collect and open finding cards.
- **Free roam:** `stationProxTick()` opens stage cards on station pad proximity.

## How to verify 8/8

1. **Launch:** `start .\index.html` (or `npx --yes serve -l 5173 .` if `file://` modules fail).
2. **Start:** Click title or press Space/Enter.
3. **Guided full run:**
   - Hold `↑` or `W` through every stop (release at each auto-stop to narrate).
   - At each `gem:*` stop the scout collects automatically; finding card opens; counter increments.
   - Confirm HUD shows **findings 8/8** after the last threat gem (`gem:threat:1`, stop 11).
4. **Spot-check warp keys:** `3` lands on first NMAP gem rail, `4` on first Burp gem, `5` on first threat gem, `6` on closing.
5. **Reset:** Press `R` — counter returns to 0/8, all gems visible, hub warp.
6. **Free roam (optional):** Press `G`, walk to each gem manually; counter still reaches 8/8.
7. **Static grep (CI-style):**
   ```powershell
   (Select-String -Path .\index.html -Pattern 'STOP_KEYS|gem:nmap|gem:burp|gem:threat|collectedCount').Count
   ```
   Expect count ≥ 6 (current: 10).

## Acceptance evidence

| Check | Result |
|-------|--------|
| STOP_KEYS covers hub → plaza → 8 gems → 3 station cards → closing | yes (14 entries) |
| Gems on rail (not stacked at hub) | yes — `GEM_WORLD` |
| Stage cards from `GAME.stages` | yes — `stageCardHTML` + `arriveStop` |
| Zone dressing NMAP / Burp / Threat | yes |
| Warp keys 1–6, R reset, offline Three, Path A header | unchanged |
| Pattern grep | 10 matches |

## files_touched
- `index.html`

## Not done (per packet)
- Queue not updated.
- No commit.

## Follow-up fix (S2-T2 finding)

- `SECTION_STOP.threat`: `11` → `10` so warp key `5` lands on `gem:threat:0` (stop index 10), not `gem:threat:1` (index 11).
- Help overlay keys `3`–`5` updated to “first … finding (rail)” to match warp targets (`gem:nmap:0`, `gem:burp:0`, `gem:threat:0`).
- Queue not updated. No commit.
