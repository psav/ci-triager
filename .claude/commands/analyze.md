# /analyze

Analyze the current CI status for a Pull Request.

## Usage

```
/analyze <PR_NUMBER>
/analyze https://github.com/owner/repo/pull/123
```

## What This Does

1. **Fetch PR Information**
   - Get repository context
   - Fetch all CI checks for the PR
   - Parse check statuses and links

2. **Categorize Failures**
   - Tier 1 (Blocking): verify, unit, security, docs, images
   - Tier 2 (E2E/Integration): e2e-*, integration-*, upgrade tests
   - Tier 3 (Other): build pipelines, bots, merge checks

3. **Generate Report**
   - Summary by tier
   - List of passing/failing checks
   - Diagnosis of root issues
   - Recommended next actions

## Output

Creates `artifacts/ci-triage/report.md` with:
- CI status summary
- Failures categorized by tier
- Diagnosis and recommendations
- Commands to run next

## Example

```
/analyze 425

## CI Triage Report for PR #425

### Summary
- **Tier 1 (Blocking):** 1 failing, 4 passing
- **Tier 2 (E2E):** 7 failing (blocked by Tier 1)
- **Diagnosis:** verify failure is blocking all e2e tests

### Tier 1 Status
| Test | Status | Action |
|------|--------|--------|
| verify | FAIL | Fix required |
| unit | pass | - |
| security | pass | - |

### Recommended Action
Run `/fix-blocking` to address the verify failure.
```

## Arguments

- `PR_NUMBER` or `PR_URL` - The pull request to analyze

## Context Provided

$ARGUMENTS
