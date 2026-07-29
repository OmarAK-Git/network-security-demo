# Test Runner Result — S0-GE

**Gate:** S0-GE  
**CWD:** C:\Users\oalan\bilal-presentation  
**Runner:** test-runner  
**Date:** 2026-07-29

## Commands

### 1. `Test-Path .\index.html`

| Field | Value |
|-------|-------|
| Exit code | 0 |
| Output | `True` |
| Result | **PASS** |

### 2. `Test-Path .\vendor\three.module.js`

| Field | Value |
|-------|-------|
| Exit code | 0 |
| Output | `True` |
| Result | **PASS** |

### 3. CDN reference check

**Command:**

```powershell
Select-String -Path .\index.html -Pattern "unpkg\.com|fonts\.googleapis" ; if ((Select-String -Path .\index.html -Pattern "unpkg\.com|fonts\.googleapis")) { throw "CDN references remain" }
```

| Field | Value |
|-------|-------|
| Exit code | 0 |
| Output | (no matches; no throw) |
| Result | **PASS** |

### 4. Vendor bundle size

**Command:** `(Get-Item .\vendor\three.module.js).Length`

| Field | Value |
|-------|-------|
| Exit code | 0 |
| Output | `1272972` |
| Threshold | > 100000 (packet) |
| Result | **PASS** |

## Optional: local serve (localhost:5173)

| Field | Value |
|-------|-------|
| HTTP status | 200 |
| Page title | ACME Exposure Hunt |
| Result | **PASS** (confirmed) |

## Summary

| Check | Status |
|-------|--------|
| index.html exists | PASS |
| vendor/three.module.js exists | PASS |
| No CDN references in index.html | PASS |
| Vendor size > 100KB | PASS |
| Title page via localhost:5173 | PASS |

## Overall: **PASS**
