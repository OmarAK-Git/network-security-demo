# Code Review Packet — S0-T1

## Role
You are the **code-reviewer**. You did not write this code. Review fresh.

## Task
S0-T1: Vendor Three.js and stub index.html

## Goal / acceptance
1. vendor/three.module.js exists and is non-trivial size.
2. index.html import map has no unpkg.com, jsdelivr, or Google Fonts URLs.
3. Opening the file or local serve shows title chrome without a console 404 on Three.

## Scope / files_allowed
index.html, vendor/

## Spec
docs/game-plan.md S0-T1; docs/game-spec.md offline/stack sections.

## Review order
1. Spec compliance
2. Correctness
3. Security
4. Simplicity
5. Tests (task verify commands)

## Deliverable
Write `.workflow/S0-T1/results/code-review-result.md` with Critical / Important / Minor findings (or auditable no-findings). Verdict: PASS | BLOCK

Do not modify code. Do not update queue.
