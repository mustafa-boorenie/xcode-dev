---
name: ci-cd-workflows
description: >
  This skill should be used when the user asks about CI/CD pipelines for iOS or React Native apps,
  including EAS Build configuration, GitHub Actions iOS workflows, Fastlane setup, Xcode Cloud,
  TestFlight deployment automation, code signing in CI, or build caching strategies. Relevant when
  the user says "set up CI for iOS", "configure EAS Build", "Fastlane beta lane", "GitHub Actions
  Xcode", or "deploy to TestFlight from CI".
version: 1.0.0
---

# CI/CD Workflows for iOS & React Native

Configure CI/CD pipelines for iOS and React Native (Expo) projects covering build automation, code signing, testing, artifact management, and deployment to TestFlight and the App Store. For detailed EAS configuration, see `references/eas-build-config.md`. For ready-to-use workflow templates, see `references/github-actions-templates.md`. For Fastlane setup, see `references/fastlane-setup.md`.

---

## 1. EAS Build

EAS (Expo Application Services) Build is the managed build service for Expo and React Native projects. It handles native compilation in the cloud, removing the need for local Xcode or Android Studio setups.

### eas.json Profiles

The `eas.json` file at the project root defines build profiles. Each profile specifies a build type, distribution method, and platform-specific overrides.

- **development**: Generates a development client with `developmentClient: true`. Used for local testing with custom native modules. Typically uses internal distribution or simulator builds.
- **preview**: Produces an ad-hoc or enterprise build for internal testers. Uses `"distribution": "internal"` with an ad-hoc provisioning profile. Great for QA before production.
- **production**: The App Store build. Uses `"distribution": "store"` and auto-submits via `eas submit` if configured.

### Credentials Management

EAS manages iOS credentials (certificates, provisioning profiles) automatically by default. You can also use `"credentialsSource": "local"` to bring your own. For teams, credentials are shared at the Expo account level. Use `eas credentials` to inspect, download, or rotate certificates and profiles.

### Custom Build Steps and Hooks

EAS supports lifecycle hooks via `eas.json`:
- `prebuildCommand`: Runs before `npx expo prebuild` (e.g., generating native code).
- Custom npm scripts referenced in the config run at specific phases.
- For advanced customization, use EAS Build custom build configs (YAML-based) that define steps like `install_dependencies`, `run_custom_script`, `run_fastlane`, etc.

### Internal Distribution

Set `"distribution": "internal"` to produce builds installable via a link (no TestFlight needed). Requires device UDIDs registered in the provisioning profile. Use `eas device:create` to register devices.

### Environment Variables and Secrets

Define environment variables in `eas.json` under `env` per profile, or set secrets via `eas secret:create`. Secrets are injected at build time and never logged. Use `EAS_BUILD_*` prefixed variables for build metadata.

### Caching

EAS caches CocoaPods, node_modules, and other dependencies between builds. Custom cache paths can be specified. Cache invalidation happens automatically when lockfiles change.

---

## 2. GitHub Actions for iOS

GitHub Actions provides macOS runners (`macos-latest`, `macos-14`, `macos-15`) with Xcode pre-installed, making it suitable for iOS builds.

### Runner Selection

Use `runs-on: macos-14` (or `macos-15`) for Apple Silicon runners with better performance. Specify the Xcode version with `xcodes` or `xcode-select`:

```yaml
- uses: maxim-lobanov/setup-xcode@v1
  with:
    xcode-version: '16.2'
```

### Code Signing in CI

Two approaches:
1. **Fastlane match**: Stores certificates and profiles in a Git repo or S3 bucket. The CI runner runs `fastlane match` to install them into the keychain. Requires `MATCH_PASSWORD`, `MATCH_GIT_BASIC_AUTHORIZATION` (or SSH key) secrets.
2. **Manual**: Base64-encode your `.p12` certificate and `.mobileprovision` file, store as GitHub secrets, decode and install in the workflow via a custom script that creates a temporary keychain.

### Caching Strategies

- **CocoaPods**: Cache `Pods/` keyed on `Podfile.lock` hash.
- **SPM**: Cache `~/Library/Developer/Xcode/DerivedData/` and `~/.swiftpm/`.
- **DerivedData**: Cache the build's DerivedData for incremental builds (fragile but fast).
- **node_modules**: Cache keyed on `package-lock.json` or `yarn.lock` hash.

### Artifact Upload and TestFlight Deployment

After building the `.ipa`, upload it as a GitHub Actions artifact. Deploy to TestFlight using either:
- `fastlane pilot upload` (recommended)
- `xcrun altool --upload-app` (legacy)
- `xcrun notarytool` for macOS apps
- The App Store Connect API via `app-store-connect-api-key` in Fastlane

### Workflow Triggers

Common triggers: `push` to `main`/`release/*`, `pull_request` for CI checks, `workflow_dispatch` for manual builds, `schedule` for nightly builds.

---

## 3. Fastlane

Fastlane automates the entire iOS build and release pipeline. It is the de facto standard for iOS CI/CD.

### Fastfile Anatomy

The `Fastfile` contains lanes (named sequences of actions). Common structure:

```ruby
default_platform(:ios)

platform :ios do
  desc "Run tests"
  lane :test do
    scan(scheme: "MyApp")
  end

  desc "Build and push to TestFlight"
  lane :beta do
    match(type: "appstore")
    gym(scheme: "MyApp", export_method: "app-store")
    pilot(skip_waiting_for_build_processing: true)
  end

  desc "Deploy to App Store"
  lane :release do
    match(type: "appstore")
    gym(scheme: "MyApp", export_method: "app-store")
    deliver(force: true)
  end
end
```

### match (Code Signing)

`match` synchronizes certificates and provisioning profiles across your team. It stores them encrypted in a Git repo or S3 bucket. Types: `development`, `adhoc`, `appstore`, `enterprise`. In CI, run `match(type: "appstore", readonly: true)` to avoid creating new profiles.

### gym (Building)

`gym` wraps `xcodebuild` with sane defaults. Key options: `scheme`, `workspace`/`project`, `export_method` (`app-store`, `ad-hoc`, `development`), `output_directory`, `xcargs`, `clean`. It produces an `.ipa` file ready for distribution.

### pilot (TestFlight)

`pilot` uploads builds to TestFlight and manages testers. Options: `changelog`, `groups` (beta groups), `distribute_external` (trigger external beta review), `skip_waiting_for_build_processing`. Use `pilot builds` to list recent builds.

### deliver (App Store)

`deliver` submits the app to App Store review. It uploads the `.ipa`, metadata (description, keywords, release notes), and screenshots. Use `deliver init` to scaffold the metadata directory. `force: true` skips the HTML preview.

### scan (Testing)

`scan` runs your test suite and generates reports (JUnit XML, HTML). Options: `scheme`, `devices`, `code_coverage`, `output_types`.

---

## 4. Xcode Cloud

Xcode Cloud is Apple's first-party CI/CD service, integrated into Xcode and App Store Connect.

### Workflows

Configure workflows in Xcode or App Store Connect. Each workflow specifies:
- **Start conditions**: Branch changes, PR creation, tag, schedule.
- **Environment**: Xcode version, macOS version.
- **Actions**: Build, test, analyze, archive.
- **Post-actions**: Deploy to TestFlight, notify via email/Slack.

### Custom Build Scripts (ci_scripts/)

Place scripts in a `ci_scripts/` directory at the repo root:
- `ci_post_clone.sh`: Runs after cloning. Install dependencies (Homebrew, CocoaPods, node_modules).
- `ci_pre_xcodebuild.sh`: Runs before the build. Generate code, set build numbers.
- `ci_post_xcodebuild.sh`: Runs after the build. Upload symbols, notify.

Scripts receive environment variables like `CI_BRANCH`, `CI_BUILD_NUMBER`, `CI_PRODUCT`, `CI_XCODEBUILD_ACTION`.

### Environment Variables

Set custom environment variables and secrets in the Xcode Cloud workflow configuration. Reference them in scripts via `$VARIABLE_NAME`. Secrets are redacted in logs.

### TestFlight Auto-Deploy

Xcode Cloud can automatically distribute builds to TestFlight internal or external groups upon successful archive. This is configured as a post-action in the workflow.

### Artifact Management

Build artifacts (`.ipa`, `.xcarchive`, test results) are stored in App Store Connect. Download them from the Xcode Cloud dashboard or via the App Store Connect API.

---

## 5. Cross-Pipeline Patterns

### Secrets Management

Regardless of the CI platform:
- Never commit secrets to the repository.
- Use the platform's secret store (GitHub Secrets, EAS Secrets, Xcode Cloud environment variables).
- Rotate App Store Connect API keys, certificates, and match passwords periodically.
- Use short-lived tokens where possible (App Store Connect API key with JWT).

### Build Numbering Strategies

- **Sequential**: Use `$CI_BUILD_NUMBER` or `$GITHUB_RUN_NUMBER`. Simple but can collide across branches.
- **Timestamp**: `$(date +%Y%m%d%H%M)`. Unique but not sequential.
- **Git-based**: Number of commits on the branch (`git rev-list --count HEAD`). Monotonically increasing per branch.
- **EAS auto-increment**: Set `"autoIncrement": true` in `eas.json` to let EAS manage `CFBundleVersion`.
- **agvtool**: Use `agvtool new-version -all $BUILD_NUMBER` in Xcode projects.

### Environment-Specific Configs

Use build-time environment variables or `.env` files to switch between staging and production:
- API endpoints, feature flags, analytics keys.
- In Expo: `eas.json` env vars injected via `expo-constants` or `app.config.js`.
- In native Xcode: User-defined build settings or xcconfig files per scheme/configuration.

### Notifications

- **Slack**: Use `slack` action in Fastlane, Slack webhook in GitHub Actions, or webhook in Xcode Cloud post-actions.
- **Email**: Built into Xcode Cloud and App Store Connect. GitHub Actions can use SMTP actions.
- **Custom webhooks**: Trigger on build success/failure for integration with PagerDuty, Teams, Discord, etc.

### Build Caching Strategies

Effective caching dramatically reduces build times:
- Cache CocoaPods (`Pods/`) and SPM packages by lockfile hash.
- Cache `node_modules/` by `package-lock.json` hash.
- For native builds, DerivedData caching is possible but fragile (Xcode version changes invalidate it).
- EAS Build caches automatically; GitHub Actions requires explicit `actions/cache`.
- Xcode Cloud caches SPM dependencies automatically but does not cache CocoaPods (use `ci_post_clone.sh` to install).

### Pipeline Architecture Recommendations

1. **PR checks**: Build + test + lint. Fast feedback. No deployment.
2. **Merge to development**: Build + test + deploy to TestFlight internal.
3. **Merge to main / tag**: Build + test + deploy to TestFlight external or App Store submission.
4. **Nightly**: Full test suite including UI tests on multiple simulators.

Keep builds reproducible: pin Xcode versions, lock dependency versions, use exact Node.js versions. Run `pod install --repo-update` in CI to avoid stale spec repos.
