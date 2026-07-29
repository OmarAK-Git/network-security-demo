# Workflow Plan — S3-GE

## Goal

Confirm optional polish did not break the shippable demo.

## Success Criteria

- [ ] resetGame / warps / showFallback still present and working
- [ ] POLISH_DRY_RUN functional PASS
- [ ] Gate verdict via Grok (not Opus)

## Constraints

- Verify-only; no implementer
- Gate model: `cursor-grok-4.5-high` / `in_session_grok`
- Depends on S3-T1 and S3-T2

## Agent Plan

- Test runner: required first
- Gate verdict: Grok in-session
- Implementer: skipped

## Verification

| Check | Command | Required | Status |
| --- | --- | --- | --- |
| Markers | Select-String resetGame\|collectGem\|showFallback count | yes | pending |
| Manual | POLISH_DRY_RUN via browser | yes | pending |
