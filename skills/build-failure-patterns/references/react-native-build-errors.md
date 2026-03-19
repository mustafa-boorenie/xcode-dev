# React Native and Expo iOS Build Error Patterns

This file catalogs exact error messages, root causes, and step-by-step fixes for React Native and Expo-specific iOS build failures. These errors occur in the Metro bundler, CocoaPods integration, Hermes engine, native module linking, EAS Build, and the New Architecture (Fabric/TurboModules).

---

### Error: `error: Multiple commands produce '.../Info.plist'` / `Multiple commands produce '.../X.ttf'`
**Category:** Resource
**Frequency:** Common
**Cause:** Two build phases copy the same file into the app bundle. This typically happens when a font or resource is added both manually (in "Copy Bundle Resources") and automatically by a library (e.g., react-native-vector-icons or a CocoaPods resource bundle).
**Fix:**
1. Open the target's Build Phases > "Copy Bundle Resources."
2. Find the duplicate file and remove one entry (keep the one from the library).
3. If using CocoaPods, check the pod's `resource_bundles` or `resources` spec for the conflicting file.
4. Run `pod install` after removing the duplicate to ensure CocoaPods does not re-add it.
5. For Expo, check `app.json` `"fonts"` field -- Expo's autolinking may also copy fonts.
**Related:** `error: Duplicate output file` in build log

---

### Error: `Unable to resolve module 'X' from 'Y'`
**Category:** Compilation (Metro)
**Frequency:** Common
**Cause:** The Metro bundler cannot find the imported module. The package is not installed, the Metro cache is stale, or the module's `main` / `react-native` field in `package.json` points to a nonexistent file.
**Fix:**
1. Verify the package is installed: `ls node_modules/X`.
2. Delete Metro cache: `npx react-native start --reset-cache`.
3. Delete `node_modules` and reinstall: `rm -rf node_modules && npm install`.
4. Check `metro.config.js` for custom resolver settings that may exclude the module.
5. For monorepos, ensure `watchFolders` and `nodeModulesPaths` include the correct paths.
6. For Expo, run `npx expo start -c` to clear cache.
**Related:** `Module not found: Can't resolve`, `None of these files exist`

---

### Error: `'React/RCTBridgeModule.h' file not found` / `'React/RCTEventDispatcher.h' file not found`
**Category:** Compilation
**Frequency:** Common
**Cause:** The React Native header search paths are misconfigured. This frequently occurs after upgrading React Native, when CocoaPods caches are stale, or when a native module uses the old `#import <React/X.h>` path that moved.
**Fix:**
1. Run `cd ios && pod deintegrate && pod install`.
2. Clean DerivedData: `rm -rf ~/Library/Developer/Xcode/DerivedData`.
3. For React Native 0.71+, ensure `use_react_native!` is in the Podfile with the correct path.
4. Check that the pod `React-Core` is installed and not excluded by Podfile conditions.
5. For the New Architecture, ensure `RCT_NEW_ARCH_ENABLED=1` is set consistently.
**Related:** `Could not build module 'React'`, `'RCTBridge.h' file not found`

---

### Error: `[Hermes] Replace Hermes for the right configuration, if needed` / Hermes build phase failure
**Category:** Compilation
**Frequency:** Common
**Cause:** The `[CP-User] [Hermes] Replace Hermes for the right configuration, if needed` script phase fails. Common causes: a `.xcode.env.local` file with an incorrect Node path, corrupted Hermes pre-built binaries, or a version mismatch between the Hermes pod and React Native.
**Fix:**
1. Delete `ios/.xcode.env.local` if it exists -- it may contain a stale Node path.
2. Run `rm -rf ios/Pods && cd ios && pod install`.
3. Verify `hermes_enabled` is set correctly in the Podfile: `flags = get_default_flags(); :hermes_enabled => flags[:hermes_enabled]`.
4. For React Native 0.70+, Hermes is the default engine. Do not mix JSC and Hermes.
5. Clean DerivedData and rebuild.
**Related:** `'hermes/hermes.h' file not found`

---

### Error: `Flipper-Folly: 'fmt/core.h' file not found` / Flipper build failures
**Category:** Compilation
**Frequency:** Common
**Cause:** Flipper's C++ dependencies (Folly, fmt, OpenSSL) fail to compile. Flipper has frequent compatibility issues with new Xcode versions and Apple Silicon.
**Fix:**
1. **Recommended:** Remove Flipper entirely. For React Native 0.73+, Flipper is no longer included by default. Comment out or delete all Flipper-related lines in the Podfile.
2. If Flipper is needed, pin to a compatible version: `use_flipper!({ 'Flipper' => '0.182.0' })`.
3. Add a `post_install` hook to force the C++ standard: `config.build_settings['CLANG_CXX_LANGUAGE_STANDARD'] = 'c++17'`.
4. For Apple Silicon Macs, exclude arm64 simulator architecture for Flipper pods.
**Related:** `'openssl/opensslv.h' file not found`, `'boost/...' file not found`

---

### Error: `No component found for view with name 'X'`
**Category:** Linking (runtime)
**Frequency:** Common
**Cause:** A React Native native component (e.g., `RNSScreen`, `RNGestureHandlerRootView`) is referenced in JavaScript but its native module is not linked. The pod was not installed, auto-linking failed, or the native module requires manual registration.
**Fix:**
1. Run `cd ios && pod install` to ensure all native modules are linked.
2. Verify the pod is in `Podfile.lock`. If missing, check that the JS package is in `package.json` dependencies (not devDependencies for native modules).
3. For React Native 0.68+, auto-linking should handle registration. Run `npx react-native config` to verify the library is detected.
4. For the New Architecture, verify the component is registered as a Fabric component.
5. Restart the Metro bundler and rebuild the app.
**Related:** `Invariant Violation: requireNativeComponent: "X" was not found in the UIManager`

---

### Error: `Unable to find a specification for 'X'` (pod install)
**Category:** Resource
**Frequency:** Common
**Cause:** CocoaPods cannot find the requested pod in its spec repos. The pod name is misspelled, the spec repo is outdated, or a private pod's source is not configured.
**Fix:**
1. Run `pod repo update` to update the local spec repo cache.
2. Run `pod install --repo-update` to combine install and update.
3. Verify the pod name and version in the Podfile are correct.
4. For private pods, ensure the source URL is at the top of the Podfile: `source 'https://github.com/...'`.
5. For Expo, run `npx expo prebuild --clean` to regenerate the Podfile.
**Related:** `CDN: trunk URL couldn't be downloaded`, `CocoaPods could not find compatible versions`

---

### Error: `The Swift pod 'X' depends upon 'Y', which does not define modules. To opt into those targets generating module maps, set 'use_modular_headers!' globally, or 'modular_headers => true' for 'Y'`
**Category:** Compilation
**Frequency:** Common
**Cause:** A Swift pod imports an Objective-C pod that does not have module maps generated. Swift requires module maps to import Objective-C code.
**Fix:**
1. Add `use_modular_headers!` at the top of the Podfile (global, affects all pods).
2. Or, selectively enable for the specific pod: `pod 'Y', :modular_headers => true`.
3. For React Native projects, avoid global `use_modular_headers!` as it can cause other issues. Instead, enable it selectively for the problematic pods.
4. Some pods fix this by adding `DEFINES_MODULE => 'YES'` in their podspec -- check if a newer version is available.
**Related:** `No such module 'Y'` in Swift files

---

### Error: `RCTAppDelegate.h not found` / New Architecture build failures
**Category:** Compilation
**Frequency:** Moderate
**Cause:** The project is not properly configured for React Native's New Architecture (Fabric + TurboModules). Header paths changed in RN 0.71+ and again in 0.73+.
**Fix:**
1. Ensure `AppDelegate.mm` (not `.m`) imports `<React/RCTBundleURLProvider.h>` and `<React/RCTRootView.h>`.
2. For RN 0.76+, `AppDelegate` should inherit from `RCTAppDelegate` and override `bundleURL`.
3. Set `RCT_NEW_ARCH_ENABLED=1` in the Podfile's `post_install` if enabling the New Architecture.
4. Run `cd ios && RCT_NEW_ARCH_ENABLED=1 pod install`.
5. Clean DerivedData after switching architecture modes.
**Related:** `'React/RCTBridgeModule.h' file not found`, `Cannot find interface declaration for 'RCTAppDelegate'`

---

### Error: `TurboModuleRegistry: Could not find module 'X'`
**Category:** Linking (runtime)
**Frequency:** Moderate
**Cause:** A TurboModule is imported in JavaScript but not registered on the native side. The module's codegen output is missing, the module is not installed, or the `package.json` `codegenConfig` is incorrect.
**Fix:**
1. Verify the module's `package.json` has a valid `codegenConfig` section.
2. Run `cd ios && pod install` -- codegen runs during pod install for the New Architecture.
3. Check that the module's `.podspec` includes the codegen output directory in source files.
4. Verify `RCTAppDependencyProvider` is set up correctly in `AppDelegate.mm` (RN 0.77+).
5. For third-party modules, check if they support the New Architecture.
**Related:** `No component found for view with name`

---

### Error: `Fabric component 'X' is not registered`
**Category:** Linking (runtime)
**Frequency:** Moderate
**Cause:** A Fabric (New Architecture) native component is not properly registered. The component's codegen spec is missing, the pod was not installed with New Architecture enabled, or the component descriptor is not in the app's component registry.
**Fix:**
1. Ensure `codegenConfig` in the component's `package.json` is correct.
2. Run `RCT_NEW_ARCH_ENABLED=1 pod install` in the `ios` directory.
3. Verify the component's native code includes the `ComponentDescriptorProvider`.
4. Check that `MainComponentsRegistry.cpp` (or equivalent) includes the component.
**Related:** `TurboModuleRegistry: Could not find module`

---

### Error: `react-native-reanimated: 'Could not build module React'` / Reanimated build failures
**Category:** Compilation
**Frequency:** Common
**Cause:** react-native-reanimated has custom Babel plugins and native C++ code that frequently conflict with Xcode updates, React Native version changes, and the New Architecture migration. The `REAModule.h` or `REAEventDispatcher.h` import fails when React headers move.
**Fix:**
1. Ensure Reanimated version is compatible with your React Native version (check the compatibility table in Reanimated docs).
2. Add to `babel.config.js`: `plugins: ['react-native-reanimated/plugin']` (must be last plugin).
3. Run `cd ios && pod deintegrate && pod install`.
4. Clean DerivedData and Metro cache: `npx react-native start --reset-cache`.
5. For New Architecture, use Reanimated 3.x+ which has Fabric support.
**Related:** `'React/RCTEventDispatcher.h' file not found`

---

### Error: `react-native-screens: Undefined symbols for architecture arm64: "_OBJC_CLASS_$_RNSScreenView"`
**Category:** Linking
**Frequency:** Moderate
**Cause:** react-native-screens native module is not properly linked. Auto-linking may have failed, the pod is not installed, or there is a version mismatch.
**Fix:**
1. Run `cd ios && pod install`.
2. Verify `RNScreens` appears in the Pods project.
3. Ensure `react-native-screens` is in `dependencies` (not `devDependencies`) in `package.json`.
4. For manual linking (rare), add `RNScreens.xcodeproj` to your project and link the binary.
5. Clean DerivedData and rebuild.
**Related:** `No component found for view with name 'RNSScreen'`

---

### Error: `Bundle URL is nil` / `No bundle URL present`
**Category:** Resource (runtime)
**Frequency:** Common
**Cause:** The app cannot find the JavaScript bundle at launch. In Debug, Metro is not running or not reachable. In Release, the bundle was not embedded during the build.
**Fix:**
1. **Debug:** Start Metro with `npx react-native start` (or `npx expo start`). Ensure the Mac and device/simulator are on the same network.
2. **Debug (device):** Replace `localhost` with the Mac's IP in the bundle URL.
3. **Release:** Verify the "Bundle React Native code and images" build phase exists and runs successfully.
4. Check that the scheme is set to "Release" for archive builds -- Debug builds use Metro, Release embeds the bundle.
5. For Expo, run `npx expo run:ios` which handles bundling automatically.
**Related:** `Unable to resolve module` (if Metro starts but cannot find modules)

---

### Error: `dyld: Library not loaded: @rpath/hermes.framework/hermes ... Reason: image not found`
**Category:** Linking (runtime)
**Frequency:** Moderate
**Cause:** The Hermes framework is linked but not embedded in the app bundle. This happens when switching between Hermes and JSC without a clean pod install, or when the embed phase is missing.
**Fix:**
1. Run `cd ios && pod deintegrate && pod install`.
2. In Xcode, check Build Phases > "Embed Frameworks" for `hermes.framework`.
3. Clean DerivedData and rebuild.
4. For React Native 0.70+, Hermes is bundled with RN -- do not install a separate `hermes-engine` pod.
**Related:** `dyld: Library not loaded` for any framework

---

### Error: `EAS Build: "None of these files exist"` / missing gitignored files
**Category:** Resource
**Frequency:** Common (Expo/EAS)
**Cause:** EAS Build uploads your project respecting `.gitignore`. If a required file (env config, generated code, native module) is gitignored, it will not be present on the build server.
**Fix:**
1. Check `.gitignore` for the missing file. Remove it from `.gitignore` or use EAS secrets.
2. For environment files (`.env`), use `eas secret:create` to set environment variables on the build server.
3. For generated files, add a `prebuild` step in `eas.json` that generates them: `"prebuild": "npx expo prebuild"`.
4. For `ios/` directory in managed workflow, run `npx expo prebuild` locally and commit the output, or let EAS run it.
**Related:** `Unable to resolve module`

---

### Error: `EAS Build: "Could not find proper version of cocoapods (X.Y.Z)"` / CocoaPods version conflict
**Category:** Resource (EAS)
**Frequency:** Moderate
**Cause:** The EAS Build image has a different CocoaPods version than what `Podfile.lock` specifies. The build image may be outdated or the local CocoaPods version is newer.
**Fix:**
1. Update the `image` field in `eas.json` to use a newer build image: `"image": "latest"` or a specific image version.
2. Run `pod install` locally with the same CocoaPods version as the build image, then commit `Podfile.lock`.
3. Add a `"cache": { "key": "v2" }` entry in `eas.json` to invalidate the build cache.
4. For managed workflow, `npx expo prebuild --clean` regenerates the Podfile.
**Related:** `pod install` failures during EAS Build

---

### Error: `EAS Build: credential errors / "No provisioning profile found"` in EAS
**Category:** Signing (EAS)
**Frequency:** Common
**Cause:** EAS Build cannot find or match the provisioning profile and certificate for the build. Credentials may not be configured, may have expired, or the bundle identifier in `app.json` does not match the provisioning profile.
**Fix:**
1. Run `eas credentials` to manage iOS credentials interactively.
2. For the first build, EAS can create credentials automatically -- choose "Let EAS manage" when prompted.
3. Verify `bundleIdentifier` in `app.json` matches the provisioning profile's App ID.
4. For existing credentials, run `eas credentials` and check certificate expiry.
5. To reset credentials, run `eas credentials` > iOS > remove existing > let EAS create new ones.
**Related:** `codesign failed with exit code 1`, `No signing certificate found`

---

### Error: `EAS Build: Out of Memory (OOM) during build`
**Category:** Resource (EAS)
**Frequency:** Moderate
**Cause:** The build process exceeds the memory limit on the EAS Build server. Large projects with many dependencies, heavy codegen, or memory-intensive build plugins can trigger this.
**Fix:**
1. Upgrade to a larger EAS Build worker: set `"resourceClass": "m-medium"` or `"m-large"` in `eas.json`.
2. Reduce the number of parallel compilation jobs: add `SWIFT_COMPILATION_MODE = "singlefile"` in the Podfile `post_install`.
3. Remove unused dependencies to reduce the build graph.
4. For monorepos, ensure only the necessary workspace packages are included.
**Related:** `Command PhaseScriptExecution failed with a nonzero exit code` (sometimes OOM manifests as script failure)

---

### Error: `Command PhaseScriptExecution failed with a nonzero exit code`
**Category:** Compilation
**Frequency:** Common
**Cause:** A Run Script build phase exited with a non-zero code. This is a generic wrapper -- the actual error is in the script's output. Common culprits: `[CP] Copy Pods Resources`, `Bundle React Native code and images`, Sentry upload, and custom scripts.
**Fix:**
1. Expand the error in the build log to see the script's actual output.
2. For `Bundle React Native code and images`: verify Node is in PATH and Metro can bundle successfully (`npx react-native bundle --platform ios --dev false --entry-file index.js --bundle-output /tmp/test.jsbundle`).
3. For `[CP] Copy Pods Resources`: check for missing or duplicate resources (see "Multiple commands produce").
4. For custom scripts: run the script manually in Terminal to see full output.
5. Check that `set -e` in scripts causes early failure -- look for the actual failing command.
**Related:** All build phase errors

---

### Error: `CocoaPods could not find compatible versions for pod "X"` / dependency resolution failures
**Category:** Resource
**Frequency:** Common
**Cause:** CocoaPods cannot satisfy all version constraints simultaneously. One pod requires version `>= 2.0` of a shared dependency while another requires `< 2.0`. Common with `ExpoModulesCore`, `React-Core`, and Firebase pods.
**Fix:**
1. Run `pod install --repo-update` to fetch the latest podspec versions.
2. Check `Podfile.lock` for version pins that conflict with requirements.
3. Remove `Podfile.lock` and `Pods/`, then `pod install` to resolve from scratch.
4. For Expo, run `npx expo prebuild --clean` to regenerate the entire `ios/` directory.
5. Pin conflicting pods to specific compatible versions in the Podfile.
6. Check the library's GitHub issues for known compatibility matrices.
**Related:** `Unable to find a specification for`, `[!] CocoaPods could not find compatible versions`

---

### Error: `'use_frameworks!' and static linking conflict` / `The 'Pods-X' target has transitive dependencies that include statically linked binaries`
**Category:** Linking
**Frequency:** Moderate
**Cause:** The Podfile uses `use_frameworks!` (dynamic) but some pods are static libraries that cannot be dynamically linked. This is common in React Native projects that add Firebase or other pods requiring `use_frameworks!`.
**Fix:**
1. Use `use_frameworks! :linkage => :static` instead of plain `use_frameworks!` (CocoaPods 1.9+).
2. For React Native 0.69+, the default Podfile handles this. Do not add `use_frameworks!` unless a specific pod requires it.
3. For Firebase, follow the official React Native Firebase Podfile configuration which uses `use_frameworks! :linkage => :static` with specific `$RNFirebaseAsStaticFramework = true`.
4. Check if the conflicting pod has a `static_framework = true` flag in its podspec.
**Related:** `ld: framework not found`, `dyld: Library not loaded`
