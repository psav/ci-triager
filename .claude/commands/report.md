# /report

Generate a detailed CI triage report for a Pull Request.

## Usage

```
/report <PR_NUMBER>
/report https://github.com/owner/repo/pull/123
```

## What This Does

Creates a comprehensive triage report including:

1. **Executive Summary**
   - Overall CI health
   - Number of passing/failing checks
   - Tier breakdown

2. **Detailed Status**
   - Tier 1 (Blocking) tests with status
   - Tier 2 (E2E/Integration) tests with status
   - Tier 3 (Other) checks

3. **Root Cause Analysis**
   - Identified failure causes
   - Log snippets for key failures
   - Patterns detected (real vs flaky)

4. **Recommended Actions**
   - Immediate fixes needed
   - Retests to trigger
   - Investigation required

5. **Retest History**
   - Jobs that have been retested
   - Number of retests per job
   - Success/failure pattern

6. **Timeline**
   - When checks started
   - Duration of runs
   - Last update time

## Report Format

```markdown
# CI Triage Report for PR #123

**Generated:** 2026-03-16 14:30 UTC
**PR:** https://github.com/owner/repo/pull/123
**Branch:** feature/new-api

## Executive Summary

- **Overall Status:** ❌ FAILING
- **Required Checks:** 12 total, 10 passing, 2 failing
- **Tier 1 (Blocking):** ❌ 1 failing
- **Tier 2 (E2E/Integration):** ⚠️ 1 failing (likely flaky)

## Detailed Status

### Tier 1: Blocking Tests ❌

| Test | Status | Duration | Action |
|------|--------|----------|--------|
| ci/verify | ❌ FAIL | 3m 45s | FIX REQUIRED |
| ci/unit | ✅ pass | 8m 12s | - |
| ci/security | ✅ pass | 5m 03s | - |
| ci/lint | ✅ pass | 2m 15s | - |

### Tier 2: E2E/Integration Tests

| Test | Status | Duration | Action |
|------|--------|----------|--------|
| e2e-aws | ⚠️ FAIL | 45m 20s | RETEST (flaky) |
| e2e-azure | ⏸️ pending | - | (blocked) |
| integration | ⏸️ pending | - | (blocked) |

## Root Cause Analysis

### ci/verify Failure

**Error:**
```
make: *** [verify] Error 1
Generated files out of sync:
  - api/v1beta1/zz_generated.deepcopy.go
```

**Root Cause:** API changes require regeneration of client code

**Fix:** Run `make api && make clients`

### e2e-aws Failure

**Error:**
```
context deadline exceeded waiting for cluster ready
```

**Analysis:** Infrastructure timeout - known flaky pattern

**Recommendation:** Retest with `/retest ci/prow/e2e-aws`

## Recommended Actions

1. **Fix Tier 1 blocking issue:**
   ```
   /fix-blocking 123
   ```

2. **After Tier 1 passes, retest flaky e2e:**
   ```
   /retest 123
   ```

3. **Or use watch mode:**
   ```
   /watch 123
   ```

## Retest History

| Job | Retests | Last Status | Pattern |
|-----|---------|-------------|---------|
| e2e-aws | 1 | FAIL | timeout (flaky) |

## Timeline

- **Started:** 2026-03-16 13:45 UTC
- **Latest Update:** 2026-03-16 14:28 UTC
- **Duration:** 43 minutes

---
**Next Steps:** Run `/fix-blocking 123` to address verify failure
```

## Output

Creates `artifacts/ci-triage/report.md` with comprehensive analysis.

## Arguments

- `PR_NUMBER` or `PR_URL` - The pull request to report on

## Context Provided

$ARGUMENTS
