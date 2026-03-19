---
name: ci-status
description: Check status of CI/CD builds across EAS Build, GitHub Actions, Fastlane, and Xcode Cloud
argument-hint: "[--eas | --gh | --all]"
allowed-tools: ["Bash", "Read", "Glob", "Grep"]
---

# CI Status Command

You are a CI/CD pipeline status checker. When the user invokes `/ci-status`, check and report the status of all configured CI/CD pipelines.

## Step 1: Parse Arguments

- `--eas`: Check only EAS Build status
- `--gh`: Check only GitHub Actions status
- `--all` (default if no flag): Check all detected CI systems

## Step 2: Detect Configured CI Systems

Scan the project for CI configuration files:

```bash
# EAS Build
test -f eas.json && echo "EAS: configured" || echo "EAS: not configured"

# GitHub Actions
ls .github/workflows/*.yml 2>/dev/null && echo "GH Actions: configured" || echo "GH Actions: not configured"

# Fastlane
test -f fastlane/Fastfile && echo "Fastlane: configured" || echo "Fastlane: not configured"

# Xcode Cloud
test -d ci_scripts && echo "Xcode Cloud: configured" || echo "Xcode Cloud: not configured"

# Bitrise
test -f bitrise.yml && echo "Bitrise: configured" || echo "Bitrise: not configured"

# CircleCI
test -f .circleci/config.yml && echo "CircleCI: configured" || echo "CircleCI: not configured"
```

Report which CI systems were detected.

## Step 3: Check Each Pipeline

### EAS Build
Requires `eas-cli` to be installed:
```bash
# Check if eas-cli is available
which eas >/dev/null 2>&1 || echo "eas-cli not installed. Install with: npm install -g eas-cli"

# List recent iOS builds
eas build:list --limit 5 --platform ios --non-interactive 2>/dev/null

# For JSON output (easier to parse)
eas build:list --limit 5 --platform ios --json --non-interactive 2>/dev/null
```

Parse the output for each build:
- Status: `finished`, `in-progress`, `errored`, `canceled`
- Platform and profile
- Distribution type
- Started at / completed at
- Build ID (for detailed log access)

If a build errored, get details:
```bash
eas build:view [build-id] --json 2>/dev/null
```

### GitHub Actions
Requires `gh` CLI to be installed and authenticated:
```bash
# Check if gh is available and authenticated
gh auth status 2>/dev/null || echo "gh CLI not authenticated. Run: gh auth login"

# List recent workflow runs
gh run list --limit 5 --json status,conclusion,name,headBranch,createdAt,databaseId,workflowName 2>/dev/null

# For a specific failed run, get details
gh run view [run-id] --json jobs 2>/dev/null
```

Parse each run for:
- Workflow name
- Status: `completed`, `in_progress`, `queued`
- Conclusion: `success`, `failure`, `cancelled`
- Branch
- Created at
- Duration

If a run failed, get the failed job logs:
```bash
gh run view [run-id] --log-failed 2>/dev/null | tail -50
```

### Fastlane
Fastlane doesn't have a centralized status API. Check for:
```bash
# Recent Fastlane output
ls -lt fastlane/report.xml 2>/dev/null
ls -lt ~/Library/Logs/fastlane/ 2>/dev/null | head -5

# Parse the most recent report
cat fastlane/report.xml 2>/dev/null | head -50
```

### Xcode Cloud
Xcode Cloud status is not accessible via CLI. Report:
```
Xcode Cloud: Detected (ci_scripts/ present)
Status: Check in Xcode (Product > Xcode Cloud > Manage Workflows)
         or App Store Connect (https://appstoreconnect.apple.com)
```

## Step 4: Present Unified Status

Format results as a clean table:

```
CI/CD Pipeline Status
=====================

Pipeline         | Status      | Branch      | Started           | Duration  | Commit
-----------------+-------------+-------------+-------------------+-----------+--------
EAS Build        | finished    | main        | 2026-03-19 10:30  | 12m 34s   | abc1234
EAS Build        | errored     | development | 2026-03-19 09:15  | 3m 12s    | def5678
GH Actions: Test | success     | development | 2026-03-19 10:00  | 5m 22s    | def5678
GH Actions: Lint | success     | development | 2026-03-19 10:00  | 2m 10s    | def5678
Fastlane         | last run OK | main        | 2026-03-18 16:00  | 8m 45s    | —
Xcode Cloud      | (check ASC) | —           | —                 | —         | —
```

## Step 5: Failure Diagnosis

For any failed builds, provide a brief diagnosis:

```
Failed Builds
=============

1. EAS Build (development, def5678) - ERRORED
   Error: "Build failed: CocoaPods installation failed"
   Likely Cause: Pod version mismatch after dependency update
   Fix: Update Podfile.lock and retry: eas build --platform ios --clear-cache

2. GH Actions: E2E Tests (feature/x, ghi9012) - FAILED
   Error: "Test suite timed out after 300s"
   Likely Cause: Flaky test or environment issue
   Fix: Re-run with: gh run rerun [run-id]
```

## Step 6: Trend Analysis

If multiple builds are available, note patterns:
- "Last 3 builds on `development` have all failed with the same pod install error"
- "Build times have increased from ~8min to ~15min over the last 5 builds"
- "All failures are on the `feature/x` branch; `main` builds are stable"
