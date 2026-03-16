# CI Triage Report for PR #{{PR_NUMBER}}

**Generated:** {{TIMESTAMP}}
**PR:** {{PR_URL}}
**Branch:** {{BRANCH_NAME}}
**Repository:** {{REPO_SLUG}}

## Executive Summary

- **Overall Status:** {{OVERALL_STATUS}}
- **Required Checks:** {{TOTAL_CHECKS}} total, {{PASSING_CHECKS}} passing, {{FAILING_CHECKS}} failing
- **Tier 1 (Blocking):** {{TIER1_STATUS}}
- **Tier 2 (E2E/Integration):** {{TIER2_STATUS}}
- **Tier 3 (Other):** {{TIER3_STATUS}}

## Detailed Status

### Tier 1: Blocking Tests {{TIER1_ICON}}

| Test | Status | Duration | Action |
|------|--------|----------|--------|
{{TIER1_CHECKS}}

### Tier 2: E2E/Integration Tests {{TIER2_ICON}}

| Test | Status | Duration | Action |
|------|--------|----------|--------|
{{TIER2_CHECKS}}

### Tier 3: Other Checks {{TIER3_ICON}}

| Test | Status | Duration | Action |
|------|--------|----------|--------|
{{TIER3_CHECKS}}

## Root Cause Analysis

{{ROOT_CAUSE_SECTIONS}}

## Recommended Actions

{{RECOMMENDED_ACTIONS}}

## Retest History

{{RETEST_HISTORY}}

## Timeline

- **Started:** {{START_TIME}}
- **Latest Update:** {{LATEST_UPDATE}}
- **Duration:** {{DURATION}}

---
**Next Steps:** {{NEXT_STEPS}}
