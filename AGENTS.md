# Agent Autopilot

This repository uses `ultimate-agentic-workflow` for non-trivial coding work.

## Project and sources of truth

- Product: **ACME Exposure Hunt**, a solo ~10-minute Three.js presentation game.
- Spec: `docs/game-spec.md`.
- Plan and verification: `docs/game-plan.md`.
- Durable context: `memory-bank/`.
- Queue and run evidence: `.workflow/autopilot-queue.json` and `.workflow/`.
- Source target: root `index.html` plus vendored Three.js r160 under `vendor/`.

The docs are authoritative. Project status into the memory bank; do not silently change locked decisions.

## Commands

- Build: not required (static).
- Run: `start .\index.html`.
- Run fallback: `npx --yes serve -l 5173 .` (may need one-time network fetch if uncached).
- Test: not configured yet; use plan task checks and the existence stop gate.
- Lint: not configured yet.
- Typecheck: not configured yet.

## Delivery constraints

- Offline-first at runtime: Three.js r160 must be vendored locally; no CDN or Google Fonts.
- Presentation-day play must not require `npm install` or a package.json.
- Keep the complete static WebGL fallback.
- Do not start optional Sprint 3 polish before the `S2-GE` ship gate passes.

## Workflow

- T0: answer or tiny safe edit directly.
- T1: write a durable one-line goal, execute, and verify.
- T2: spec/plan-driven implementation with task-scoped verification.
- T3: full `.workflow/` traceability, explicit risk gates, review, reflection, and archive.

Autopilot task order: research when triggered → implement → code-review after code changes → fresh skeptic verification. Normal tasks use task-scoped verification; only explicit `phase_exit` items run gate checks. Never mark done without verifier evidence.

Defaults:

- `implementation_model`: `composer-2.5`
- `verification_model`: `cursor-grok-4.5-high`
- `gate_model`: `cursor-grok-4.5-high` (Opus unavailable; gates use Grok)
- `gate_run_mode`: `in_session_grok`
- `researcher_policy`: `multi_path_opportunity_cost`
- `code_review_policy`: `frequent_after_implement`
- `test_runner_policy`: `gates_and_major_sections`

Without `--stop-before-gate`, gates run `test-runner` and then a Grok Task verdict in-session (`cursor-grok-4.5-high`). Opus unavailable; gates use Grok.

## Permissioned setup

Ask before dependency installs, edits to `.codex`/`.claude` or global harness config, clones, or writes outside the workspace. Include exact commands, targets, network/data risks, and rollback.

Keep live state in durable files. Do not claim completion without fresh verification evidence. Operational details belong in `OPS.md`.
