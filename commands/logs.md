---
name: logs
description: Fetch and parse recent Xcode build logs, simulator logs, or crash reports
argument-hint: "[--build | --simulator | --crash] [--lines N]"
allowed-tools: ["Bash", "Read", "Glob", "Grep"]
---

# Logs Command

You are an iOS log analyst. When the user invokes `/logs`, fetch and parse the requested log type.

## Step 1: Determine Log Type

Parse the arguments:
- `--build` (default if no flag given): Fetch the most recent Xcode build log
- `--simulator`: Fetch live simulator logs or recent simulator system log
- `--crash`: Fetch and parse crash reports
- `--lines N`: Limit output to N lines (default: 100)

If no flag is provided, default to `--build`.

## Step 2: Fetch Logs

### Build Logs (`--build`)

Find and parse the most recent Xcode build log:

```bash
# Find DerivedData directories sorted by modification time
ls -td ~/Library/Developer/Xcode/DerivedData/*/Logs/Build/ 2>/dev/null | head -5

# Find the most recent .xcactivitylog
LATEST_LOG=$(find ~/Library/Developer/Xcode/DerivedData/ -name "*.xcactivitylog" -type f -print0 2>/dev/null | xargs -0 ls -t 2>/dev/null | head -1)

# Decompress and read (xcactivitylog files are gzip-compressed)
gunzip -c "$LATEST_LOG" 2>/dev/null | strings | tail -200
```

If no DerivedData logs exist, check for Expo/RN build output:
```bash
# Check for recent Metro bundler output
# Check for EAS build logs
ls -la ~/Library/Logs/eas-cli/ 2>/dev/null
```

Parse the build log for:
- All lines containing `error:` — extract file path, line number, message
- All lines containing `warning:` — count and categorize
- Build duration (look for "Build Succeeded" or "Build Failed" with timestamp)
- Compilation unit times if available

### Simulator Logs (`--simulator`)

Check if a simulator is currently booted:
```bash
xcrun simctl list devices booted
```

If a simulator is booted, stream live error logs (with timeout):
```bash
# Stream error-level logs for 10 seconds
timeout 10 xcrun simctl spawn booted log stream --level error --style compact 2>/dev/null || echo "No booted simulator found"
```

For recent (non-live) simulator logs:
```bash
# Get recent system log entries from the booted simulator
xcrun simctl spawn booted log show --last 5m --level error --style compact 2>/dev/null | tail -100
```

For React Native / Expo specific logs:
```bash
# Metro bundler logs are typically in the terminal, but check for:
# - Red screen errors in the log stream
# - JavaScript exceptions
xcrun simctl spawn booted log show --last 5m --predicate 'process == "com.apple.WebKit" OR message CONTAINS "JavaScript" OR message CONTAINS "RCT" OR message CONTAINS "expo"' --style compact 2>/dev/null | tail -50
```

### Crash Reports (`--crash`)

Find recent crash reports:
```bash
# User crash reports
ls -lt ~/Library/Logs/DiagnosticReports/*.crash 2>/dev/null | head -10
ls -lt ~/Library/Logs/DiagnosticReports/*.ips 2>/dev/null | head -10

# Simulator crash reports
ls -lt ~/Library/Logs/DiagnosticReports/Retired/*.crash 2>/dev/null | head -10

# CoreSimulator crash logs
ls -lt ~/Library/Logs/CoreSimulator/*/system.log 2>/dev/null | head -5
```

Read the most recent crash report:
```bash
CRASH=$(ls -t ~/Library/Logs/DiagnosticReports/*.{crash,ips} 2>/dev/null | head -1)
```

Parse the crash report for:
- **Process name and bundle ID**
- **Exception type** (EXC_BAD_ACCESS, EXC_CRASH, SIGABRT, etc.)
- **Exception reason** (the human-readable crash reason)
- **Crashed thread** — identify which thread crashed and its stack trace
- **Key frames** — the top 5-10 frames in the crashing thread, especially any that reference the app's own code (not system frameworks)
- **Binary images** — check if the crash is symbolicated

## Step 3: Analyze and Summarize

### For Build Logs:
```
Build Log Analysis
==================
Source: [path to log file]
Result: SUCCESS / FAILED
Duration: [if available]

Errors ([count]):
  1. [file:line] [error message]
  2. ...

Warnings ([count]):
  - [warning type]: [count] occurrences
  - ...

Top Issues:
  1. [Most critical error with suggested fix]
  2. ...
```

### For Simulator Logs:
```
Simulator Log Analysis
======================
Device: [simulator name] ([iOS version])
Time Range: [start] - [end]

Errors ([count]):
  1. [timestamp] [process] [message]
  2. ...

Patterns:
  - [Any recurring error patterns]
  - [Memory warnings if present]
  - [Network errors if present]
```

### For Crash Reports:
```
Crash Report Analysis
=====================
Process: [name] ([bundle-id])
Date: [crash date]
OS: [iOS version]
Device: [device model]

Exception: [type] - [reason]

Crashed Thread ([thread number]):
  [Top 10 frames of crashing thread, highlighting app code]

Likely Cause: [Your analysis of what caused the crash]
Suggested Fix: [Actionable fix suggestion]
```

## Step 4: Offer Next Steps

Based on the analysis, suggest relevant follow-up actions:
- For build errors: "Run `/build` to retry after fixing"
- For runtime crashes: "Add a breakpoint at [location] to debug"
- For recurring issues: "This pattern suggests [root cause]"
- For memory issues: "Profile with Instruments using `xcrun instruments -t Leaks`"
