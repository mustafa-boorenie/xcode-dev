# xcode-dev

A comprehensive Xcode development companion plugin for [Claude Code](https://claude.com/claude-code).

Build, debug, deploy, and ship iOS apps faster — whether you're writing native Swift, React Native, or Expo. This plugin gives Claude deep knowledge of the Apple development ecosystem so it can actively help you fix build failures, navigate code signing, submit to the App Store, and manage CI/CD pipelines.

---

## Why this plugin?

If you've ever spent hours debugging a cryptic Xcode linker error, fighting provisioning profiles, or figuring out why your EAS Build works locally but fails in the cloud — this plugin exists so Claude can solve those problems for you.

**The problem:** Claude Code is great at writing code, but it doesn't inherently know the intricacies of Xcode build settings, CocoaPods resolution order, App Store Review Guidelines, or why RevenueCat throws Error 23.

**The solution:** 38 files of curated, structured knowledge covering 70+ build failure patterns, 30 App Store rejection reasons, SDK integration guides, CI/CD templates, and more — all organized so Claude activates the right knowledge at the right time.

### What makes this different from XcodeBuildMCP?

This plugin **includes** XcodeBuildMCP (78+ Xcode tools by Sentry) and layers on top:

| XcodeBuildMCP alone | xcode-dev adds |
|---------------------|----------------|
| Can run `xcodebuild` | Knows *why* a build failed and how to fix it |
| Can list simulators | Knows Expo/RN-specific simulator gotchas |
| Can execute tests | Knows common test failure patterns and CI configuration |
| No App Store knowledge | 30 rejection reasons with prevention strategies |
| No SDK knowledge | Deep guides for RevenueCat, PostHog, Firebase, Sentry, etc. |
| No CI/CD awareness | Templates for EAS Build, GitHub Actions, Fastlane, Xcode Cloud |

---

## Quick Start

### 1. Install

```bash
# Clone the plugin
git clone https://github.com/mustafa-boorenie/xcode-dev.git

# Run Claude Code with the plugin
claude --plugin-dir ./xcode-dev
```

### 2. Verify it's working

```
/xcode-dev:doctor
```

This runs a full environment health check — Xcode version, CLI tools, CocoaPods, Node.js, simulators, code signing identities, disk space, and more.

### 3. Start using it

Just work normally. The plugin activates automatically based on what you're doing:

- **Building?** Run `/xcode-dev:build` or just use `xcodebuild` — if it fails, the plugin auto-diagnoses
- **Code signing issues?** Ask "how do I fix this provisioning profile error" — the code-signing skill activates
- **Submitting to App Store?** Ask "prepare my app for App Store submission" — you get the full checklist
- **Setting up CI?** Ask "configure GitHub Actions for my iOS app" — you get ready-to-use workflow templates

---

## What's Inside

### Commands

Five slash commands for common iOS development tasks:

| Command | What it does |
|---------|-------------|
| `/xcode-dev:build` | Builds your project. Auto-detects whether it's Expo, React Native, or native Swift and runs the right toolchain. Parses errors on failure. |
| `/xcode-dev:run` | Builds and launches on an iOS Simulator (or connected device). Auto-selects the latest iPhone simulator if you don't specify one. |
| `/xcode-dev:logs` | Fetches and parses Xcode build logs, simulator console logs, or crash reports. Summarizes errors and suggests fixes. |
| `/xcode-dev:ci-status` | Checks build status across all your CI pipelines — EAS Build, GitHub Actions, Fastlane, Xcode Cloud. Shows a unified status table. |
| `/xcode-dev:doctor` | Runs 12 environment health checks: Xcode, CLI tools, CocoaPods, Node, simulators, signing, disk space, and more. Reports pass/warn/fail with fix suggestions. |

### Agents

Two autonomous agents that work on your behalf:

**build-failure-analyst** (auto-triggers on build failure)
- Parses the full error output
- Classifies the error (compilation, linking, signing, resource, configuration)
- Cross-references 70+ known failure patterns
- Applies safe fixes automatically (Podfile changes, build settings, import fixes)
- Asks you before touching critical code (auth, payments, navigation, >10% of codebase)
- Logs novel issues to the gotchas file for future reference

**ci-monitor** (on request)
- Detects which CI systems you have configured
- Checks status via `eas build:list` and `gh run list`
- Reports in a unified table with failure diagnosis

### Skills

Seven knowledge areas that activate automatically when relevant:

#### xcode-swift
Everything about modern Xcode (16+/26+) and Swift development. Project structure (xcodeproj vs xcworkspace), build settings and xcconfig files, Swift 6 concurrency, SwiftUI patterns (#Preview, @Observable, NavigationStack), AppDelegate/Storyboard, and SPM/CocoaPods management.

**Includes:** Build settings reference, xcodebuild CLI cheatsheet

#### react-native-xcode
Expo-first React Native iOS development. This is the most opinionated skill — it recommends Expo managed workflow as the primary path and documents exactly when and how to drop to bare React Native.

Covers: `expo prebuild`, EAS Build/Submit, Metro bundler, Podfile patterns, Hermes vs JSC, native module bridging (Expo Modules API), autolinking, and the New Architecture (Turbo Modules, Fabric).

**Includes:** Expo-to-bare migration guide, Podfile recipe book, 16 common gotchas with symptom/cause/fix/prevention

#### build-failure-patterns
A curated database of 70+ iOS build failure patterns organized by category:

- **Swift compilation errors** (26 patterns) — type mismatches, @Sendable violations, macro failures, module maps
- **Linker and signing errors** (21 patterns) — undefined symbols, framework not found, provisioning mismatches
- **React Native build errors** (22 patterns) — Metro resolver, Hermes, Flipper, EAS Build, New Architecture

Each pattern includes the exact error message, frequency, cause, step-by-step fix, and related errors.

**Self-updating:** Includes an `encountered-issues.md` gotcha file that grows as Claude encounters and resolves new build failures in your projects.

#### ci-cd-workflows
Setup and configuration for all major iOS CI/CD systems:

- **EAS Build** — eas.json profiles, credentials, custom build steps, environment variables
- **GitHub Actions** — 6 ready-to-use workflow templates (basic build, TestFlight deploy, PR checks, matrix builds)
- **Fastlane** — Fastfile structure, match (code signing), gym, pilot, deliver
- **Xcode Cloud** — Workflows, ci_scripts hooks, artifact management

#### app-store-submission
The full App Store submission lifecycle:

- Pre-submission checklist (icons, Info.plist keys, deployment target)
- TestFlight (internal vs external, beta review, tester limits)
- App Store Connect (metadata, screenshots by device, pricing, categories)
- **30 common rejection reasons** with frequency, triggers, fixes, and prevention
- **Human Interface Guidelines checklist** — visual design, navigation, accessibility, privacy
- Privacy nutrition labels, App Tracking Transparency, export compliance
- Phased release strategy and post-launch monitoring

#### ios-sdk-ecosystem
Integration guides for the SDKs iOS developers use most:

| Tier | SDKs | Coverage |
|------|------|----------|
| **Deep** | RevenueCat, PostHog, Clerk, Firebase, Sentry | Installation, config, FAQs, error codes, version compat |
| **Setup + gotchas** | Stripe, OneSignal, Amplitude, Segment, Mixpanel | Installation, common errors |
| **Brief reference** | Auth0, Supabase, Expo Updates, CodePush | When to use, basic setup |

**Includes:** Deep-dive guides for RevenueCat (all error codes, paywall patterns, sandbox testing), PostHog (feature flags, session replay, event tracking), and Firebase+Sentry (Crashlytics, push notifications, source maps)

#### code-signing
The complete iOS code signing ecosystem:

- Certificate types (Development, Distribution) and provisioning profiles (Development, Ad Hoc, App Store, Enterprise)
- Automatic vs manual signing — when each works and when it breaks
- **Ad Hoc distribution** — UDID registration, 100-device limit, .ipa distribution
- **Enterprise/In-House** — requirements, MDM, compliance risks
- Entitlements (push, Sign in with Apple, App Groups, Associated Domains)
- CI/CD signing (Fastlane match, EAS Build credentials, GitHub Actions)
- **15 common signing errors** with diagnosis and fix steps

### Hook

**PostToolUse on Bash** — Watches every shell command you run. When it detects Xcode build errors, xcodebuild failures, EAS Build errors, CocoaPods failures, Metro crashes, or signing errors in the output, it automatically triggers diagnosis and suggests (or applies) fixes.

### Bundled MCP Server

**XcodeBuildMCP** (by Sentry) is included out of the box via `npx xcodebuildmcp@latest`. This gives Claude direct access to 78+ tools for:

- Building and testing Xcode projects
- Managing iOS Simulators and physical devices
- LLDB debugger integration
- UI automation and gesture simulation
- Console log capture
- Swift Package Manager operations

No separate installation needed — the plugin configures it automatically.

---

## Prerequisites

| Requirement | Why | Check |
|-------------|-----|-------|
| **Xcode 16+** (or 26+) | Core build tooling | `xcodebuild -version` |
| **Xcode Command Line Tools** | CLI access | `xcode-select -p` |
| **Node.js** | XcodeBuildMCP, RN, Expo | `node -v` |
| **Claude Code** | Plugin host | `claude --version` |

### Optional (for specific features)

| Tool | For | Install |
|------|-----|---------|
| `eas-cli` | EAS Build commands | `npm install -g eas-cli` |
| `fastlane` | Fastlane CI/CD | `brew install fastlane` |
| `gh` | GitHub Actions status | `brew install gh` |
| `cocoapods` | Pod management | `sudo gem install cocoapods` |

---

## How It Works

### Architecture

```
You (Claude Code)
 |
 ├── xcode-dev plugin
 |    ├── 7 Skills (auto-activate based on context)
 |    ├── 5 Commands (user-invoked)
 |    ├── 2 Agents (autonomous diagnosis)
 |    ├── 1 Hook (auto-detect build errors)
 |    └── XcodeBuildMCP (78+ Xcode tools)
 |
 └── Your Xcode project
      ├── Native Swift / SwiftUI
      ├── React Native (bare)
      └── Expo (managed or prebuild)
```

### Orchestrator approach

Rather than reimplementing Xcode tooling from scratch, this plugin takes an **orchestrator approach**:

1. **XcodeBuildMCP** handles the low-level Xcode operations (build, test, debug, simulate)
2. **Skills** provide the knowledge layer (why things fail, how to fix them, best practices)
3. **Agents** provide the automation layer (auto-diagnose, auto-fix, monitor)
4. **Commands** provide the interface layer (convenient shortcuts for common workflows)

This means you get Sentry's battle-tested 78-tool MCP server PLUS the failure intelligence, SDK knowledge, and CI/CD automation that no other tool provides.

### Skill activation

Skills activate automatically based on what you're asking about. You don't need to invoke them manually:

| You say | Skill activated |
|---------|----------------|
| "Fix this Xcode build error" | xcode-swift |
| "Pod install is failing" | react-native-xcode |
| "Why did my build fail?" | build-failure-patterns |
| "Set up GitHub Actions for iOS" | ci-cd-workflows |
| "Prepare for App Store submission" | app-store-submission |
| "RevenueCat Error 23" | ios-sdk-ecosystem |
| "Fix provisioning profile error" | code-signing |

---

## File Structure

```
xcode-dev/
├── .claude-plugin/
│   └── plugin.json                          # Plugin manifest
├── .mcp.json                                # XcodeBuildMCP server config
├── commands/
│   ├── build.md                             # /xcode-dev:build
│   ├── run.md                               # /xcode-dev:run
│   ├── logs.md                              # /xcode-dev:logs
│   ├── ci-status.md                         # /xcode-dev:ci-status
│   └── doctor.md                            # /xcode-dev:doctor
├── agents/
│   ├── build-failure-analyst.md             # Auto-diagnose build failures
│   └── ci-monitor.md                        # CI/CD pipeline monitor
├── skills/
│   ├── xcode-swift/
│   │   ├── SKILL.md                         # Swift/SwiftUI/Xcode knowledge
│   │   └── references/
│   │       ├── build-settings.md            # Critical build settings reference
│   │       └── xcodebuild-commands.md       # CLI cheatsheet
│   ├── react-native-xcode/
│   │   ├── SKILL.md                         # Expo-first RN knowledge
│   │   ├── references/
│   │   │   ├── expo-to-bare-migration.md    # Migration guide
│   │   │   └── podfile-patterns.md          # Podfile recipes
│   │   └── gotchas/
│   │       └── common-gotchas.md            # 16 common RN/Expo gotchas
│   ├── build-failure-patterns/
│   │   ├── SKILL.md                         # Diagnostic methodology
│   │   ├── references/
│   │   │   ├── swift-compilation-errors.md  # 26 Swift error patterns
│   │   │   ├── linking-and-signing-errors.md # 21 linker/signing patterns
│   │   │   └── react-native-build-errors.md # 22 RN/Expo error patterns
│   │   └── gotchas/
│   │       └── encountered-issues.md        # Self-updating issue log
│   ├── ci-cd-workflows/
│   │   ├── SKILL.md                         # CI/CD overview
│   │   └── references/
│   │       ├── eas-build-config.md          # EAS Build deep-dive
│   │       ├── github-actions-templates.md  # 6 workflow templates
│   │       └── fastlane-setup.md            # Fastlane reference
│   ├── app-store-submission/
│   │   ├── SKILL.md                         # Submission lifecycle
│   │   └── references/
│   │       ├── rejection-reasons.md         # 30 rejection reasons
│   │       └── hig-checklist.md             # HIG compliance checklist
│   ├── ios-sdk-ecosystem/
│   │   ├── SKILL.md                         # SDK overview (13 SDKs)
│   │   └── references/
│   │       ├── revenuecat-guide.md          # Deep RevenueCat reference
│   │       ├── posthog-guide.md             # Deep PostHog reference
│   │       └── firebase-sentry-guide.md     # Firebase + Sentry reference
│   └── code-signing/
│       ├── SKILL.md                         # Signing fundamentals
│       └── references/
│           └── signing-troubleshooting.md   # 15 signing error patterns
├── hooks/
│   └── hooks.json                           # Build error auto-detection hook
├── README.md
├── CONTRIBUTING.md
├── LICENSE                                  # MIT
└── .gitignore
```

---

## Examples

### Fix a build failure

```
> xcodebuild build -workspace MyApp.xcworkspace -scheme MyApp

# Build fails with "Undefined symbols for architecture arm64"
# The hook automatically detects the error and the build-failure-analyst
# agent activates, diagnosing it as a missing library linkage and
# adding the framework to OTHER_LDFLAGS
```

### Set up CI/CD from scratch

```
> "Set up GitHub Actions to build and deploy my Expo app to TestFlight"

# Claude activates ci-cd-workflows skill, generates a complete
# .github/workflows/deploy.yml with EAS Build + TestFlight steps,
# secrets configuration, and caching
```

### Debug a RevenueCat error

```
> "I'm getting RevenueCat Error 23 when my app launches"

# Claude activates ios-sdk-ecosystem skill, identifies Error 23
# as CONFIGURATION_ERROR (SDK already configured), and shows you
# exactly where configure() is being called twice
```

### Prepare for App Store submission

```
> "Is my app ready for App Store review?"

# Claude activates app-store-submission skill, walks through the
# pre-submission checklist, checks Info.plist keys, verifies
# privacy labels, and flags potential rejection risks
```

---

## Contributing

We welcome contributions! This plugin is designed to grow with the community.

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

### Quick contribution ideas

| Area | File(s) | What to add |
|------|---------|-------------|
| Build failures | `skills/build-failure-patterns/gotchas/encountered-issues.md` | New error patterns you've encountered |
| RN/Expo gotchas | `skills/react-native-xcode/gotchas/common-gotchas.md` | New gotchas with symptom/cause/fix/prevention |
| SDK guides | `skills/ios-sdk-ecosystem/references/` | Guides for SDKs not yet covered |
| CI/CD templates | `skills/ci-cd-workflows/references/` | Workflow templates for additional providers |
| Rejection reasons | `skills/app-store-submission/references/rejection-reasons.md` | New rejection patterns from App Review |
| Signing errors | `skills/code-signing/references/signing-troubleshooting.md` | New signing error patterns |

---

## FAQ

**Q: Does this replace Xcode?**
No. This plugin makes Claude Code a better companion *while* you use Xcode. It provides knowledge and automation, not a replacement IDE.

**Q: Do I need XcodeBuildMCP installed separately?**
No. It's bundled in the plugin and auto-installs via `npx` when Claude Code starts.

**Q: Does it work with SwiftUI, UIKit, and Storyboard projects?**
Yes. The xcode-swift skill covers all three: SwiftUI (modern @Observable patterns), AppDelegate lifecycle, and Storyboard-based projects.

**Q: Is this Expo-only for React Native?**
No, but it's Expo-first. The react-native-xcode skill covers both Expo managed workflow and bare React Native, with a detailed migration guide between the two.

**Q: How does the self-updating gotchas file work?**
When the build-failure-analyst agent encounters and resolves a new error pattern that isn't in the existing database, it appends it to `encountered-issues.md`. Over time, this file becomes a project-specific knowledge base of issues Claude has solved for you.

**Q: Can I use individual skills without the full plugin?**
The plugin is designed to work as a complete package, but you could copy individual skill directories into your own plugin structure if needed.

---

## License

MIT - see [LICENSE](LICENSE)

Built by [Mustafa Boorenie](https://github.com/mustafa-boorenie) / BDQ Holdings LLC
