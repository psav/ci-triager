# /retest

Trigger retests for flaky E2E/integration tests.

## Usage

```
/retest <PR_NUMBER>
/retest https://github.com/owner/repo/pull/123
/retest <PR_NUMBER> --specific e2e-aws
```

## What This Does

1. **Verify Tier 1 Passes**
   - Check that all blocking tests are passing
   - Warn if Tier 1 failures exist (must fix those first)

2. **Analyze E2E Failures**
   - Fetch logs for failing e2e/integration tests
   - Check for flaky patterns:
     - "context deadline exceeded"
     - "connection refused"
     - "failed to create cluster"
     - "quota exceeded"
     - "timed out waiting"
     - "no available capacity"

3. **Determine Retest Strategy**
   - If specific test provided: retest only that test
   - If multiple flaky tests: use `/retest-required` for all
   - If real failure detected: report to user for investigation

4. **Trigger Retest**
   - Post retest command as PR comment
   - Track retest count per job
   - Limit retests (max 3 per job)

## Retest Commands by CI System

### GitHub Actions / Prow
```
/retest-required          # Retest all required (failing) jobs
/retest ci/prow/e2e-aws   # Retest specific job
/test ci/prow/verify      # Run specific job
```

### GitLab CI
```
/retry                    # Retry failed jobs
```

### Jenkins
```
retest this please        # Common retest trigger
```

### CircleCI
Re-run from UI or via API

## Flaky Test Detection

Analyzes logs for patterns indicating infrastructure/flakiness:
- Timeouts and deadline exceeded
- Network connectivity issues
- Resource provisioning failures
- Quota/capacity errors
- Transient cluster issues

If a test fails 3+ times with the same error, it's likely a real failure.

## Output

Updates `artifacts/ci-triage/report.md` with:
- Flaky tests identified
- Retest commands posted
- Retest history per job

## Arguments

- `PR_NUMBER` or `PR_URL` - The pull request to retest
- `--specific <job-name>` - Optional: retest only specific job

## Context Provided

$ARGUMENTS
