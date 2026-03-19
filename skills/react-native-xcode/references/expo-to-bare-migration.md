# Expo to Bare React Native Migration Guide

## Pre-Migration Checklist

Complete every item before running prebuild:

- [ ] **Pin the Expo SDK version.** Run `npx expo install --fix` so all Expo packages align with the declared SDK version. Mismatched versions cause native compilation errors after prebuild.
- [ ] **Audit native dependencies.** List every package that has a native module (`npx react-native config` or check for `ios/` directories inside `node_modules`). Confirm each is compatible with the target React Native version.
- [ ] **Document custom config plugins.** If you use custom config plugins in `app.json` or `app.config.js`, verify each one works with `prebuild`. Test by running `npx expo prebuild --no-install` and inspecting the generated `ios/` directory.
- [ ] **Back up app.json configuration.** Record your `ios.bundleIdentifier`, `ios.buildNumber`, `version`, `ios.infoPlist` overrides, `ios.entitlements`, and any `plugins` entries. These drive the prebuild output.
- [ ] **Check signing credentials.** Have your Apple Developer Team ID, provisioning profiles, and certificates ready. EAS Build manages these automatically, but local Xcode builds require manual configuration or `fastlane match`.
- [ ] **Decide on prebuild-ability.** Determine whether you will maintain the ability to re-run `npx expo prebuild --clean` or fully diverge from the prebuild system. This decision shapes how you make native edits going forward.
- [ ] **Create a dedicated branch.** Run the migration on a feature branch. The generated `ios/` and `android/` directories add significant file count to the repository.

## Step-by-Step Prebuild Process

### Step 1: Generate Native Projects

```bash
npx expo prebuild --clean
```

The `--clean` flag deletes any existing `ios/` and `android/` directories before regeneration. Omit `--clean` if you have prior native customizations you want to preserve (though merging can be complex).

Prebuild reads `app.json` (or `app.config.js`) and all declared config plugins. It generates:
- `ios/<AppName>.xcworkspace`
- `ios/<AppName>.xcodeproj`
- `ios/Podfile` (with auto-linked pods and config plugin modifications)
- `ios/<AppName>/AppDelegate.mm`
- `ios/<AppName>/Info.plist`
- `ios/<AppName>/Entitlements.plist` (if entitlements are declared)
- Supporting files: `main.m`, LaunchScreen storyboard, asset catalogs

### Step 2: Install CocoaPods

```bash
cd ios && pod install && cd ..
```

If `pod install` fails, check:
- Ruby and CocoaPods versions (`gem install cocoapods` for latest).
- That the minimum deployment target in the Podfile satisfies all pods.
- Network connectivity to the CocoaPods CDN (`cdn.cocoapods.org`).

### Step 3: Verify the Build

```bash
npx expo run:ios
```

This compiles the native project and launches on the default simulator. If the build fails, address errors before making any customizations --- the prebuild output should compile cleanly.

### Step 4: Open in Xcode

```bash
open ios/<AppName>.xcworkspace
```

Always open the `.xcworkspace`, never the `.xcodeproj`. Verify:
- The correct bundle identifier appears under Signing & Capabilities.
- The deployment target matches your minimum iOS version.
- Required capabilities (Push Notifications, Background Modes, Associated Domains) are present.

### Step 5: Commit the Generated Files

```bash
git add ios/ android/
git commit -m "chore: generate native projects via expo prebuild"
```

Commit before making any manual edits. This creates a clean baseline for diffing future changes.

## Post-Prebuild: What to Customize in ios/

### AppDelegate.mm

Add initialization code for SDKs that require early setup (Firebase, analytics, deep linking). Insert code in `application:didFinishLaunchingWithOptions:`. If using the New Architecture, the generated AppDelegate already includes `RCTAppDelegate` subclassing.

### Info.plist

Add privacy usage descriptions not covered by `app.json`'s `infoPlist` key. Add URL schemes for deep linking. Add `LSApplicationQueriesSchemes` for `canOpenURL` checks.

Prefer setting Info.plist values via config plugins so they survive `prebuild --clean`. Only edit Info.plist directly for values that config plugins cannot express.

### Entitlements

Add capabilities in Xcode's Signing & Capabilities tab. This modifies the `.entitlements` file. Common additions: App Groups, Keychain Sharing, HealthKit, HomeKit.

### Podfile

Add pods for native SDKs that are not auto-linked. Add post-install hooks for build setting overrides. See `podfile-patterns.md` for recipes.

### Build Phases

Add custom Run Script phases for tasks like uploading dSYMs to Sentry/Crashlytics, running SwiftLint, or copying proprietary frameworks. Add these after the existing "Bundle React Native code and images" phase.

## Maintaining Config Plugins After Eject

If you want to preserve the ability to run `npx expo prebuild --clean` and regenerate the native project:

1. Express all native customizations as config plugins wherever possible.
2. Store custom plugins in a `plugins/` directory at the project root.
3. Test regularly by running `npx expo prebuild --clean --no-install` on a temporary branch and diffing the output against your committed `ios/` directory.
4. Document any manual native edits that cannot be expressed as config plugins. Mark these with `// MANUAL EDIT - not managed by prebuild` comments.

If you fully diverge from prebuild:

1. Remove the `plugins` key from `app.json` (optional, but avoids confusion).
2. Manage the `ios/` directory entirely by hand.
3. Continue using `npx expo run:ios` for building, or use `xcodebuild` / Xcode directly.
4. EAS Build still works with bare projects --- it detects the `ios/` directory and builds accordingly.

## Common Post-Eject Issues and Fixes

### Missing Native Module After Prebuild

**Symptom:** A library that worked in Expo Go throws "NativeModule.X is null" after prebuild.

**Fix:** Run `npx react-native config` and check if the library appears in the `dependencies` section. If not, the library may need manual linking. Add it to the Podfile and run `pod install`. If it requires an Expo config plugin, install the plugin and re-run prebuild.

### Bundle Identifier Mismatch

**Symptom:** Xcode shows a different bundle ID than expected, or push notifications fail.

**Fix:** The bundle identifier is set by `expo.ios.bundleIdentifier` in `app.json`. After prebuild, verify it in Xcode under General > Identity. If you change it directly in Xcode, also update `app.json` to keep them in sync.

### Code Signing Errors on Local Build

**Symptom:** "Signing for <AppName> requires a development team" or provisioning profile errors.

**Fix:** Open Xcode, select the project target, go to Signing & Capabilities, and select your development team. Enable "Automatically manage signing" for development. For CI builds, use `fastlane match` or EAS Build's credential management.

### React Native Version Conflicts

**Symptom:** Build errors referencing missing symbols or duplicate definitions after changing `react-native` version.

**Fix:** After changing the React Native version in `package.json`, run `npx expo prebuild --clean` to regenerate native files matching the new version. Then `cd ios && pod install`. Never manually edit React Native pod versions in the Podfile.

### Expo Modules Stop Working

**Symptom:** Expo SDK packages (e.g., `expo-camera`, `expo-notifications`) throw errors or return null.

**Fix:** Verify that `expo-modules-core` is installed and auto-linked. Check that `AppDelegate.mm` includes the Expo module initialization (prebuild adds this automatically). Run `pod install` to ensure all Expo pods are linked.

### Missing Launch Screen

**Symptom:** App shows a white screen on launch instead of the configured splash screen.

**Fix:** Prebuild generates a `SplashScreen.storyboard` from `app.json`'s `splash` configuration. If you deleted or modified it, regenerate with `npx expo prebuild --clean` or manually create a LaunchScreen storyboard in Xcode and reference it in Info.plist under `UILaunchStoryboardName`.

## Reverting: Can You Go Back?

Partial revert is possible. Full revert depends on how far you diverged.

**If you maintained prebuild-ability:**
Delete the `ios/` and `android/` directories, remove them from `.gitignore` if applicable, and continue using Expo managed workflow. Your config plugins and `app.json` settings are untouched.

**If you made manual native edits:**
You can still delete `ios/` and `android/` and re-run `npx expo prebuild --clean`, but you will lose all manual native customizations. Extract your manual edits into config plugins before deleting, or accept the loss.

**If you installed native-only SDKs:**
These SDKs will not work in Expo managed workflow without config plugins. You must either write config plugins for them or remain on the bare workflow.

**Recommendation:** Before reverting, run `npx expo prebuild --clean --no-install` in a temporary directory and diff the output against your current `ios/` directory. This shows exactly what you would lose.
