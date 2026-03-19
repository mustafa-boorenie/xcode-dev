---
name: build-failure-patterns
description: >
  This skill should be used when the user encounters an iOS build failure — whether from Xcode,
  xcodebuild, React Native, Expo, or EAS Build. Covers Swift compilation errors, linker errors,
  undefined symbols, code signing failures, pod install problems, and framework-not-found issues.
  Relevant when the user says "build failed", "xcodebuild error", "linker error", "no provisioning
  profile", "pod install failed", "swift compiler error", or "compilation failed".
version: 1.0.0
---

# Build Failure Pattern Diagnosis

Use this skill to systematically diagnose and resolve iOS build failures across Xcode, Swift, React Native, and Expo projects. Follow the structured approach below to identify the failure category, match it against known patterns, and apply the correct fix.

## Diagnostic Procedure

When a build fails, follow these steps in order:

1. Read the full build log, not just the first error. Scroll to the **first** error in the log -- later errors are often cascading symptoms of the root cause.
2. Classify the error into one of the five categories below.
3. Match the error message against the known patterns in the `references/` files.
4. Apply the fix. If the fix does not resolve the issue, check the "Related" field for co-occurring errors that may indicate a deeper problem.
5. After resolution, append the issue to `gotchas/encountered-issues.md` so future diagnoses are faster.

## The Five Categories of Build Errors

Every iOS build error falls into one of five categories. Identify the category first, then consult the relevant reference file.

### Category 1: Compilation Errors

Compilation errors occur during the source-to-object-code translation phase. The compiler rejects code that violates language rules, type safety, or module visibility.

**What to check first:**
- Read the exact error message and file/line number. Open that file and examine the surrounding context.
- Check whether the error is in your code or in a dependency. Errors in Pods or SPM packages require different treatment than errors in your source.
- Verify the Swift language version in Build Settings matches what the code expects. Mixed-version projects are a top cause of compilation failures.

**Common patterns:**
- Type mismatches, missing return types, ambiguous references -- these are straightforward code errors. Fix the code.
- `@Sendable` violations and actor-isolation errors in Swift 6 -- these are concurrency safety enforcement. Either conform types to `Sendable`, use `@MainActor`, or apply `@unchecked Sendable` when data-race safety is manually guaranteed.
- Macro expansion failures -- clean DerivedData, verify the macro plugin builds, and check that the macro target is a dependency of the consuming target.
- Module not found / header not found -- verify the dependency is installed, the search paths include the correct directories, and the module map is valid.
- Circular dependencies between targets -- restructure the dependency graph or extract shared types into a separate module.

**Escalation path:** If the error persists after fixing the obvious cause, clean DerivedData (`rm -rf ~/Library/Developer/Xcode/DerivedData`), reset package caches (File > Packages > Reset Package Caches), and rebuild. If it still fails, check whether the Xcode version is compatible with the Swift toolchain and SDK version.

**Reference:** `references/swift-compilation-errors.md`

### Category 2: Linking Errors

Linking errors occur after compilation succeeds. The linker attempts to combine object files and libraries into an executable and fails because it cannot find required symbols, frameworks, or libraries.

**What to check first:**
- Identify the missing symbol name. Demangle it with `swift demangle` or `c++filt` to understand which type or function is missing.
- Check whether the framework or library is listed in "Link Binary With Libraries" in Build Phases.
- Verify that "Framework Search Paths" and "Library Search Paths" point to the correct directories.
- For architecture mismatches (arm64 vs x86_64), check "Build Active Architecture Only" settings and ensure all dependencies provide the required architectures.

**Common patterns:**
- `ld: symbol(s) not found for architecture arm64` -- the most common linker error. Usually a missing framework, a missing `-ObjC` linker flag, or a dependency compiled for the wrong architecture.
- `ld: framework not found` -- the framework is not embedded or not in the search path.
- `ld: library not found -lxxx` -- a static library is referenced but not present. Check CocoaPods or SPM configuration.
- Duplicate symbols -- two targets or dependencies export the same symbol. Remove one, or use `-force_load` selectively instead of `-all_load`.

**Escalation path:** If symbols are missing despite the library being present, verify that the library was compiled with the same Swift version and deployment target. Use `nm -gU <library>` to inspect exported symbols. Use `lipo -info <framework>` to verify architectures.

**Reference:** `references/linking-and-signing-errors.md`

### Category 3: Code Signing Errors

Code signing errors occur when Xcode cannot produce a valid signature for the built binary. These errors block archive, export, and device installation.

**What to check first:**
- Open Signing & Capabilities in the target editor. Verify Team, Bundle Identifier, and Provisioning Profile.
- Open Keychain Access and confirm the signing certificate is present, not expired, and has its private key.
- If using automatic signing, confirm the Apple Developer account is signed in under Xcode > Settings > Accounts.
- If using manual signing, confirm the provisioning profile in the Developer Portal includes the correct App ID, certificate, and device UDIDs.

**Common patterns:**
- "No signing certificate found" -- the distribution or development certificate is missing from the Keychain, or its private key was generated on a different machine.
- "Provisioning profile doesn't match bundle identifier" -- the profile's App ID does not match the target's `PRODUCT_BUNDLE_IDENTIFIER`.
- Entitlements mismatch -- the app's `.entitlements` file requests capabilities (Push Notifications, App Groups, Associated Domains) not enabled in the provisioning profile.
- "resource fork, Finder information, or similar detritus not allowed" -- files in the bundle contain extended attributes. Strip them with `xattr -cr <path>`.
- `codesign failed with exit code 1` -- a catch-all. Read the underlying message. Common sub-causes include locked Keychain, expired certificates, and invalid entitlements.

**Escalation path:** Revoke and regenerate certificates in the Developer Portal. Delete all local provisioning profiles (`rm -rf ~/Library/MobileDevice/Provisioning\ Profiles/`) and let Xcode re-download them. As a last resort, disable and re-enable automatic signing.

**Reference:** `references/linking-and-signing-errors.md`

### Category 4: Resource Errors

Resource errors occur when the build system cannot process asset catalogs, storyboards, XIBs, Info.plist files, or bundled resources.

**What to check first:**
- Verify the failing resource exists at the path Xcode expects. File references in the `.pbxproj` can become stale after renames or moves.
- Check "Copy Bundle Resources" in Build Phases for duplicates or missing entries.
- For asset catalog errors, open the catalog in Xcode and look for red warnings on individual assets (wrong scale, wrong color space, missing required sizes).

**Common patterns:**
- "Multiple commands produce" -- two build phases copy the same resource. Remove the duplicate from "Copy Bundle Resources" or from a CocoaPods resource bundle.
- Invalid Info.plist -- a required key is missing or a value has the wrong type. Validate with `plutil -lint Info.plist`.
- Asset catalog compilation errors -- images with incorrect pixel dimensions for the slot, or PDF vectors that contain unsupported features.
- "None of these files exist" -- a file referenced in the build is missing from disk. Common in Expo EAS builds when `.gitignore` excludes a required file.

**Escalation path:** Remove the resource reference from the project, clean, and re-add it. For persistent asset catalog issues, delete the `.car` compiled assets from DerivedData and rebuild.

### Category 5: Runtime Build Errors (Build-Time Crashes)

These errors occur when build-time scripts, code generation steps, or preview rendering fail. They appear as build errors but are caused by runtime execution.

**What to check first:**
- Identify which Run Script Phase or build plugin is failing. Check its output in the build log.
- For SwiftUI preview crashes, read the preview diagnostic log. Previews run your code in a sandbox with different entitlements.
- For code generation tools (SwiftGen, Sourcery, Apollo), verify the tool is installed and the input files are valid.

**Common patterns:**
- Shell script build phase failures -- a script returns a non-zero exit code. Check `set -e` usage, missing tools in `$PATH`, and hardcoded paths that differ between local and CI.
- SwiftUI preview failures -- the preview provider crashes or times out. Isolate the preview, remove side effects, and use `#Preview` macro with static data.
- Xcode Cloud / CI-specific failures -- environment variables, provisioning, and Keychain setup differ from local builds. Check the CI provider's documentation for required setup steps.

**Escalation path:** Run the failing script manually in Terminal to see its full output. For preview issues, check `~/Library/Logs/DiagnosticReports/` for crash logs.

## Cross-Cutting Concerns

Some issues span multiple categories. Handle these first when encountered:

- **Clean build state:** Delete DerivedData, reset package caches, run `pod deintegrate && pod install`, and delete `node_modules` / reinstall for React Native projects. This resolves approximately 60% of phantom build errors.
- **Xcode version mismatches:** Check that the Xcode version matches the minimum deployment target, the Swift tools version, and the CI build image. Apple requires the latest Xcode for App Store submissions within months of each release.
- **CocoaPods version conflicts:** Run `pod --version`, ensure it matches the `COCOAPODS` version in `Podfile.lock`, and run `pod install --repo-update` when specs are missing.
- **React Native / Expo specifics:** Consult `references/react-native-build-errors.md` for Metro, Hermes, Flipper, New Architecture, and EAS Build-specific failures.

## Reference Files

| File | Contents |
|------|----------|
| `references/swift-compilation-errors.md` | 25+ Swift and Xcode compilation error patterns with exact messages, causes, and fixes |
| `references/linking-and-signing-errors.md` | 20+ linker and code signing error patterns |
| `references/react-native-build-errors.md` | 20+ React Native and Expo-specific build errors |
| `gotchas/encountered-issues.md` | Living log of issues Claude has encountered and resolved in this project |

## Resolution Workflow

Follow this workflow for every build failure:

1. **Classify** -- Read the error, assign it to one of the five categories.
2. **Match** -- Search the reference files for the exact or closest error message.
3. **Apply** -- Follow the fix steps. Prefer the least invasive fix first.
4. **Verify** -- Rebuild. If the error changes, re-classify the new error.
5. **Log** -- Append the resolved issue to `gotchas/encountered-issues.md` with date, error, context, root cause, fix, and prevention advice.
6. **Prevent** -- If the issue stems from a systemic problem (outdated dependency, missing CI config), propose a preventive change (version pin, CI step, pre-build check).
