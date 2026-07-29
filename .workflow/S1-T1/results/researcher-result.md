# S1-T1 Researcher Result — Path A (locked)

**Task:** Record the user-locked Path A decision and map KEEP / STRIP / ADAPT against the reference at `%TEMP%\claude-waterloo-game\index.html`.  
**Spec alignment:** `docs/game-spec.md` §2 mirror-vs-deviate table (lines 45–58).  
**Reference:** Clawd's Quest — single-file Three.js r160 presentation world (~2316 lines).

---

## Decision

**Path A (locked by user):** Surgically fork the reference HTML and strip meetup-specific parts. Preserve the proven projector-friendly engine (guided rail, stations, gems, cards, warp keys, fallback) and adapt content/runtime to ACME Exposure Hunt per `docs/game-spec.md`.

---

## Rationale (paste into `index.html` header)

Path A forks Clawd's Quest mechanically so presentation day keeps a battle-tested solo-demo engine—guided tour with hold-to-advance rail stops, proximity cards, collectible findings, warp keys, terminal dock, help overlay, and WebGL fallback—while swapping only what the ACME brief requires: meetup lineup, sponsors, Luma QR, and CDN fonts/Three are removed; `window.GAME` holds Lab 3 copy; stations and rail shrink to ~10–12 stops (plaza → 3 NMAP → 3 Burp → 2 threat → closing); cast becomes Scout/Analyst; Three.js r160 is vendored locally with a system font stack for zero runtime network. Mirroring the reference shape reduces invention risk the night before; deviations are limited to offline hardening, shorter pacing, and ACME content.

---

## KEEP (engine systems — carry forward)

Evidence from reference unless noted.

| System | What to keep | Evidence |
|--------|----------------|----------|
| **Single-file deliverable** | One `index.html`, no build step at presentation time | Header L1–6; spec §2 engine shape |
| **WebGL guard + boot flag** | `webglOK()`, `window.__worldBooted`, early `showFallback` on failure | L538–545, L368–398 |
| **Three.js world core** | Renderer, scene, fog, hemi + directional light, gradient sky, resize loop | L605–620+ (§1 RENDERER) |
| **CSS design tokens + UI shell** | Cream/coral palette, `#title`, `#card`, `#help`, `#fallback`, `#term`, HUD, kbd hints, dialogue bubbles (`.bub`, `.so`), `.hand` footer | L55–295; card CSS L164–223 |
| **Title / press-start + mode pickers** | Guided vs free roam buttons, controls grid, space-to-start | L77–127, L429–458, L1670–1724 |
| **Player avatar + physics** | Low-poly character mesh, jump, blob shadow, colliders, `resolveCollision` | L758–785, L887–922, jump in animate loop |
| **Station model** | `ST` map with `pos`, `key`, `label`; `ORDER` ring; `visited` set; hub `HUB` | L787–800 |
| **World dressing** | Path dots, trees/rocks scatter, clouds, `makeSign` / `makePlate` billboards | L802–873, L698–737 |
| **Collectible gems** | `collectibles[]`, halo meshes, proximity collect, `collectedCount`, HUD counter (`#cnum`) | L977–1015, L1653–1654, L2019–2032 |
| **Card overlay pipeline** | `showCard(owner, html, gold)`, replay ↺, Esc dismiss, over-shoulder camera focus | L1540+, L1668+, L2161+ |
| **Content card builders** | `gemCardHTML` shape (`t`, dialogue, `so you can` strip); `B()` / `SO()` helpers; `CARDS` station templates | L1593–1602, L1604+ |
| **Guided tour rail** | `STOP_KEYS`, `SECTION_STOP`, CatmullRom spline, collider-pushed samples, `guidedTick`, auto-stop `arriveStop`, hold-arrow drive | L1235–1319, L1354+, L1338+ |
| **Free roam** | WASD/arrows, same collision; `G` toggles mode | L1670–1702, L1850+ |
| **Presenter warp keys** | `1` hub/title, `2`–`6` section starts, `warpTo` / `warpFX` | L1726–1760, L1772–1793 |
| **Keyboard + help** | `keydown` handler; `H` help table; on-screen hint dock | L487–508, L1772+ |
| **Terminal narration** | `#term` queue, `say()`, dock handles | L149–162, L1495+ |
| **Static fallback page** | `#fallback` styled list when WebGL/CDN fails; `showFallback(reason)` pattern | L279–295, L368–398 |
| **Cast figures at stations** | `makeTalker(color, x, z)` low-poly figures beside reveals | L1200–1231 |
| **Particles / polish** | Dust, footstep trail pool, confetti (optional finale), warp rings | L1389–1447, L2263+ |
| **Accessibility** | `prefers-reduced-motion` (`RM`) dampens motion | L225–228, L536 |
| **Touch UI (optional)** | `#touchui` guided/free controls — keep if low cost; laptop keyboard is must per spec | L316–338, L518+ |
| **Solo play model** | Presenter-driven; no audience devices — already compatible | Spec §2 play model row |

---

## STRIP (meetup-specific — remove)

| Item | Why strip | Evidence |
|------|-----------|----------|
| **Google Fonts CDN** | Offline lock; system font stack instead | L51–53; L61–63; font `await` L547–560 |
| **unpkg Three.js import map** | Offline lock; vendored `vendor/three.module.js` | L9–16, L418–423 |
| **`window.DEMOS` + demo arena** | Other speakers' lightning demos — not ACME | L350–357; §8 L1018–1055; `demoCardHTML` L1584–1591 |
| **Presenter portals on rail** | Six `portal:0..5` stops tied to DEMOS | `STOP_KEYS` L1245; portal loop L1267–1275 |
| **`window.AGENDA`** | Meetup schedule gate | L359–366; `CARDS.agenda` L1626–1632; agenda station L1058–1064 |
| **Sponsor station** | MindModel / Builders Club logos and copy | `SPONSOR` L1142–1148; §10.3 L1136–1197; `CARDS.sponsor` L1636–1640; rail stop L1246 |
| **Register portal + Luma QR** | Event registration, external links, pizza CTA | `REGISTER_QR` L1082+; §10 L1079–1133; `CARDS.register` L1641–1650; fallback `luma.com` L389–390 |
| **`window.PHOTOS` / portrait cards** | Base64 headshots for demo presenters | L409–415; `portraitHTML` L1575–1582 |
| **Waterloo / Fable 5 branding** | Title chrome, HUD brand, doodles, gen line, terminal boot copy | L1–4, L429–457, L462, L1711–1713 |
| **Meetup `LAUNCHES` copy** | Seven Anthropic shipping updates | L573–603 |
| **Timeline station intro card** | "Anthropic kept shipping" framing | `CARDS.timeline` L1614–1619; timeline sign L980–981 |
| **Arena station intro card** | "six lightning demos" framing | `CARDS.arena` L1620–1625 |
| **Register confetti trigger** | Tied to register portal finale | L1930–1933 |
| **External reg links in cards** | `reglink` hrefs to luma / claude-waterloo.ca | L1647–1649 |

---

## ADAPT (retarget to ACME — change in place)

| Area | Reference pattern | ACME target | Evidence / spec |
|------|-------------------|-------------|-----------------|
| **Content boot object** | `window.DEMOS`, `window.AGENDA`, inline `LAUNCHES`, `CARDS` | `window.GAME = { title, stages, findings }` — single edit surface | Spec §5 L240–244; ref L350–366, L573–603, L1604+ |
| **Findings / gems** | `LAUNCHES` (7 items, `t/m/c/so`, optional `final`) | 8 findings: 3 nmap + 3 burp + 2 threat; add `id`, `stage`, `explanation` | Spec §5; ref gem shape L573–577, L1597–1601 |
| **Stations `ST` / `ORDER`** | plaza, timeline, agenda, arena, sponsor, register | plaza, nmap, burp, threat, closing (warp `2`–`6`) | Spec §4 L124–131; ref L789–799 |
| **Guided rail stops** | 18 stops (7 gems + agenda + 6 portals + sponsor + register) | ~11–12 stops per spec stop table (§4 L136–147) | Ref `STOP_KEYS` L1242–1247; spec deviate row L55 |
| **`SECTION_STOP` / warp map** | timeline→gem:0, arena→portal:0, etc. | nmap→first nmap gem, burp→first burp gem, etc. | Ref L1249, L1792–1793 |
| **Dialogue cast** | `maple` / `clawd` in `B()` and `.bub` CSS | `scout` / `analyst` (same two-speaker pattern) | Ref L1594, L208–213; spec §5 L166–167, L56 |
| **Player + cast meshes** | `buildClawd()` coral mascot | Scout-colored player; sage/sunset talkers → Scout/Analyst | Ref L887–922, L1225 |
| **Station cards** | Meetup plaza/arena/agenda copy | ACME briefing, blind-spot handoffs, closing debrief (spec §6) | Ref `CARDS` L1604+; spec §6.2–6.5 |
| **HUD counter label** | Timeline drops `N/7` (LAUNCHES.length) | Findings `N/8` | Ref L2019–2021; spec §7 L402 |
| **Import map** | unpkg r160 URLs | `./vendor/three.module.js` (+ local addons if used) | Ref L418–423; spec §3 L68–71 |
| **Font CSS variables** | JetBrains / Inter / Caveat | `ui-monospace, Consolas…` + `system-ui, Segoe UI…` + hand stand-in | Ref L61–63; spec §9 L437–446 |
| **`showFallback` body** | DEMOS + AGENDA + Luma register | Plaza summary + 8 findings `t` + `explanation` + closing | Ref L373–390; spec §11 |
| **World zone art** | Generic meetup world | NMAP cooler/metal, Burp proxy glass, threat linked pads (spec §9) | Spec §9 L451 — new/adapt station build sections |
| **Header comment** | Waterloo event instructions | ACME launch, offline checklist, presenter controls + **`R` reset** | Ref L1–46; spec §7 L414 (`R` not in reference — add) |
| **Title / meta copy** | Claude Waterloo #05 | `~/acme · exposure hunt`, Lab 3 authors, ~10 min guided | Spec §6.1 |
| **Remove portal proximity handler** | `openPortal(i)` / arena triggers | Replace with stage-specific station triggers only | Ref L1956–2013 |

---

## Mirror-vs-deviate checklist (from `docs/game-spec.md`)

| Spec row | Action |
|----------|--------|
| Engine shape | **KEEP** (above) |
| Content schema shape | **ADAPT** → `window.GAME`, same gem keys + card builders |
| UI patterns | **KEEP** tokens/chrome; **ADAPT** copy |
| Play model | **KEEP** solo presenter |
| Meetup-only content | **STRIP** (above) |
| Runtime network | **STRIP** CDN; **ADAPT** local Three + system fonts |
| Station count / tour length | **ADAPT** shorter rail (~10–12 stops) |
| Cast / copy | **ADAPT** Scout/Analyst |

---

## Open questions (for implementer, not blockers)

1. **Exact rail waypoint layout** for five ACME stations + eight gem positions — reuse reference spline machinery (`tour.samples` builder L1251–1318) with new `ST` positions; geometry can be placeholder in S1-T2.
2. **`three/addons/`** — grep reference for addon imports; vendor only what is imported (likely none beyond core `three` in module block L531).
3. **Register confetti** — spec allows subtle finale confetti at 8/8 findings; retarget from register trigger (L1930) rather than strip effect entirely.
4. **`R` reset** — spec-required cold reset; no reference handler — implement new key branch alongside L1772+.

---

## Dead ends

- Path B (greenfield engine) — **not in scope**; user locked Path A.
- Keeping agenda gate as a pacing beat — spec replaces with stage blind-spot cards after each gem trio.
- Keeping sponsor as "partner logos" — spec explicitly deviates (meetup-only).

---

*Researcher phase complete. Implementation deferred to S1-T2+ per packet.*
