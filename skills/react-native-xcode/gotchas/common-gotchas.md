# React Native / Expo Xcode Gotchas

A living document of common mistakes, build failures, and runtime surprises when building React Native and Expo apps for iOS.

---

### "Multiple commands produce" Error After Pod Install

**Symptom:** Xcode build fails with "Multiple commands produce '.../<Resource>.bundle'" or "Multiple commands produce '.../Info.plist'". The error appears in the build log immediately after a clean `pod install`.

**Cause:** Two or more pods output a resource bundle or file with the same name. This commonly happens when a pod has both a static library target and a resource bundle target that collide, or when `use_frameworks!` changes how resources are packaged.

**Fix:** Clean the build folder (`Product > Clean Build Folder` in Xcode or `rm -rf ios/build`). Delete `Pods/` and `Podfile.lock`, then re-run `pod install`. If the error persists, check for duplicate pod entries in the Podfile or conflicting resource bundles. Adding `install! 'cocoapods', :deterministic_uuids => false` to the Podfile can also resolve UUID collisions.

**Prevention:** Always run `pod install` from a clean state after modifying the Podfile. Avoid manually editing files inside `ios/Pods/`.

---

### Hermes Crash on M1 Simulator (arm64 Exclusion)

**Symptom:** App crashes immediately on launch in the iOS Simulator on an Apple Silicon Mac. The crash log references Hermes or shows `EXC_BAD_ACCESS` in `hermes::vm::`.

**Cause:** A pre-built Hermes binary lacks an arm64 simulator slice, or conflicting architecture settings force the wrong binary to load. This was common in RN 0.69 and earlier.

**Fix:** Update React Native to 0.71+ where Hermes ships universal binaries. If stuck on an older version, add `config.build_settings['EXCLUDED_ARCHS[sdk=iphonesimulator*]'] = 'arm64'` in the Podfile post-install hook and run the simulator under Rosetta.

**Prevention:** Use React Native 0.71+ and Expo SDK 49+, which ship arm64 simulator-compatible Hermes binaries out of the box.

---

### use_frameworks! Breaking Certain Pods

**Symptom:** Build errors like "module 'X' not found", "ld: framework not found", or missing resources at runtime after adding `use_frameworks!` to the Podfile.

**Cause:** Some pods assume static library linking and reference headers or resources using paths that break under framework packaging. C++ pods, pods with `.modulemap` files, and pods that bundle non-code resources are especially prone to this.

**Fix:** Switch to `use_frameworks! :linkage => :static` instead of bare `use_frameworks!`. For Firebase specifically, add `$RNFirebaseAsStaticFramework = true` before the target block. For individual problematic pods, override their build type in a `pre_install` hook.

**Prevention:** Default to static linkage. Only use dynamic frameworks when a specific SDK requires it, and test the build immediately after adding `use_frameworks!`.

---

### Metro Cache Serving Stale Bundle

**Symptom:** Code changes do not appear in the running app. The app shows old behavior, old UI, or old error messages despite saving changes and hot reload triggering.

**Cause:** Metro's transformer cache or Haste module map is stale. This can happen after branch switches, dependency changes, moving files, or clearing `node_modules` without restarting Metro.

**Fix:** Stop Metro and restart with cache clearing: `npx expo start --clear` (Expo) or `npx react-native start --reset-cache` (bare RN). For a thorough reset, also delete `$TMPDIR/metro-*` and `$TMPDIR/haste-map-*`.

**Prevention:** Always restart Metro after `npm install`, branch switches that change dependencies, or file renames/moves. Use `--clear` flag as a first response when behavior seems inconsistent with code.

---

### EAS Build Succeeding Locally but Failing in Cloud

**Symptom:** `npx expo run:ios` works on your machine, but `eas build --platform ios` fails with missing module errors, credential errors, or environment variable issues.

**Cause:** Local builds use your machine's environment (Node version, Ruby version, installed tools, env vars, keychain credentials). EAS Build runs in a clean cloud environment that only has what `eas.json` and the project declare.

**Fix:** Check these differences:
1. **Environment variables:** Add secrets via `eas secret:create` or in `eas.json` build profile `env` field.
2. **Node version:** Specify in `eas.json` under `build.production.node`.
3. **Credentials:** Run `eas credentials` to verify provisioning profiles and certificates are uploaded.
4. **Native dependencies:** Ensure all required pods are declared in the Podfile and not relying on globally installed tools.

**Prevention:** Define all environment dependencies explicitly in `eas.json`. Run `eas build --platform ios --local` to simulate cloud builds on your machine before pushing to EAS.

---

### Expo SDK Upgrade Breaking Native Modules

**Symptom:** After running `npx expo install expo@latest` and `npx expo install --fix`, the app fails to compile with errors in native module code, missing symbols, or version incompatibility warnings.

**Cause:** Major Expo SDK upgrades often bump the underlying React Native version and change native APIs. Third-party native modules pinned to an older RN version may not compile against the new headers.

**Fix:** Check the Expo SDK changelog for breaking changes and migration steps. Update third-party native modules to versions compatible with the new RN version. Run `npx expo prebuild --clean` to regenerate native projects. Run `cd ios && pod install` to re-resolve pods.

**Prevention:** Read the full Expo SDK changelog before upgrading. Upgrade in a feature branch. Test the build before touching any other code. Pin third-party packages to versions tested against the target Expo SDK.

---

### Autolinking Not Finding a Native Module

**Symptom:** `NativeModule.X is null` at runtime, or `pod install` does not include a pod you expected to be auto-linked.

**Cause:** The package either lacks a `react-native.config.js` file, declares its platforms incorrectly, or is installed in a `node_modules` location that the autolinking resolver does not scan (common in monorepos with hoisted dependencies).

**Fix:** Run `npx react-native config` to inspect what autolinking detects. If the package is missing, check if it needs manual linking. Add it directly to the Podfile as a fallback. For monorepos, ensure `watchFolders` and `nodeModulesPaths` in `metro.config.js` include the correct paths.

**Prevention:** After installing any package with native code, run `cd ios && pod install` and verify the pod appears in the output. Check the package README for manual linking instructions.

---

### React Native Version Mismatch Between JS and Native

**Symptom:** Red error screen at runtime: "React Native version mismatch. JavaScript version: 0.73.x. Native version: 0.72.x." The app launches but immediately shows this error.

**Cause:** The compiled native binary embeds a React Native version that differs from the `react-native` package resolved by Metro in `node_modules`. This happens after upgrading JS dependencies without rebuilding the native project.

**Fix:** Rebuild the native project: `npx expo prebuild --clean && cd ios && pod install && cd .. && npx expo run:ios`. For EAS, trigger a new build.

**Prevention:** Always rebuild the native project after changing the `react-native` version in `package.json`. Never assume a JS-only update is sufficient when the RN version changes.

---

### Flipper Causing Build Failures

**Symptom:** Build fails with errors in Flipper-related files: `FlipperKit`, `FlipperTransportType`, `Flipper-Folly`, or `libevent` compilation errors. Often manifests as C++ template errors or missing headers.

**Cause:** Flipper has complex C++ dependencies (Folly, libevent, OpenSSL) that are sensitive to Xcode version changes, macOS SDK updates, and architecture settings. Flipper is deprecated in RN 0.74+.

**Fix:** Disable Flipper in the Podfile by setting `:flipper_configuration => FlipperConfiguration.disabled` in the `use_react_native!` call. In Expo, set `"ios.flipper": false` in `expo-build-properties`. Then clean and reinstall pods: `cd ios && rm -rf Pods Podfile.lock && pod install`.

**Prevention:** Disable Flipper in all CI/CD build profiles. For RN 0.74+, remove all Flipper references. Use Reactotron or the built-in React Native DevTools as alternatives.

---

### CocoaPods CDN Timeout / Spec Repo Issues

**Symptom:** `pod install` hangs or fails with "CDN: trunk URL couldn't be downloaded", "Unable to find a specification for...", or network timeout errors.

**Cause:** The CocoaPods CDN (`cdn.cocoapods.org`) is unreachable due to network issues, DNS problems, or corporate firewall restrictions. Alternatively, a cached spec repo is corrupted.

**Fix:** Clear the CocoaPods cache: `pod cache clean --all`. Remove the local spec repo cache: `rm -rf ~/.cocoapods/repos`. Retry `pod install`. If CDN issues persist, switch to the Git-based spec repo by adding `source 'https://github.com/CocoaPods/Specs.git'` to the Podfile (slower but more reliable behind firewalls). Check DNS settings if the CDN is unreachable.

**Prevention:** Use a stable network connection for `pod install`. In CI environments, cache the `Pods/` directory between builds to reduce CDN dependency. Consider committing `Podfile.lock` to ensure reproducible installs.

---

### Xcode "No such module" for React Native Imports

**Symptom:** Xcode shows a red "No such module 'React'" or "No such module 'ReactCommon'" error in Swift files. The error appears even though `pod install` completed successfully.

**Cause:** The module map for React was not generated, or Xcode's index is stale. This often happens after switching branches, cleaning derived data, or when the header search paths are misconfigured.

**Fix:** Close Xcode. Run `cd ios && rm -rf Pods Podfile.lock build && pod install`. Reopen the `.xcworkspace`. If the error persists, delete Xcode derived data: `rm -rf ~/Library/Developer/Xcode/DerivedData`. Build once (`Cmd+B`) --- the error often resolves after the first successful compilation generates the module maps.

**Prevention:** Always clean and reinstall pods after branch switches that modify `package.json` or the Podfile. Do not delete `Pods/` without running `pod install` immediately after.

---

### iOS Deployment Target Mismatch Between Podfile and Project

**Symptom:** Warning "The iOS deployment target is set to X.X, but the range of supported deployment target versions is Y.Y to Z.Z" for multiple pods. Or build failure when a pod requires a higher deployment target than the project declares.

**Cause:** The Podfile declares `platform :ios, '13.0'` but a dependency requires iOS 15.0+. Or individual pod targets have deployment targets that differ from the main project target.

**Fix:** Raise the platform version in the Podfile to satisfy the highest requirement: `platform :ios, '15.1'`. Add a post-install hook to force all pod targets to the same minimum. In Expo, use `expo-build-properties` to set `deploymentTarget`.

**Prevention:** Before adding a new dependency, check its minimum iOS version in its podspec or README. Set the Podfile platform version to the highest minimum required by any dependency.

---

### Missing Push Notification Capability After Prebuild

**Symptom:** Push notifications do not work. The app does not prompt for notification permissions, or `APNs` registration fails silently. Checking Xcode shows the Push Notifications capability is absent.

**Cause:** `npx expo prebuild` only adds capabilities that are declared in `app.json` under `expo.ios.entitlements` or configured via a config plugin. If push notification entitlements are not declared, the generated Xcode project lacks the capability.

**Fix:** Add the entitlement in `app.json`:
```json
{
  "expo": {
    "ios": {
      "entitlements": {
        "aps-environment": "development"
      }
    }
  }
}
```
Then re-run `npx expo prebuild --clean`. Alternatively, add the capability manually in Xcode under Signing & Capabilities.

**Prevention:** Declare all required entitlements in `app.json` before running prebuild. Use `expo-notifications` which includes a config plugin that adds the entitlement automatically.

---

### Bundle Identifier Mismatch Between app.json and Xcode

**Symptom:** EAS Build fails with provisioning profile errors. Or the app installs alongside an existing version instead of replacing it. Or push notification certificates do not match.

**Cause:** The bundle identifier in `app.json` (`expo.ios.bundleIdentifier`) differs from what Xcode has in the project's General > Identity settings. This happens when someone changes the identifier in Xcode without updating `app.json`, or vice versa.

**Fix:** Ensure `expo.ios.bundleIdentifier` in `app.json` matches the Xcode project exactly. Run `npx expo prebuild --clean` to regenerate the native project from `app.json` as the source of truth. Update provisioning profiles to match via `eas credentials`.

**Prevention:** Always treat `app.json` as the single source of truth for the bundle identifier. Never change it directly in Xcode without also updating `app.json`.

---

### EAS Build Credential Issues (Provisioning Profiles)

**Symptom:** EAS Build fails with "No provisioning profile found", "Provisioning profile doesn't match bundle identifier", or "Certificate has expired".

**Cause:** The provisioning profile stored in EAS does not match the current bundle identifier, has expired, or the associated distribution certificate was revoked. This also happens when switching between development and distribution profiles without updating EAS.

**Fix:** Run `eas credentials` to inspect and manage credentials interactively. Use `eas credentials --platform ios` to view current profiles. Select "Remove" for outdated profiles, then let EAS generate new ones on the next build. For manual management, upload a new provisioning profile via `eas credentials`.

**Prevention:** Use EAS-managed credentials (the default) rather than manual credentials. Let EAS handle provisioning profile generation and renewal. Run `eas credentials` periodically to check for expiring certificates. Set up ASC API keys in `eas.json` for automated credential management.

---

### Xcode Build Fails After macOS or Xcode Update

**Symptom:** A project that built successfully before a macOS or Xcode update now fails with compiler errors, linker errors, or warnings-turned-errors in pod code.

**Cause:** New Xcode versions introduce stricter compiler warnings, deprecate APIs, change default build settings, or update the embedded iOS SDK. Pods compiled against the old SDK may contain code that the new compiler rejects.

**Fix:** Update CocoaPods (`gem install cocoapods`). Run `cd ios && rm -rf Pods Podfile.lock build && pod install`. Update any pods that have known compatibility issues with the new Xcode version. If pod code produces warnings-as-errors, add `inhibit_all_warnings!` to the Podfile or suppress warnings per-pod with `:inhibit_warnings => true`.

**Prevention:** Check React Native and Expo compatibility notes before updating Xcode. Wait 1-2 weeks after a major Xcode release for community packages to publish fixes. Keep a backup Xcode version installed via `xcode-select` for fallback.

---

### "Unable to boot the Simulator" or Simulator Not Found

**Symptom:** `npx expo run:ios` or `npx react-native run-ios` fails with "Unable to boot the Simulator" or "Could not find iPhone 15 simulator".

**Cause:** The specified simulator runtime is not installed, or Xcode's simulator list is outdated after an Xcode update. The default simulator name in the build command may not match any installed simulator.

**Fix:** List available simulators with `xcrun simctl list devices`. Specify a valid simulator: `npx expo run:ios --device "iPhone 16"`. Install missing simulator runtimes via Xcode > Settings > Platforms. If simulators are corrupted, reset with `xcrun simctl erase all`.

**Prevention:** After Xcode updates, verify simulator runtimes are installed. Specify simulator names explicitly in build scripts rather than relying on defaults.
