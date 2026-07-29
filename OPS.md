# Operational Guide

Keep this file concise; status belongs in `memory-bank/` and `.workflow/`.

## Sources of truth

- Product/content: `docs/game-spec.md`
- Implementation/tasks/checks: `docs/game-plan.md`
- Queue: `.workflow/autopilot-queue.json`
- Durable state: `memory-bank/`
- Loop contract: `.cursor/commands/gsd-autopilot-loop.md`

## Build and run

- Build: not required (static).
- Primary run: `npx --yes serve -l 5173 .`, then open `http://localhost:5173/` (if 5173 is busy, use the Local URL `serve` prints).
- Optional try-first: `start .\index.html` (`file://`) — may fail on Chrome ES modules / import maps; if the world never boots or static fallback appears, use primary serve.
- Test: not configured yet; use task verification from the plan.
- Lint: not configured yet.
- Typecheck: not configured yet.
- Stop gate: existence checks only until real commands exist.
- LAPTOP_LAUNCH: **provisional** until confirmed on the presentation laptop (not verified in this environment).

The `npx` primary can require a one-time network fetch when uncached — pre-cache `serve` on the presentation machine before talk day. Presentation runtime must use vendored Three.js r160 and local/system fonts with no CDN.

## Autopilot defaults

- Implement: `implementer` / `composer-2.5`
- Verify: `skeptic-verifier` / `cursor-grok-4.5-high`
- Gate: `test-runner`, then Task verdict / `cursor-grok-4.5-high` (Opus unavailable; gates use Grok)
- Gate mode: `in_session_grok`
- Research: `multi_path_opportunity_cost`
- Review: `frequent_after_implement`
- Test runner: `gates_and_major_sections`
- Verification: task-scoped except explicit `phase_exit` items

Order is research? → implement → code-review? → skeptic-verify. Never mark done without verifier evidence. The must-ship target is `S2-GE`; Sprint 3 is optional.

## Operational risks

- LAPTOP_LAUNCH provisional: confirm primary serve (and optional `file://`) on the presentation laptop before talk day.
- Preserve the static fallback for WebGL/GPU failure.

## Permissioned setup

Ask before installs, `.codex`/`.claude` or global harness edits, clones, or outside-workspace writes. Give exact commands, targets, risks, and rollback.
