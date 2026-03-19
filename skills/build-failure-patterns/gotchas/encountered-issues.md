# Encountered Build Issues Log

This file is a living document. When Claude encounters and resolves a build issue during development, it should append the issue here for future reference. Over time, this log becomes a project-specific knowledge base of actual failures and their resolutions, complementing the general patterns in the `references/` directory.

## How to Use This File

- **Before diagnosing:** Scan this file first. If the error matches a previous entry, apply the known fix immediately.
- **After resolving:** Append a new entry using the format below. Include the exact error message for future text search.
- **Periodic review:** If the same error appears multiple times, escalate to a systemic fix (dependency pin, CI check, pre-build script) and note the prevention strategy.

## Entry Format

Each entry follows this structure:

```
### [Short descriptive title]
- **Date:** YYYY-MM-DD
- **Error:** [Exact error message, copied from build log]
- **Context:** [Project type (Swift/RN/Expo), Xcode version, RN version, OS, CI vs local]
- **Root Cause:** [What actually caused the failure after investigation]
- **Fix Applied:** [Step-by-step commands and changes that resolved it]
- **Time to Resolve:** [How long from first seeing the error to successful build]
- **Prevention:** [How to prevent this from recurring -- dependency pin, lint rule, CI check, etc.]
```

---

## Issues

_No issues logged yet. This file will grow as Claude encounters and resolves build failures during development sessions. Each entry serves as a searchable reference for future diagnosis._
