# ACME Exposure Hunt — Game Spec

**Status:** locked for tomorrow's presentation  
**Source of truth (content):** Lab3 Final Completer report (Omer Abdullareem, Danishta Tatayah)  
**Reference engine:** [DisposableByDefault/claude-waterloo-game](https://github.com/DisposableByDefault/claude-waterloo-game) ("Clawd's Quest")

---

## Locked decisions (do not reopen)

| Axis | Decision |
|------|----------|
| **Play model** | **Solo demo.** Presenter (Omer) plays on the projector while narrating. No audience devices, no multiplayer, no team scorekeeping UI, no hosting. |
| **Format** | **Mirror the reference repo** mechanically and structurally (Three.js walkable presentation world, stations, guided/free roam, overlay cards, editable content arrays, presenter warp keys). Adapt content to ACME / NMAP / Burp / Threat Modeling. |
| **Length** | **~10 minutes** total guided play. |

---

## 1. Purpose and audience

**Purpose.** Reinforce the report's core argument in a live class/professional presentation: before ACME can fix security gaps, it must find what is actually exposed. The game walks the same escalation the report uses — NMAP finds what exists on the network → Burp Suite finds application flaws NMAP cannot see → Threat Modeling finds cross-environment / trust-boundary risks neither tool catches.

**Audience.** Presenter-driven room (projector). Viewers watch and listen; they do not interact with devices. The game is a teaching prop, not a classroom polling system.

**Success.** In ~10 minutes the room can restate: (1) why ACME needs discovery before remediation, (2) what each of the three approaches reveals, (3) what each is blind to.

---

## 2. Chosen format and reference relationship

### What the reference actually is

Clawd's Quest is **not** a quiz, Jeopardy board, or scored trivia app. It is a **playable Three.js video-game presentation**:

- One self-contained `index.html` (no `package.json`, no build step).
- Low-poly 3D world; player walks between **stations**; proximity opens **overlay cards**.
- **Guided tour** (hold arrows along a rail; auto-stop at each reveal) and **Free roam** (WASD).
- **Collectible gems** along a "timeline run" with a `N/M found` counter.
- Content authored as **editable JS arrays/objects** (`DEMOS`, `AGENDA`, `LAUNCHES`, `CARDS`).
- Station dialogue as short bubbles between cast characters (Maple / Clawd).
- Presenter keys: `1`–`6` warp, `G` mode switch, `H` help, `Esc` dismiss/hub, `Space` start/jump.
- WebGL/CDN failure → styled **static fallback** page with the same facts.
- Brand UI: cream/coral tokens, JetBrains Mono / Inter / Caveat, terminal dock, blinking caret.

### Mirror vs deviate

| Area | Decision |
|------|----------|
| Engine shape | **Mirror** — single HTML, Three.js world, stations, guided + free roam, proximity cards, gem collectibles, warp keys, help, terminal narration, WebGL fallback. |
| Content schema | **Mirror shape** — editable arrays + card HTML builders; rename domains to ACME findings (see §5). |
| UI patterns | **Mirror** — title/press-start, `#card` overlays, eyebrow + mono headlines, dialogue bubbles, `so you can`-style takeaway strip (retargeted to teaching), `#term` dock, `#help`, `#fallback`, on-screen `kbd` hints. |
| Play model | **Already compatible** — reference is presenter-driven on a projector; keep solo. |
| Meetup-only content | **Deviate** — drop sponsor logos, Luma QR, demo-portal lineup about other speakers. Replace with ACME briefing + closing argument. |
| Runtime network | **Deviate (required by lock)** — reference loads Three.js + Google Fonts from CDN. We **vendor Three.js locally** and use a **system/local font stack** (optional local font files) so runtime needs **zero network**. |
| Station count / tour length | **Deviate (required by ~10 min)** — reference has ~18 guided stops. We use a **shorter rail** (~10–12 stops) sized for ~10 minutes. |
| Cast / copy | **Adapt** — keep two-speaker dialogue pattern; rename to fit ACME (e.g. **Scout** = outsider view, **Analyst** = consultant). No em-dash rule from reference brand brief is optional here; prefer plain punctuation. |

**Justification.** Mirroring the proven projector-friendly engine reduces invention risk the night before. Deviations are only where the reference conflicts with solo-demo / offline / 10-minute constraints.

---

## 3. Tech stack and how the presenter launches it

### Stack (mirror reference, with offline hardening)

| Layer | Choice |
|-------|--------|
| Language | JavaScript (ES modules), inline in one HTML file (or one HTML + one vendored `three.module.js`) |
| 3D | Three.js **r160** (same major as reference), **vendored next to the HTML** |
| Build | **None for the deliverable.** Optional Vite only if implementers want HMR during build; ship a runnable `index.html` tree with no install required on presentation day. |
| Package manager | Not required at presentation time. |
| Deploy | Local files only. |

### Exact launch commands (Windows / PowerShell)

**Preferred (presentation day — zero install, zero network after files are on disk):**

```powershell
cd C:\Users\oalan\bilal-presentation
start .\index.html
```

Or open `index.html` from Explorer (double-click) in Chrome/Edge.

**If the browser blocks `file://` ES modules** (Chromium sometimes does for import maps):

```powershell
cd C:\Users\oalan\bilal-presentation
npx --yes serve -l 5173 .
# then open http://localhost:5173/
```

Note: `npx serve` needs network **once** to fetch the package unless already cached; the **game itself** still loads Three from the local vendored file. Prefer testing `start .\index.html` first; if modules fail, use the local static server.

**Dev loop (build session only, if using a thin Vite shell):**

```powershell
npm install
npm run dev
```

Presentation day must still have a path that does **not** depend on `npm install` succeeding on the venue laptop. Concrete SoT for `AGENTS.md` / `OPS.md` once scaffolded:

- **Run:** `start .\index.html` (fallback: `npx --yes serve -l 5173 .`)
- **Build:** `not required` (or `npm run build` only if Vite is introduced)
- **Test:** see verification commands in `docs/game-plan.md`

### Offline / projector checklist

1. Confirm `three.module.js` (or `vendor/three.module.js`) is present beside `index.html`.
2. Import map points at the **local** file, not unpkg.
3. Fonts: system stack `ui-monospace, Consolas, monospace` + `system-ui, Segoe UI, sans-serif` (optional bundled woff2 later).
4. Open full screen (`F11`) on the projector display.
5. Press `H` once to confirm help overlay; `Esc` to clear.
6. Press `R` (see §7) for a cold reset between practice runs.

---

## 4. World layout and ~10-minute pacing

### Stations (mirror `ST` + `ORDER`)

```js
const ST = {
  plaza:   { pos: /* Vector3 */, key: 2, label: 'ACME briefing' },
  nmap:    { pos: /* Vector3 */, key: 3, label: 'the NMAP sweep' },
  burp:    { pos: /* Vector3 */, key: 4, label: 'the Burp proxy' },
  threat:  { pos: /* Vector3 */, key: 5, label: 'the trust map' },
  closing: { pos: /* Vector3 */, key: 6, label: 'the debrief' },
};
const ORDER = ['plaza', 'nmap', 'burp', 'threat', 'closing'];
```

Warp map (mirror reference): `1` = title/press-start, `2`–`6` = section starts above.

### Guided rail stop list (~11 stops, ~10 minutes)

| Stop | Key | Beat | Target time |
|------|-----|------|-------------|
| 0 | hub / start | Leave title; enter world | 0:00–0:30 |
| 1 | plaza | ACME context card (why discovery matters) | 0:30–1:30 |
| 2–4 | `gem:nmap:0..2` | Three NMAP findings | 1:30–4:30 |
| 5 | nmap station card | Blind-spot reveal → hand off to Burp | 4:30–5:00 |
| 6–8 | `gem:burp:0..2` | Three Burp findings | 5:00–8:00 |
| 9 | burp station card | Blind-spot reveal → hand off to Threat Modeling | 8:00–8:20 |
| 10–11 | `gem:threat:0..1` | Two threat-model findings | 8:20–9:20 |
| 12 | threat + closing | STRIDE/trust-boundary card + closing argument | 9:20–10:00 |

**Pacing rule for the presenter:** hold arrow to travel; **release at each stop** and narrate the card (~45–70s per finding). Number keys skip ahead if running long. Do not add more gems without cutting others — 8 findings + plaza + closing is the hard cap for ~10 minutes.

### Escalation arc (level design)

1. **NMAP sweep** — what exists (hosts, ports, services); threat = unknown exposure.
2. **Burp proxy** — what the app allows (logic / IDOR / access control); threat = PII via intended use.
3. **Trust map** — how environments connect (on-site, AWS, Azure); threat = lateral movement across trust boundaries.

Each stage ends with an explicit **blind-spot line** naming what the previous approach could not see.

---

## 5. Content model / data schema

Mirror the reference's editable-array pattern. Types below are the contract implementers must satisfy.

```ts
/** Speaker ids used in dialogue bubbles (mirror Maple/Clawd pattern). */
type Speaker = 'scout' | 'analyst';

interface DialogueLine {
  who: Speaker;
  text: string;
}

/** One collectible finding — mirrors LAUNCHES gem entries. */
interface Finding {
  id: string;
  /** Stage this gem belongs to */
  stage: 'nmap' | 'burp' | 'threat';
  /** Short title on the card H2 */
  t: string;
  /** Scout (outsider / attacker-shaped) line — mirrors LAUNCHES.m */
  m: string;
  /** Analyst (consultant) line — mirrors LAUNCHES.c */
  c: string;
  /** Teaching takeaway strip — mirrors LAUNCHES.so ("so you can") */
  so: string;
  /** Correct teaching point crystallized for the presenter (also used in fallback page) */
  explanation: string;
  /** Optional finale gem in its stage */
  final?: boolean;
}

interface StageCard {
  id: 'plaza' | 'nmap' | 'burp' | 'threat' | 'closing';
  eyebrow: string;
  title: string; // may include HTML span.cc for accent word
  lines: DialogueLine[];
  /** Handwritten-style footer cue (mirrors .hand) */
  hand?: string;
  /** Shown when leaving the stage / on stage card — what this approach cannot see */
  blindSpot?: string;
}

interface GameContent {
  title: {
    chrome: string;      // e.g. "~/acme · exposure hunt"
    heading: string;
    sub: string;
    theme: string;       // one-line hook
    meta: string[];      // short lines under title
  };
  stages: StageCard[];
  findings: Finding[];   // length 8: 3 nmap + 3 burp + 2 threat
  /** Fallback static page uses the same arrays */
}
```

### Representative mirrored entry shapes

Reference `LAUNCHES` gem (verbatim shape from the repo):

```js
{ t:'Chat and Cowork became one',
  m:'On July 7, Chat and Cowork merged into a single message box, and your projects, artifacts, and memory now carry across both.',
  c:'One thread, one context, whether you are thinking out loud or shipping work.',
  so:'Brainstorm in Chat, then hand the same thread to Cowork to do the work, no app-switching and no rebuilding context.' }
```

Our finding entries use the **same keys** (`t`, `m`, `c`, `so`) plus `id`, `stage`, `explanation`.

Reference editable lineup:

```js
window.DEMOS = [
  { name: "Kay Kim", show: "How I use design with Claude" },
  // ...
]; // EDIT DEMO LINEUP BEFORE THE EVENT
```

We replace meetup demos with a single editable content boot object:

```js
window.GAME = { /* title, stages, findings — EDIT BEFORE THE TALK */ };
```

---

## 6. Drafted game content (full)

All copy is grounded in the Lab3 report. Presenter narrates; cards carry the teaching load.

### 6.1 Title / press start

- **chrome:** `~/acme · exposure hunt`
- **heading:** `ACME Exposure Hunt`
- **sub:** `find what is exposed before someone else does`
- **theme:** `discovery first — NMAP, Burp Suite, threat modeling`
- **meta:** `Lab 3 · Omer Abdullareem & Danishta Tatayah` / `solo demo · ~10 minutes` / `guided tour recommended for the talk`
- **modes:** Guided Tour (default) / Free Roam — same as reference.

### 6.2 Plaza — ACME briefing

**eyebrow:** `the client`  
**title:** `ACME is changing shape`  
**lines:**

1. **scout:** ACME sells oversized novelty items to a member base. It is not a bank, so security attention stayed light while the data stayed heavy — names, addresses, payment details.
2. **analyst:** Storefront on AWS. Infrastructure moving to Azure. On-site datacenter and laptops still in the picture. Documentation may already be lying.
3. **scout:** Attackers do not wait for the migration to finish.
4. **analyst:** This talk is not about installing fixes. It is about finding what is actually there first.

**hand:** `three passes. each one sees what the last one missed.`  
**blindSpot:** _(none yet — set up the hunt)_

### 6.3 NMAP findings (3 gems)

#### Finding N1 — `nmap-what-it-does`

- **t:** `NMAP draws the real map`
- **m:** From outside, I do not need your diagrams. I scan for live hosts, open ports, and the services behind them.
- **c:** For ACME mid-migration, that picture matters more than the outdated inventory. Run internal scans regularly, and authorized scans of public-facing assets, then diff against what should be running.
- **so:** Treat NMAP as the ground truth check whenever Azure or AWS footprints change.
- **explanation:** NMAP enumerates devices, open ports, and services so consultants see ACME's real environment — especially useful when migration docs lag reality.

#### Finding N2 — `nmap-forgotten-exposure`

- **t:** `Something is listening that nobody booked`
- **m:** Laptops, an on-site datacenter, an AWS storefront, a growing Azure footprint — one forgotten server or open port is enough for a first foothold.
- **c:** Attackers run this same scan as their first move. ACME should find unknown exposure before an outside party does.
- **so:** Flag anything unexpected against the intended inventory, then repeat during the Azure migration as new gaps appear.
- **explanation:** Threat = unknown exposure. An open port or forgotten host can become initial access toward systems holding customer data.

#### Finding N3 — `nmap-impact` (stage final gem)

- **t:** `If they find it first`
- **m:** Unauthorized access. Customer PII on the table. A foothold for a larger attack.
- **c:** Legal, financial, and reputational cost — all from a gap ACME did not know existed.
- **so:** Finish the NMAP pass before debating tools and tickets.
- **explanation:** Impact of unknown exposure discovered by an attacker instead of ACME: access, PII exposure, broader compromise.
- **final:** true

#### NMAP station card (after gems)

**eyebrow:** `pass one complete`  
**title:** `NMAP sees the doors`  
**lines:**

1. **analyst:** We know what is reachable and what is speaking on the wire.
2. **scout:** I still cannot tell you whether the member storefront lets me open someone else's order by editing a URL.
3. **analyst:** That blindness is why we pick up Burp Suite next.

**blindSpot:** `NMAP cannot see insecure direct object reference, broken access control, or injection in application logic.`  
**hand:** `the web app is the next surface`

### 6.4 Burp Suite findings (3 gems)

#### Finding B1 — `burp-what-it-does`

- **t:** `Burp sits in the middle`
- **m:** Toggle the proxy on and the browser's requests stop at a staging layer. I can read them, edit them, replay them, and amplify them — no special exploit syntax required to start.
- **c:** It holds a history of what went through. That is how you test ACME's member storefront the way a curious (or hostile) user would.
- **so:** Use Burp when the question is not "is the port open?" but "what does the application allow?"
- **explanation:** Burp Suite is an intercepting proxy between browser and app: inspect, modify, repeat, and catalog HTTP traffic for web application testing.

#### Finding B2 — `burp-idor`

- **t:** `Same URL shape, wrong member's order`
- **m:** NMAP already told us the web server is up. I change one argument in the request and suddenly I am reading another member's order details.
- **c:** That is insecure direct object reference. ACME's member model means constant authentication, session handling, and data separation — and one miss becomes a breach.
- **so:** Prioritize access-control tests on member-scoped objects (orders, profiles, payment records).
- **explanation:** IDOR / broken access control lets a user reach another member's data by manipulating request parameters while using the app "as intended."

#### Finding B3 — `burp-impact` (stage final gem)

- **t:** `PII without entering the datacenter`
- **m:** Names, addresses, payment details — out through the storefront.
- **c:** Notification duties, PCI DSS consequences, reputational and regulatory damage. No need to breach ACME's internal network first.
- **so:** Treat application logic flaws as a direct path to a PII incident.
- **explanation:** Impact = PII/payment disclosure from web flaws (injection, broken access control), with regulatory and brand damage even without internal network access.
- **final:** true

#### Burp station card

**eyebrow:** `pass two complete`  
**title:** `Burp sees the application`  
**lines:**

1. **analyst:** We can catch IDOR and logic bugs on the AWS storefront.
2. **scout:** I still might hop from a weak link in one cloud into on-site systems — or into Azure — without a single dramatic CVE.
3. **analyst:** Tools that stare at one host miss how trust moves between environments. That is threat modeling.

**blindSpot:** `Burp and NMAP look at individual systems; they do not map trust boundaries between on-site, AWS, and Azure.`  
**hand:** `zoom out before the migration hardens the wrong links`

### 6.5 Threat Modeling findings (2 gems)

#### Finding T1 — `threat-what-it-does`

- **t:** `Ask what goes wrong before it does`
- **m:** Map how the system works, where data moves, and where it crosses environments. Then ask, per hop, what a realistic attacker would try.
- **c:** STRIDE is a useful prompt set — spoofing, tampering, information disclosure, and the rest — so ACME walks customer data from the public AWS storefront into internal systems and into Azure on purpose, not by accident.
- **so:** Schedule a threat-model pass on every new cross-environment connection in the Azure migration.
- **explanation:** Threat modeling structures pre-breach analysis of data flows and trust boundaries (e.g. STRIDE), focused on ACME's AWS ↔ internal ↔ Azure handoffs.

#### Finding T2 — `threat-impact` (finale)

- **t:** `The breach that does not stay put`
- **m:** Compromise one environment, step into another. Or abuse a rushed migration link nobody threat-modeled.
- **c:** More customer data exposed, longer investigation, costlier recovery than an isolated incident — because the failure crossed trust boundaries.
- **so:** Close with the report's point: find the exposure paths before choosing fixes.
- **explanation:** Threat = exploiting trust between environments (lateral movement, rushed connections). Impact = multi-environment breach, larger PII blast radius, harder recovery.
- **final:** true

#### Threat + closing cards

**Threat station — eyebrow:** `pass three`  
**title:** `Threat modeling sees the seams`  
**lines:**

1. **analyst:** On-site, AWS, and Azure did not always talk. Every new connection is a new trust boundary.
2. **scout:** That is where I stop needing a single magic vulnerability.
3. **analyst:** NMAP found doors. Burp found logic gaps. Threat modeling finds the paths between them.

**hand:** `three lenses, one argument`  

**Closing — eyebrow:** `debrief`  
**title:** `Know it exists first`  
**lines:**

1. **analyst:** ACME collects sensitive member data while its shape is changing. Discovery is the stage they are in now.
2. **scout:** Scan the network. Interrogate the app. Model the trust. Then decide what to fix.
3. **analyst:** That is the Lab 3 recommendation — in the order the risks escalate.

**hand:** `questions?`  

---

## 7. Scoring, win/lose, pacing controls

### Scoring (mirror gem counter — not multiplayer)

- HUD counter: **`findings N/8`** (mirrors reference `N/6` / timeline collectibles).
- Increment only when the presenter walks into / collects a gem (or warps onto it and triggers collect).
- **No team scores, no leaderboard, no audience join codes.**

### Win / lose

- **No hard fail state.** This is a presentation rail.
- Soft "complete" when `collectedCount === 8` and closing card has been shown once — optional confetti (mirror register/finale), keep it subtle and `prefers-reduced-motion`-aware.
- Presenter may end early via warp `6` + verbal wrap-up.

### Reset

- **`R`**: cold reset — clear collected flags, visited set, hide cards, warp to hub, restore gem meshes, reset counter. Required between practice runs.
- **`1`**: title screen (mirror reference).

---

## 8. Presenter / live-demo requirements

| Requirement | Spec |
|-------------|------|
| Keyboard-first | Mirror reference: arrows / WASD, `Space`, `G`, `H`, `Esc`, `1`–`6`, plus **`R` reset** |
| Projector | Target 1920×1080; large mono titles (`clamp` like reference); high contrast ink on cream/paper panels |
| Network at runtime | **None** after assets are local (vendored Three; no font CDN) |
| Solo narration | Cards stay open until `Esc` or walk-away; release arrow to pause guided tour (mirror) |
| Help | `H` lists controls |
| Modes | Guided = stage default; Free roam optional for rehearsal |
| Cast | Low-poly Scout + Analyst figures at reveal spots (mirror talkers) |

---

## 9. Visual style (UI pattern mirror)

Reuse reference tokens and chrome so the engine feels the same:

```css
:root {
  --cream: #f5ecd9; --cream-deep: #ead9bb; --paper: #fff9ec; --paper-warm: #fcf1dc;
  --ink: #2a1e15; --ink-soft: #5f4f41; --ink-mute: #a08b73;
  --coral: #d4673a; --coral-deep: #b84f24; --coral-soft: #f2ae8b; --coral-wash: #f8dcc8;
  --sage: #8ba17c; --sunset: #e8b174; --line: #dcc9a8;
  --mono: ui-monospace, Consolas, "Courier New", monospace;
  --body: system-ui, "Segoe UI", sans-serif;
  --hand: "Segoe Print", "Comic Sans MS", cursive; /* local stand-in for Caveat */
}
```

**Note:** Palette matches the reference on purpose (locked format mirror). Fonts avoid Google CDN.

World tint: warm cream ground fog; NMAP zone cooler/metal props; Burp zone “proxy glass” portals; Threat zone linked platforms (on-site / AWS / Azure) as simple labeled pads.

---

## 10. Non-goals / out of scope

- Audience phones, QR join, websockets, Firebase, or any host/player split view
- Real NMAP/Burp execution inside the game
- Quiz multiple-choice grading UI (teaching is via gems + dialogue, not A/B/C buttons)
- Mobile-first joystick polish (nice-to-have only; laptop keyboard is must)
- npm install on presentation morning as the only launch path
- Editing Lab3 PDF inside the app
- Multiplayer scoring or timed competitive mode
- Shipping a second alternate game format “just in case”

---

## 11. Accessibility and fallback

| Risk | Mitigation |
|------|------------|
| No WebGL / Three fails to load | Static `#fallback` page (mirror reference) listing plaza summary + all 8 findings' `t` + `explanation` + closing argument — still presentable as slides |
| `prefers-reduced-motion` | Dampen bob, particles, confetti, camera sway (mirror `RM`) |
| Font CDN blocked | Already using system fonts |
| file:// module issues | Local `serve` fallback (§3) |
| Presenter stuck in world | `1`–`6`, `Esc`, `R`, `H` always work |
| Projector washed out | Prefer `#card` readable panels; avoid depending on dark 3D text alone |
| Total GPU failure | Present from `#fallback` content printed or opened as the same HTML static mode; verbal walkthrough of the three-pass arc |

---

## 12. File / repo layout (implementation target)

Stay compatible with a near-empty app root (harness files already exist elsewhere):

```text
index.html              # main deliverable (or thin shell)
vendor/three.module.js  # vendored Three r160
vendor/README.md        # where it came from + version pin
docs/game-spec.md       # this file
docs/game-plan.md       # implementation plan
```

Optional during build only: `package.json`, Vite config — must not be required to present.

---

## 13. Acceptance criteria (product)

1. Guided tour completes plaza → 3 NMAP → 3 Burp → 2 Threat → closing in ~10 minutes at presenter pace.
2. All drafted content in §6 appears in-world (or on fallback).
3. Works offline with vendored Three.
4. Solo keyboard presenter controls mirror reference + `R` reset.
5. Counter shows findings `N/8`.
6. No network calls to game servers; no audience device features.
