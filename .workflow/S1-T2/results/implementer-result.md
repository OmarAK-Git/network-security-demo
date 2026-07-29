# S1-T2 Implementer Result — Core loop: player, camera, guided rail stub

**Task:** S1-T2  
**Scope:** `index.html` only  
**Path:** A (surgical port from reference)

---

## What changed

| Area | Implementation |
|------|----------------|
| **Title start** | Space/Enter (and click) hides `#title`, sets `started`, shows `#term` + `#hint` |
| **Player** | Sage low-poly Scout mascot (`buildScout`), blob shadow, hop bob, Space jump |
| **Camera** | Title orbit; in-play third-person follow with drag-orbit + scroll zoom |
| **Guided rail** | Short `THREE.CatmullRomCurve3` stub (hub → plaza → nmap → closing, 4 stops); hold ↑/W/→/D forward, ↓/S/←/A back; auto-stop + terminal `say()` at stops |
| **Free roam** | WASD/arrows camera-relative movement with circle colliders + world bounds |
| **Mode toggle** | `G` switches guided ↔ free; snaps to nearest rail point when entering guided |
| **World** | Gradient sky dome, circular ground, rim, 10 scattered tree colliders |
| **Preserved S0** | PORT STRATEGY header, `window.GAME`, `showFallback`/`webglOK`, local import map |

**Not implemented (later tasks):** ST/ORDER warp 1–6 (S1-T3), cards/gems (S1-T4), R reset (S1-T5), full findings content (S2).

---

## Playtest notes

**Environment:** `npx --yes serve -l 5173 .` → http://localhost:5173/  
**Tool:** Cursor browser MCP (keyboard simulation + DOM state checks)

| Step | Action | Result |
|------|--------|--------|
| 1 | Load page | Title visible; WebGL world renders (Scout on beige ground, trees); `window.__worldBooted === true`; no `#fallback` |
| 2 | Space | `#title` hidden; terminal shows *"hold ↑ or W to walk the stub rail"*; hint shows guided mode |
| 3 | Hold ArrowUp ~6s | Scout travels along rail; terminal updates to *"stop: ACME plaza"* (first stub stop) |
| 4 | G | Mode flips to free roam; hint + terminal confirm |
| 5 | Hold W ~1.5s (free roam) | No freeze; animation continues |
| 6 | General | No hard freeze observed during ~10s of mixed input |

**Screenshot:** Scout visible in world with terminal dock and mode hint after Space start.

---

## Acceptance mapping

| Criterion | Status |
|-----------|--------|
| From title, enter the world | ✅ Space/Enter/click |
| Holding Up moves along rail | ✅ Verified to first stop |
| G toggles mode | ✅ Verified guided → free |
| No hard freeze | ✅ Observed through playtest |
| Offline vendor Three | ✅ `./vendor/three.module.js` import map |
| `showFallback` / `webglOK` / `window.GAME` / PORT STRATEGY header | ✅ Preserved |

---

## Known gaps (within S1-T2 scope only)

- **Stub rail only** — 4 placeholder stops, not full ACME station layout (S1-T3).
- **No cards/gems/counter** — stops only update terminal text (S1-T4).
- **No warp keys 1–6, Esc hub, R reset** — deferred S1-T3/T5.
- **Minimal world dressing** — trees + ground; no path dots, signs, or zone art.
- **Terminal is single-line** — no scroll queue (`say()` replaces text); full dock behavior in later sprints.
- **Help panel** — `H` toggles stub panel; keymap not fully wired.
- **No touch UI** — keyboard-only (acceptable per spec laptop must).

---

## Verification commands

```text
npx --yes serve -l 5173 .
# Browser: Space → hold ↑ → G → WASD
```

**Result:** All acceptance checks pass for S1-T2 scope.
