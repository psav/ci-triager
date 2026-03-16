# /watch

Watch mode - continuously monitor CI and fix/retest until all checks pass.

## Usage

```
/watch <PR_NUMBER>
/watch https://github.com/owner/repo/pull/123
/watch <PR_NUMBER> --max-iterations 15
```

## What This Does

Runs continuous triage loop until all checks pass or exit condition met:

1. **Sync Branch**
   - Fetch latest changes from remote
   - Pull and rebase if behind
   - Ensures we have commits from other agents/users

2. **Analyze CI Status**
   - Fetch current check status
   - Categorize failures

3. **Take Action**
   - If Tier 1 fails: fix and push
   - If Tier 2 fails (and Tier 1 passes): analyze and retest if flaky
   - If all pass: exit with success

4. **Wait for CI**
   - Poll check status every 2-3 minutes
   - Wait for all pending checks to complete

5. **Re-evaluate**
   - Once CI completes, check status again
   - Repeat from step 1 until exit condition

## Exit Conditions

- ✅ **SUCCESS**: All required checks pass
- ⏱️ **TIMEOUT**: Max iterations reached (default: 10)
- ❌ **REAL FAILURE**: Same test fails 3+ times with same error
- 🛑 **ABORTED**: User interrupts

## Watch Mode Loop Example

```
Iteration 1 (12:00 PM)
├── Sync branch: pulled 2 commits
├── Analyze: verify FAIL, unit pass, e2e blocked
├── Action: Fix verify failure (regenerated API)
├── Push: commit abc1234
└── Wait for CI... (polls every 3 min)

Iteration 2 (12:15 PM)
├── CI complete: verify pass, unit pass
├── Analyze: e2e-aws FAIL (timeout - flaky)
├── Action: Post /retest-required
└── Wait for CI... (polls every 3 min)

Iteration 3 (12:32 PM)
├── CI complete: ALL PASS
└── ✅ SUCCESS

Total time: 32 minutes, 3 iterations
```

## Status Updates

Provides ongoing updates during watch:
- Current iteration number and time
- Actions taken
- CI status summary
- Estimated progress

## Tracking

Maintains `artifacts/ci-triage/status-log.md` with:
- Timestamp of each iteration
- Actions taken
- CI status at each check
- Final outcome

## Safety Features

- Never exceeds max retests per job (3)
- Always syncs before making changes
- Tracks retest history to detect real failures
- Provides clear exit on permanent failures

## Arguments

- `PR_NUMBER` or `PR_URL` - The pull request to watch
- `--max-iterations N` - Optional: max iterations (default: 10)
- `--poll-interval N` - Optional: minutes between polls (default: 3)

## Context Provided

$ARGUMENTS
