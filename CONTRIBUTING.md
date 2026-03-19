# Contributing to xcode-dev

Thanks for your interest in making this plugin better! Whether you're adding a new build failure pattern, writing an SDK guide, or improving existing documentation — every contribution helps the community ship iOS apps faster.

## How to contribute

### 1. Fork and clone

```bash
gh repo fork mustafa-boorenie/xcode-dev --clone
cd xcode-dev
```

### 2. Make your changes

See the sections below for guidelines on each contribution type.

### 3. Submit a PR

```bash
git checkout -b my-contribution
git add .
git commit -m "add: description of your change"
gh pr create --title "Your change title" --body "What you added and why"
```

---

## Contribution Types

### Adding build failure patterns

**Where:** `skills/build-failure-patterns/references/`

Pick the right file:
- `swift-compilation-errors.md` — Swift/Xcode compilation errors
- `linking-and-signing-errors.md` — Linker and code signing errors
- `react-native-build-errors.md` — React Native / Expo build errors

**Format:**

```markdown
### Error: [exact error message as it appears in Xcode/terminal]
**Category:** Compilation | Linking | Signing | Resource
**Frequency:** Common | Moderate | Rare
**Cause:** [Why this happens — be specific]
**Fix:**
1. [Step-by-step resolution]
2. [Include exact commands where possible]
**Related:** [Other errors that often co-occur]
```

**Tips:**
- Include the *exact* error message users would see — this is how Claude matches patterns
- Be specific about the cause, not just "misconfiguration"
- Include the fix as numbered steps with actual commands
- If you found this on StackOverflow or GitHub Issues, the pattern is probably common enough to include

---

### Adding RN/Expo gotchas

**Where:** `skills/react-native-xcode/gotchas/common-gotchas.md`

**Format:**

```markdown
### [Descriptive title]
**Symptom:** What the user sees (exact error message or behavior)
**Cause:** Why it happens
**Fix:** How to resolve it (step-by-step)
**Prevention:** How to avoid it in the future
```

**Tips:**
- Lead with the symptom — that's what people search for
- The "Prevention" field is what makes this more useful than StackOverflow

---

### Adding SDK guides

**Where:** `skills/ios-sdk-ecosystem/references/`

Create a new file named `[sdk-name]-guide.md` and follow this structure:

```markdown
# [SDK Name] Integration Guide

## Installation

### Expo
[expo install command]

### Bare React Native
[npm/yarn install + pod install]

### Native Swift
[SPM or CocoaPods]

## Configuration
[Key setup steps with code examples]

## Common Issues

### Issue: [Description]
**Symptom:** [What you see]
**Cause:** [Why]
**Fix:** [How to resolve]

## Error Codes
[If the SDK has specific error codes, document them with meanings]

## Version Compatibility
[Notable version constraints or breaking changes]
```

Then add a brief entry in `skills/ios-sdk-ecosystem/SKILL.md` under the appropriate tier.

---

### Adding CI/CD templates

**Where:** `skills/ci-cd-workflows/references/`

For GitHub Actions, add to `github-actions-templates.md`. For other providers, create a new reference file.

**Requirements:**
- Templates must be complete and runnable (not pseudocode)
- Include comments explaining non-obvious steps
- Note any required secrets/environment variables
- Test the template if possible before submitting

---

### Adding App Store rejection reasons

**Where:** `skills/app-store-submission/references/rejection-reasons.md`

**Format:**

```markdown
### [Guideline Number]: [Guideline Name]
**Frequency:** Very Common | Common | Moderate | Rare
**What triggers it:** [Specific scenarios that cause this rejection]
**How to fix:** [Step-by-step resolution]
**Prevention:** [How to avoid this before submitting]
**Example:** [Real-world scenario]
```

---

### Adding signing error patterns

**Where:** `skills/code-signing/references/signing-troubleshooting.md`

**Format:**

```markdown
### Error: [exact error message]
**When:** [build | archive | distribute | install]
**Cause:** [Root cause]
**Diagnosis:** [How to verify this is the issue]
**Fix:** [Step-by-step]
**Prevention:** [How to avoid it]
```

---

### Improving existing skills

If you want to improve a SKILL.md file:

- Keep the description in third-person ("This skill should be used when...")
- Write the body in imperative form ("Run this command", "Check this setting")
- Don't add self-referential text ("This skill covers..." — just cover it)
- Reference supporting files explicitly ("For details, see `references/foo.md`")
- Keep core SKILL.md lean (~1,500-2,000 words) — put deep dives in `references/`

---

## Style Guidelines

### Writing

- **Be direct.** "Run `pod install --repo-update`" not "You might want to try running..."
- **Be specific.** Include exact error messages, exact commands, exact file paths
- **Be actionable.** Every pattern should have a fix. If you don't know the fix, note it as "Investigation needed"
- **Use imperative form.** "Check the Podfile" not "The Podfile should be checked"

### Formatting

- Use `###` headers for individual patterns/entries
- Use `**Bold:**` for field labels (Symptom, Cause, Fix, etc.)
- Use fenced code blocks with language tags for code/commands
- Use tables for structured comparisons

### Naming

- Files: `kebab-case.md`
- Directories: `kebab-case/`
- Keep names descriptive and searchable

---

## What we're looking for

High-value contributions that help the most people:

- Error patterns that took you hours to debug
- SDK gotchas that aren't well-documented elsewhere
- CI/CD configurations that actually work in production
- App Store rejection experiences with what you learned
- Code signing scenarios that are confusing or underdocumented

---

## Questions?

Open an issue on GitHub or submit a PR and we'll work through it together.
