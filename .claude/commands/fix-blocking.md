# /fix-blocking

Fix Tier 1 blocking test failures (verify, unit, lint, etc.).

## Usage

```
/fix-blocking <PR_NUMBER>
/fix-blocking https://github.com/owner/repo/pull/123
```

## What This Does

1. **Analyze Blocking Failures**
   - Identify which Tier 1 tests are failing
   - Fetch build logs and error messages
   - Determine root cause

2. **Checkout PR Branch**
   - Fetch and checkout the PR branch
   - Ensure branch is up-to-date with latest changes

3. **Run Checks Locally**
   - Run failing check locally (make verify, make test, etc.)
   - Reproduce the failure

4. **Apply Fixes**
   - Fix verify issues: run make api, make clients, make fmt
   - Fix unit test failures: modify failing tests or code
   - Fix lint issues: run linters and apply fixes

5. **Verify Fix Locally**
   - Re-run checks to confirm fix works
   - Run full test suite if needed

6. **Commit and Push**
   - Create descriptive commit message
   - Push fix to PR branch
   - Trigger CI re-run

## Common Fixes

| Error Pattern | Cause | Fix |
|---------------|-------|-----|
| `make verify` error | Generated files out of sync | `make api && make clients` |
| `gofmt` differences | Formatting issues | `make fmt` |
| `golangci-lint` errors | Linting failures | `make lint-fix` |
| `go mod tidy` differences | Module issues | `go mod tidy && go mod vendor` |
| deepcopy errors | Missing generated code | `make generate` |
| Unit test failures | Test or code issue | Fix and verify |

## Output

Creates `artifacts/ci-triage/fixes.md` documenting:
- Failures addressed
- Root causes identified
- Fixes applied
- Commits pushed

## Safety

- Always syncs branch before making changes
- Runs checks locally before pushing
- Uses regular push (never force push)
- Creates descriptive commit messages

## Arguments

- `PR_NUMBER` or `PR_URL` - The pull request to fix

## Context Provided

$ARGUMENTS
