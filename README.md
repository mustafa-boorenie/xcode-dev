# xcode-dev

A comprehensive Xcode development companion plugin for [Claude Code](https://claude.com/claude-code). Covers Swift, SwiftUI, React Native, Expo, CI/CD, App Store submission, and intelligent build failure diagnosis.

## What it does

- **Builds and runs** iOS projects (native Swift, React Native, Expo) with auto-detection
- **Diagnoses build failures** automatically using 70+ curated error patterns
- **Monitors CI/CD** across EAS Build, GitHub Actions, Fastlane, and Xcode Cloud
- **Guides App Store submissions** with rejection prevention and HIG compliance
- **Integrates XcodeBuildMCP** (78+ Xcode tools) out of the box
- **Provides deep SDK knowledge** for RevenueCat, PostHog, Clerk, Firebase, Sentry, and more

## Installation

```bash
claude --plugin-dir /path/to/xcode-dev
```

Or clone and reference locally:

```bash
git clone https://github.com/mustafaboorenie/xcode-dev.git
claude --plugin-dir ./xcode-dev
```

### Prerequisites

- **Xcode 16+** (or Xcode 26+) with command line tools installed
- **Node.js** (for XcodeBuildMCP, React Native, and Expo projects)
- Optional: `eas-cli`, `fastlane`, `gh` CLI (for CI/CD commands)

## Components

### Commands (5)

| Command | Description |
|---------|-------------|
| `/xcode-dev:build` | Build current project (auto-detects Expo/RN/native Swift) |
| `/xcode-dev:run` | Build and launch on iOS Simulator or connected device |
| `/xcode-dev:logs` | Fetch and parse build logs, simulator logs, or crash reports |
| `/xcode-dev:ci-status` | Check CI/CD build status across all configured pipelines |
| `/xcode-dev:doctor` | Diagnose environment issues (Xcode, CocoaPods, signing, etc.) |

### Agents (2)

| Agent | Trigger | Description |
|-------|---------|-------------|
| **build-failure-analyst** | Auto on build failure | Parses errors, identifies root cause, applies safe fixes automatically |
| **ci-monitor** | On request | Checks pipeline status across EAS, GitHub Actions, Fastlane, Xcode Cloud |

### Skills (7)

| Skill | Coverage |
|-------|----------|
| **xcode-swift** | Swift compilation, SwiftUI, AppDelegate/Storyboard, build settings, SPM, CocoaPods |
| **react-native-xcode** | Expo-first RN development, Metro, Pods, Hermes, native modules, migration path |
| **build-failure-patterns** | 70+ error patterns (Swift, linker, signing, RN/Expo) with self-updating gotchas log |
| **ci-cd-workflows** | EAS Build, GitHub Actions, Fastlane, Xcode Cloud — config, templates, troubleshooting |
| **app-store-submission** | Full lifecycle: TestFlight, App Store Connect, 30 rejection reasons, HIG checklist |
| **ios-sdk-ecosystem** | RevenueCat, PostHog, Clerk, Firebase, Sentry, Stripe, OneSignal, and more |
| **code-signing** | Certificates, profiles, entitlements, Ad Hoc, Enterprise, App Store, CI signing |

### Hook (1)

**PostToolUse on Bash** — Automatically detects Xcode/RN/Expo build errors in command output and triggers diagnosis.

### MCP Server (1)

**XcodeBuildMCP** — Bundled via npx. Provides 78+ tools for building, testing, debugging, simulator management, and LLDB integration.

## Architecture

This plugin follows an **orchestrator approach**: it integrates the mature XcodeBuildMCP server (by Sentry) for low-level Xcode tooling and layers on top the knowledge, automation, and failure intelligence that no other tool provides — particularly for React Native/Expo workflows.

## Contributing

Contributions welcome! Key areas:

- **Gotchas files** (`gotchas/encountered-issues.md`, `gotchas/common-gotchas.md`) — add new failure patterns you encounter
- **SDK guides** (`skills/ios-sdk-ecosystem/references/`) — add guides for SDKs not yet covered
- **CI/CD templates** (`skills/ci-cd-workflows/references/`) — add workflow templates for additional providers
- **Rejection reasons** (`skills/app-store-submission/references/rejection-reasons.md`) — document new rejection patterns

## License

MIT
