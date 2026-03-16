# CI Triage Workflow for Ambient Code Platform

A systematic workflow for triaging CI failures on Pull Requests, distinguishing between real failures and flaky tests, fixing blocking issues, and managing retests.

## Overview

This workflow helps teams keep their PRs green by:
- Analyzing CI failures and categorizing them by priority (Tier 1 blocking vs Tier 2 flaky)
- Automatically fixing blocking test failures (verify, lint, unit tests, etc.)
- Identifying and retesting flaky e2e/integration tests
- Supporting watch mode for continuous monitoring until all checks pass
- Generating comprehensive triage reports

## Features

### Intelligent Failure Categorization

**Tier 1: Blocking Tests** (Must Pass First)
- verify/lint checks - Code generation, formatting, linting
- unit tests - Unit test suite
- security scans - Security scanning
- docs builds - Documentation builds
- image builds - Container image builds

If Tier 1 fails, e2e tests will likely fail too. Fix these first.

**Tier 2: E2E/Integration Tests** (Often Flaky)
- e2e-* tests
- integration-* tests
- *-upgrade tests
- platform-specific tests (aws, azure, gcp, etc.)

These are frequently flaky due to infrastructure issues.

### Automatic Fixing

The workflow can automatically fix common Tier 1 failures:
- Regenerate code with `make api && make clients`
- Fix formatting with `make fmt`
- Run linters and apply fixes
- Update dependencies
- Run local verification before pushing

### Flaky Test Detection

Analyzes logs for patterns indicating infrastructure/flakiness:
- Timeouts and deadline exceeded
- Network connectivity issues
- Resource provisioning failures
- Quota/capacity errors
- Transient cluster issues

### Watch Mode

Continuous monitoring that:
- Syncs branch at start of each iteration
- Fixes blocking issues automatically
- Retests flaky tests
- Waits for CI completion
- Repeats until all pass or exit condition met

## Getting Started

### Quick Start

1. **Create an Ambient session** pointing to this workflow folder:
   ```bash
   ambient session create --workflow /path/to/ci-triager
   ```

2. **Analyze a PR:**
   ```
   Triage CI failures for PR #123
   ```

3. **Or use watch mode:**
   ```
   Watch PR #123 until all checks pass
   ```

### Commands

All commands accept either a PR number or full PR URL.

#### `/analyze <PR>`

Analyze current CI status and generate a report.

```
/analyze 425
/analyze https://github.com/owner/repo/pull/425
```

**Output:** Report categorizing failures by tier with recommendations.

#### `/fix-blocking <PR>`

Automatically fix Tier 1 blocking test failures.

```
/fix-blocking 425
```

**Actions:**
1. Fetches failure logs
2. Identifies root cause
3. Checks out PR branch
4. Runs checks locally
5. Applies fixes
6. Commits and pushes

**Common fixes:**
- `make verify` → `make api && make clients && make fmt`
- Unit test failures → Fix code/tests
- Lint errors → `make lint-fix`

#### `/retest <PR>`

Trigger retests for flaky E2E/integration tests.

```
/retest 425
/retest 425 --specific e2e-aws
```

**Actions:**
1. Verifies Tier 1 passes (warns if not)
2. Analyzes e2e failures for flaky patterns
3. Posts retest comment to PR
4. Tracks retest count (max 3 per job)

#### `/watch <PR>`

Watch mode - continuous monitoring until all checks pass.

```
/watch 425
/watch 425 --max-iterations 15
```

**Loop:**
1. Sync branch (pull latest changes)
2. Analyze CI status
3. Fix Tier 1 failures OR retest Tier 2 flakiness
4. Wait for CI to complete (polls every 3 min)
5. Repeat until all pass

**Exit conditions:**
- ✅ All checks pass → SUCCESS
- ⏱️ Max iterations → TIMEOUT
- ❌ Same test fails 3+ times → REAL FAILURE
- 🛑 User interrupts → ABORTED

#### `/report <PR>`

Generate comprehensive triage report.

```
/report 425
```

**Includes:**
- Executive summary
- Detailed status by tier
- Root cause analysis with log snippets
- Recommended actions
- Retest history
- Timeline

## Directory Structure

```
ci-triager/
├── .ambient/
│   └── ambient.json          # Workflow configuration
├── .claude/
│   └── commands/             # Slash commands
│       ├── analyze.md
│       ├── fix-blocking.md
│       ├── retest.md
│       ├── watch.md
│       └── report.md
├── templates/
│   └── report-template.md    # Report template
├── artifacts/
│   └── ci-triage/            # Generated outputs
│       ├── report.md
│       ├── fixes.md
│       └── status-log.md
└── README.md                 # This file
```

## Usage Examples

### Example 1: Quick Triage

```
User: Triage CI failures for https://github.com/org/repo/pull/425

Workflow:
→ Analyzes CI status
→ Identifies verify failure (Tier 1)
→ Recommends: /fix-blocking 425
```

### Example 2: Auto-Fix Blocking Issues

```
User: /fix-blocking 425

Workflow:
→ Fetches logs: make verify failed - generated files out of sync
→ Checks out PR branch
→ Runs: make api && make clients
→ Verifies locally: make verify ✓
→ Commits: "fix: regenerate API clients"
→ Pushes to PR branch
```

### Example 3: Handle Flaky Tests

```
User: /retest 425

Workflow:
→ Checks Tier 1: all passing ✓
→ Analyzes e2e-aws failure: "context deadline exceeded" (flaky)
→ Posts comment: /retest-required
→ Updates report with retest history
```

### Example 4: Watch Until Green

```
User: Watch PR #425 until all checks pass

Workflow:
Iteration 1 (12:00 PM)
├── Sync branch: up to date
├── Analyze: verify FAIL
├── Fix: regenerate API (commit abc1234)
└── Wait for CI... ⏳

Iteration 2 (12:15 PM)
├── Sync branch: up to date
├── Analyze: verify ✓, e2e-aws FAIL (flaky)
├── Retest: /retest-required
└── Wait for CI... ⏳

Iteration 3 (12:35 PM)
├── Sync branch: up to date
├── Analyze: ALL PASS ✓
└── ✅ SUCCESS!

Total: 35 minutes, 3 iterations
```

## Artifacts Generated

All outputs are saved in `artifacts/ci-triage/`:

- **report.md** - Comprehensive triage report
  - Executive summary
  - Detailed status by tier
  - Root cause analysis
  - Recommended actions
  - Retest history

- **fixes.md** - Summary of fixes applied
  - Failures addressed
  - Root causes
  - Fixes implemented
  - Commits pushed

- **status-log.md** - Watch mode status log (if using /watch)
  - Iteration timestamps
  - Actions taken
  - CI status snapshots
  - Final outcome

## Common Tier 1 Fixes

| Error Pattern | Cause | Fix |
|---------------|-------|-----|
| `make verify` error | Generated files out of sync | `make api && make clients` |
| `gofmt` differences | Formatting issues | `make fmt` |
| `golangci-lint` errors | Linting failures | `make lint-fix` |
| `go mod tidy` differences | Module issues | `go mod tidy && go mod vendor` |
| deepcopy errors | Missing generated code | `make generate` |
| Unit test failures | Test or code issue | Analyze and fix specific test |

## Flaky Test Patterns

Common patterns indicating flaky infrastructure issues:

```
"context deadline exceeded"
"connection refused"
"failed to create cluster"
"quota exceeded"
"timed out waiting"
"no available capacity"
"cluster provisioning failed"
"network unreachable"
```

## Safety Features

1. **Never skip Tier 1** - Always fixes blocking tests before addressing e2e
2. **Analyze before retest** - Doesn't blindly retest without checking logs
3. **Limit retests** - Max 3 retests per job to avoid infinite loops
4. **Sync before changes** - Always pulls latest before making fixes
5. **Regular push only** - Never uses force push
6. **Local verification** - Runs checks locally before pushing

## CI System Support

The workflow adapts to different CI systems:

### GitHub Actions / Prow
```
/retest-required          # Retest all failing required jobs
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
Re-run from UI or via API.

## Prerequisites

- GitHub CLI (`gh`) for fetching PR and check information
- Git access to the repository
- Ability to push to PR branches
- Make/build tools for the project

## Customization

### Adapt to Your Project

The workflow is designed to be generic but can be customized:

1. **Modify check patterns** in `.ambient/ambient.json` to match your CI job names
2. **Update fix commands** in `.claude/commands/fix-blocking.md` for your build system
3. **Add custom retest commands** in `.claude/commands/retest.md` for your CI platform
4. **Adjust templates** in `templates/` for your reporting needs

### Environment-Specific Adjustments

- **Different build systems**: Update make commands to your build tool (gradle, npm, etc.)
- **Custom CI platforms**: Modify retest command format
- **Project conventions**: Adjust commit message format, branch naming

## Troubleshooting

### "Can't fix the blocking issue"

- Check if error logs are accessible
- Verify local build environment matches CI
- Some issues may require manual intervention
- Escalate to team if automated fix fails

### "Retest limit reached"

- If a test fails 3+ times, it's likely a real failure
- Manually investigate the logs
- May need code changes to fix

### "Watch mode timed out"

- Check if issues are too complex for auto-fixing
- Increase max-iterations if needed
- Consider manual triage for complex failures

## Integration with Other Workflows

This workflow can integrate with:
- **Code review workflows** - Fix failures identified during review
- **Bug fix workflows** - Triage CI failures after applying bug fixes
- **Release workflows** - Ensure all PRs are green before release

## Support

For questions or issues:
- Review this README
- Check command documentation in `.claude/commands/`
- Open an issue at https://github.com/ambient-code/workflows

## License

MIT
