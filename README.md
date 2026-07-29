# ACME Exposure Hunt

A ~10-minute solo presentation demo: walk a small 3D world and collect findings that teach **NMAP → Burp Suite → Threat Modeling** for a fictional company (ACME) mid-migration across on-site, AWS, and Azure.

Built as a static Three.js page (vendored locally, no CDN). Content is grounded in the Lab 3 report.

## Requirements

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) (for `npx serve` — preferred launch)
- A browser with WebGL (Chrome/Edge recommended)

No `npm install` and no build step.

## Run (presentation laptop)

```powershell
git clone https://github.com/OmarAK-Git/network-security-demo.git
cd network-security-demo
npx --yes serve -l 5173 .
```

Open **http://localhost:5173/**

Pre-run that `npx` command **once while online** so `serve` is cached. Keep the terminal open during the talk.

### Optional try-first

```powershell
start .\index.html
```

Chrome may block ES modules on `file://`. If the 3D world never boots or you only see the static fallback, use `npx serve` instead.

## Presenter controls

| Key | Action |
|-----|--------|
| `Space` / `Enter` | Start from title |
| Hold `↑` / arrows | Guided tour along the rail |
| `WASD` | Free roam |
| `G` | Toggle guided ↔ free roam |
| `1`–`6` | Warp to section starts |
| Walk into gems / stations | Open dialogue cards |
| `Esc` | Close card / help |
| `H` | Help |
| `R` | Cold reset (gems + counter) for another run |

## What the audience should take away

1. **NMAP** — what is actually listening on the network (unknown exposure).
2. **Burp Suite** — application flaws NMAP cannot see (e.g. IDOR / broken access control).
3. **Threat modeling** — trust-boundary and cross-environment risks neither tool catches alone.

Eight collectible findings; counter shows `N/8`. If WebGL fails, a static fallback page lists the same content.

## Repo layout

| Path | Purpose |
|------|---------|
| `index.html` | Full game + UI |
| `vendor/three.module.js` | Three.js r160 (offline) |
| `docs/game-spec.md` | Design + content source of truth |
| `docs/game-plan.md` | Implementation plan |
| `OPS.md` | Operational notes |

## Engine credit

Mechanics mirror [claude-waterloo-game](https://github.com/DisposableByDefault/claude-waterloo-game) (Clawd’s Quest), adapted for ACME content and offline solo demo.
