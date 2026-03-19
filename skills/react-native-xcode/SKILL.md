---
name: react-native-xcode
description: >
  This skill should be used when the user asks about building React Native or Expo apps for iOS,
  including Xcode build failures, CocoaPods pod install errors, Metro bundler issues, Hermes engine
  configuration, EAS Build or EAS Submit workflows, native module bridging, autolinking problems,
  expo prebuild, expo-dev-client setup, or migrating from Expo managed to bare React Native. Also
  applies when the user mentions react native xcode, pod install hanging, simulator not found, or
  app crashing on launch.
version: 1.0.0
---

# React Native / Expo Xcode Skill

Use Expo managed workflow as the primary path for building React Native apps on iOS. Only drop to bare React Native when a hard requirement demands full native control. For detailed Podfile recipes, see `references/podfile-patterns.md`. For migration steps, see `references/expo-to-bare-migration.md`. For common mistakes, see `gotchas/common-gotchas.md`.

## 1. Expo Development Workflow (Primary Path)

### Development Commands

Start the Expo development server with `npx expo start`. This launches Metro, opens the interactive CLI, and enables QR-code scanning from Expo Go or a dev client build.

Run on an iOS simulator or connected device with `npx expo run:ios`. This performs a native build locally using Xcode tooling under the hood. Pass `--device` to target a physical device.

Generate the native `ios/` directory with `npx expo prebuild`. This transforms the Expo managed project into a bare-compatible structure while preserving config plugin support. Pass `--clean` to regenerate from scratch, discarding prior native changes.

### EAS Build and Submit

Build for iOS in the cloud with `eas build --platform ios`. EAS Build handles credentials, provisioning profiles, and code signing automatically when configured via `eas.json`. Define build profiles (development, preview, production) in `eas.json` to control distribution method, build type, and environment variables.

Submit to App Store Connect with `eas submit --platform ios`. Point it at a completed build or a local `.ipa` file. Configure ASC API keys in `eas.json` under the `submit` profile for automated submission.

Use `eas build --platform ios --profile development` to create a development build that includes `expo-dev-client`. This replaces Expo Go with a custom client that supports native modules not available in the standard Expo Go sandbox.

### app.json / app.config.js Configuration

Set the iOS bundle identifier under `expo.ios.bundleIdentifier`. Set the build number under `expo.ios.buildNumber` and the human-readable version under `expo.version`.

Configure iOS-specific settings under `expo.ios`:
- `supportsTablet` to declare iPad support.
- `infoPlist` for arbitrary Info.plist overrides (privacy descriptions, URL schemes, background modes).
- `entitlements` for capabilities like push notifications, associated domains, and App Groups.
- `googleServicesFile` to embed `GoogleService-Info.plist`.
- `config.usesNonExemptEncryption` to avoid the export compliance prompt on App Store Connect.

### Expo SDK Versioning

Pin the SDK version in `app.json` under `expo.sdkVersion`. Upgrade with `npx expo install expo@latest` followed by `npx expo install --fix` to realign all Expo-compatible dependencies. Read the SDK changelog before upgrading --- breaking changes in native modules are common across major versions.

### Config Plugins

Config plugins modify native project files at prebuild time without manual edits to `ios/`. Declare them in `app.json` under `expo.plugins`. A config plugin receives the Expo config and returns a modified version, often using `withInfoPlist`, `withEntitlementsPlist`, `withXcodeProject`, or `withPodfile` modifiers.

Write custom config plugins in a `plugins/` directory. Export a function that takes `(config, props)` and returns modified config. Use `@expo/config-plugins` utilities (`withDangerousMod` for raw file system access, `withAppDelegate` for AppDelegate modifications).

When a third-party library lacks Expo support, check for a community config plugin before writing a custom one. The `expo-build-properties` plugin handles common native build settings (minimum deployment target, Kotlin version, Flipper toggle) without a custom plugin. Test config plugins in isolation by running `npx expo prebuild --no-install` and inspecting the generated native files before committing.

## 2. React Native Xcode Integration

### Workspace Structure

After `npx expo prebuild` or in a bare RN project, the `ios/` directory contains:
- `<AppName>.xcworkspace` --- always open this, never the `.xcodeproj` directly.
- `Podfile` and `Podfile.lock` --- CocoaPods dependency declarations.
- `<AppName>/AppDelegate.mm` (or `.swift` for Swift-based setups) --- the application entry point.
- `<AppName>/Info.plist` --- runtime configuration (managed by config plugins in Expo).

### Podfile Anatomy

The Podfile imports `node_modules/react-native/scripts/react_native_pods.rb` which provides the `use_react_native!` helper. This helper wires up Hermes, Flipper, Fabric, and all auto-linked native modules. Key flags:
- `:hermes_enabled` toggles Hermes (default `true` on RN 0.70+).
- `:flipper_configuration` controls Flipper (disable in CI builds for faster compilation).
- `:fabric_enabled` opts into the new rendering system.

Run `pod install` from the `ios/` directory after adding or removing any native dependency. Run `pod update <PodName>` to bump a specific pod. Run `pod update` (no args) to re-resolve all pods --- use sparingly as it can introduce unexpected upgrades.

See `references/podfile-patterns.md` for common Podfile patterns and post-install hooks.

### New Architecture

React Native's New Architecture consists of three pillars:
- **Turbo Modules**: Type-safe, lazily loaded native modules replacing the legacy bridge. Defined via codegen from a Flow/TypeScript spec.
- **Fabric**: The new rendering system. Components communicate synchronously with native views, enabling concurrent features.
- **Bridgeless Mode**: Eliminates the legacy bridge entirely. Required for full New Architecture adoption.

Enable the New Architecture in Expo via `expo-build-properties` plugin: set `newArchEnabled: true` under `ios`. In bare RN, set `:fabric_enabled => true` and `ENV['RCT_NEW_ARCH_ENABLED'] = '1'` before pod install.

### Hermes vs JavaScriptCore

Hermes is the default engine since RN 0.70. It provides faster startup via bytecode precompilation, lower memory usage, and better debugging through Chrome DevTools Protocol. JSC remains available as a fallback. Switch engines by toggling `:hermes_enabled` in the Podfile (bare) or `jsEngine` in `app.json` (Expo).

Debugging difference: Hermes uses the Chrome DevTools Protocol directly (attach via `j` in Metro CLI). JSC-based debugging uses the Safari Web Inspector. Hermes does not support `with` statements or several rarely used ES features --- consult the Hermes compatibility table when encountering unexpected runtime errors.

## 3. Metro Bundler

### Configuration

Metro configuration lives in `metro.config.js` at the project root. In Expo projects, extend the default config:

```js
const { getDefaultConfig } = require('expo/metro-config');
const config = getDefaultConfig(__dirname);
module.exports = config;
```

Customize `resolver.sourceExts` to add file extensions (e.g., `.cjs`, `.mjs`). Customize `resolver.assetExts` for additional asset types. Use `resolver.extraNodeModules` to alias packages or handle monorepo layouts.

### Asset Resolution

Metro resolves assets (images, fonts, JSON files) through the `resolver.assetExts` list. Platform-specific assets follow the `<name>.<platform>.<ext>` convention (e.g., `icon.ios.png` vs `icon.android.png`). Scale-aware image resolution uses `@2x` and `@3x` suffixes. Custom asset types (e.g., `.obj`, `.gltf`) must be added to `assetExts` and may also need corresponding `assetPlugins` for transformation.

When Metro cannot find an asset, verify the file exists at the expected path relative to the importing module. Check that the extension is in `assetExts`. For assets outside the project root (monorepo packages), add the containing directory to `watchFolders`.

### Symlink Handling

Metro does not follow symlinks by default. In monorepos, configure `watchFolders` to include workspace root directories and `resolver.nodeModulesPaths` to resolve packages correctly. For pnpm or Yarn workspaces, add the hoisted `node_modules` path to `watchFolders`. Expo SDK 50+ includes built-in symlink support via `resolver.unstable_enableSymlinks` --- enable this for monorepos before resorting to manual `watchFolders` configuration.

### Common Metro Errors

- **"Unable to resolve module"**: Check `sourceExts`, confirm the file exists, clear cache.
- **"SHA-1 for file ... is not computed"**: Run `npx expo start --clear` or `npx react-native start --reset-cache`.
- **"#{file} has been modified since the last build"**: Restart Metro after native file changes.
- **EMFILE (too many open files)**: Install `watchman` via Homebrew (`brew install watchman`).

Clear the Metro cache with `npx expo start --clear` (Expo) or `npx react-native start --reset-cache` (bare RN). Also delete `$TMPDIR/metro-*` and `$TMPDIR/haste-map-*` for a thorough reset.

## 4. Native Module Bridging

### Expo Modules API (Recommended)

The Expo Modules API is the modern way to write native modules that work in both managed and bare workflows. Define a module in Swift using `ExpoModule` protocol, declare it in `expo-module.config.json`, and it auto-links into the project. The API supports synchronous and asynchronous functions, view components, and event emitters.

Create a local Expo module with `npx create-expo-module@latest --local`. This scaffolds the Swift/Kotlin files, TypeScript types, and config needed to get started. Local modules live inside the project directory and are auto-linked without publishing to npm. Use them for app-specific native functionality that does not warrant a standalone package.

### Legacy Bridge

The legacy bridge uses `RCT_EXPORT_MODULE()` and `RCT_EXPORT_METHOD()` macros in Objective-C, or `@objc` annotations in Swift with a bridging header. NativeModules are accessed via `import { NativeModules } from 'react-native'`. This approach is deprecated in favor of Turbo Modules.

For Swift interop, create a `<AppName>-Bridging-Header.h` file and reference it in Xcode build settings under "Objective-C Bridging Header". Import React headers (`<React/RCTBridgeModule.h>`) in the bridging header.

### Autolinking

React Native autolinking scans `node_modules` for packages containing a `react-native.config.js` with native platform entries. During `pod install`, the autolinking script generates pod entries automatically.

When autolinking fails:
1. Confirm the package has `react-native.config.js` or uses Expo Modules API.
2. Run `npx react-native config` to see what the autolinking resolver detects.
3. Check that the package version matches the RN version.
4. As a last resort, manually add the pod to the Podfile.

## 5. Expo to Bare React Native Migration

### When to Migrate

Stay on Expo managed workflow unless one of these applies:
- A required native SDK has no Expo config plugin and cannot be wrapped with `expo-dev-client`.
- The app requires custom build phases, non-standard Xcode configurations, or a proprietary native framework.
- Organizational policy mandates full native project control in version control.

### Migration Process

Run `npx expo prebuild` to generate the `ios/` and `android/` directories. This is a non-destructive operation --- it creates native projects configured by your `app.json` and config plugins. Commit the generated directories.

After prebuild, customize native files directly. Maintain config plugins for settings that should survive a `prebuild --clean` regeneration. For one-off native edits that config plugins cannot express, document them clearly --- they will be lost on re-prebuild.

Detailed step-by-step instructions, pre-migration checklist, and post-eject troubleshooting are in `references/expo-to-bare-migration.md`.

### What You Gain vs What You Lose

Gains: Full Xcode project control, arbitrary native code, custom build configurations, direct CocoaPods management, ability to use any native SDK.

Losses: OTA updates via `expo-updates` require additional setup, EAS Build still works but local builds require Xcode and CocoaPods, `npx expo prebuild --clean` will overwrite manual native edits.

## 6. Troubleshooting Reference

Consult `gotchas/common-gotchas.md` for a comprehensive catalog of common build failures, runtime crashes, and configuration mistakes. Each entry includes the symptom, root cause, fix, and prevention strategy.

Consult `references/podfile-patterns.md` for Podfile recipes covering Hermes configuration, framework linking modes, Flipper toggles, deployment target overrides, and post-install hooks.

When diagnosing a build failure, follow this order:
1. Read the full error message --- Xcode often buries the real error above the "Build Failed" summary.
2. Clean the build: `cd ios && rm -rf build Pods Podfile.lock && pod install`.
3. Clear Metro cache: `npx expo start --clear`.
4. Clear Xcode derived data: `rm -rf ~/Library/Developer/Xcode/DerivedData`.
5. Check that the iOS deployment target in the Podfile matches or exceeds what all pods require.
6. Verify `node_modules` is up to date: `rm -rf node_modules && npm install`.
7. Check the gotchas document for known issues matching the error pattern.
