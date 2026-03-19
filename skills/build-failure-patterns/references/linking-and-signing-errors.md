# Linking and Code Signing Error Patterns

This file catalogs exact error messages, root causes, and step-by-step fixes for linker errors and code signing failures in Xcode. Linker errors appear after compilation succeeds. Code signing errors appear during the signing phase or at archive/export time.

---

## Linker Errors

### Error: `ld: symbol(s) not found for architecture arm64`
**Category:** Linking
**Frequency:** Common
**Cause:** The linker cannot find one or more symbols required by your code. The referenced function or variable is declared (via a header or import) but its implementation is not present in any linked object file, static library, or framework. Common causes: missing framework in "Link Binary With Libraries," missing `-ObjC` or `-all_load` linker flag, dependency compiled for a different architecture, or a Swift/Objective-C bridging issue.
**Fix:**
1. Identify the missing symbol name. Use `swift demangle <mangled_name>` or `c++filt <mangled_name>` to get the human-readable name.
2. Determine which library or framework provides that symbol.
3. Add the framework/library to the target's "Link Binary With Libraries" in Build Phases.
4. If the symbol is from a CocoaPods or SPM dependency, verify the dependency is installed and the target links against it.
5. For Objective-C categories, add `-ObjC` to "Other Linker Flags."
6. Check "Build Active Architecture Only" -- set to `No` for Release builds.
7. Verify all dependencies are compiled for the same architecture (`lipo -info <path>`).
**Related:** `Undefined symbols for architecture`, `ld: framework not found`, `ld: library not found`

---

### Error: `Undefined symbols for architecture x86_64:` (Simulator)
**Category:** Linking
**Frequency:** Common
**Cause:** A dependency does not include x86_64 slices (Intel simulator). This happens with pre-built binary frameworks that only ship arm64, or when `EXCLUDED_ARCHITECTURES` is misconfigured.
**Fix:**
1. Check if the framework supports x86_64: `lipo -info <framework_binary>`.
2. If not, add `arm64` to `EXCLUDED_ARCHITECTURES` for the Simulator SDK in the **dependency** target (not your app).
3. Or, switch to Apple Silicon simulator (arm64 simulator).
4. In Podfile, add `post_install` hook to exclude arm64 simulator for affected pods.
5. For XCFrameworks, ensure the `ios-arm64_x86_64-simulator` variant is present.
**Related:** `ld: symbol(s) not found for architecture arm64`

---

### Error: `ld: framework not found X`
**Category:** Linking
**Frequency:** Common
**Cause:** The linker's framework search paths do not include the directory containing the referenced framework. The framework may not be installed, may be in the wrong location, or the search path may be incorrect.
**Fix:**
1. Verify the framework exists on disk at the expected path.
2. Add the framework's parent directory to "Framework Search Paths" in Build Settings.
3. If using CocoaPods, run `pod install` to regenerate framework search paths.
4. If the framework was manually added, ensure it is in "Link Binary With Libraries" AND "Embed Frameworks" in Build Phases.
5. For system frameworks (UIKit, Foundation), they should not need search paths -- if this error appears for system frameworks, the SDK path is wrong. Run `xcode-select -s` to fix.
**Related:** `ld: symbol(s) not found`, `No such module`

---

### Error: `ld: library not found for -lX`
**Category:** Linking
**Frequency:** Common
**Cause:** The linker flag `-lX` references a static library `libX.a` that is not in any "Library Search Paths." Often caused by a CocoaPods pod that was removed without running `pod install`, or a manually referenced library that was deleted.
**Fix:**
1. Check "Other Linker Flags" for the `-lX` entry. If the library is no longer needed, remove the flag.
2. If the library is needed, verify `libX.a` exists and add its directory to "Library Search Paths."
3. Run `pod install` if the flag was added by CocoaPods.
4. For `ld: library not found for -lstdc++`, add `libstdc++.tbd` via "Link Binary With Libraries" or switch to `libc++`.
**Related:** `ld: framework not found`

---

### Error: `ld: X duplicate symbol(s) for architecture arm64`
**Category:** Linking
**Frequency:** Moderate
**Cause:** The same symbol is defined in multiple object files or libraries linked into the same target. Common causes: a source file included in multiple targets, `-all_load` pulling duplicate symbols from static libraries, or two pods exporting the same C/ObjC symbol.
**Fix:**
1. Identify the duplicate symbol from the full error output (it lists both `.o` files).
2. If a source file has multiple target memberships, remove it from all but one target.
3. Replace `-all_load` with `-force_load <specific_library>` in "Other Linker Flags."
4. For CocoaPods conflicts, check if two pods vendor the same underlying C library. Use `pod deintegrate`, remove one pod, and `pod install`.
5. For Objective-C, ensure global variable definitions are in `.m` files, not `.h` files.
**Related:** `Duplicate symbol '_X' in: Y.o and Z.o`

---

### Error: `Undefined symbol: _OBJC_CLASS_$_X`
**Category:** Linking
**Frequency:** Common
**Cause:** An Objective-C class is referenced but its implementation is not linked. The class is declared in a header but its `.m` file is not compiled into the target, or the framework containing the class is not linked.
**Fix:**
1. If it is your class, verify the `.m` file is in "Compile Sources" for the target.
2. If it is from a framework, add the framework to "Link Binary With Libraries."
3. Add `-ObjC` to "Other Linker Flags" to force loading of all Objective-C classes from static libraries.
4. For Swift classes exposed to ObjC, verify the `@objc` attribute is present.
**Related:** `ld: symbol(s) not found`, `Undefined symbol: _OBJC_METACLASS_$_X`

---

### Error: `ld: warning: ignoring file X, building for iOS-arm64 but attempting to link with file built for iOS-arm64-simulator`
**Category:** Linking
**Frequency:** Moderate
**Cause:** A library or framework built for the simulator is being linked into a device build, or vice versa. This happens with fat binaries that contain mismatched slices, or when `EXCLUDED_ARCHITECTURES` is wrong.
**Fix:**
1. Use XCFrameworks instead of fat frameworks -- they properly separate device and simulator slices.
2. Check that `EXCLUDED_ARCHITECTURES` does not exclude the target architecture.
3. For CocoaPods, ensure the `post_install` hook is not incorrectly stripping architectures.
4. Rebuild the dependency for the correct platform.
**Related:** `Undefined symbols for architecture`

---

### Error: `ld: bitcode bundle could not be generated`
**Category:** Linking
**Frequency:** Moderate (legacy)
**Cause:** Bitcode is enabled for the target but a linked library does not contain bitcode. Apple deprecated bitcode in Xcode 14 and removed the requirement.
**Fix:**
1. Set `ENABLE_BITCODE = NO` in Build Settings for the target and all dependencies.
2. In Podfile, add a `post_install` hook: `config.build_settings['ENABLE_BITCODE'] = 'NO'`.
3. For Xcode 14+, bitcode is ignored regardless of the setting.
**Related:** `ld: could not reparse object file in bitcode bundle`

---

### Error: `ld: could not reparse object file in bitcode bundle: 'Invalid bitcode version'`
**Category:** Linking
**Frequency:** Rare (legacy)
**Cause:** A bitcode-enabled library was compiled with a different LLVM version than the current Xcode's linker expects.
**Fix:**
1. Disable bitcode (see above).
2. Rebuild the library with the current Xcode version.
**Related:** `ld: bitcode bundle could not be generated`

---

### Error: `dyld: Library not loaded: @rpath/X.framework/X ... Reason: image not found`
**Category:** Linking (runtime)
**Frequency:** Common
**Cause:** The app launches but the dynamic linker cannot find an embedded framework at runtime. The framework is linked but not embedded in the app bundle. This is a build configuration error that manifests at launch.
**Fix:**
1. In Build Phases > "Embed Frameworks," add the framework and set it to "Embed & Sign."
2. Verify "Runpath Search Paths" (`LD_RUNPATH_SEARCH_PATHS`) includes `@executable_path/Frameworks`.
3. For Swift runtime libraries, add `/usr/lib/swift` to Runpath Search Paths.
4. Clean and rebuild -- stale builds may reference an old framework location.
5. For CocoaPods with `use_frameworks!`, ensure the `[CP] Embed Pods Frameworks` script is present in Build Phases.
**Related:** `ld: framework not found` (build-time equivalent)

---

## Code Signing Errors

### Error: `No signing certificate "iOS Distribution" found`
**Category:** Signing
**Frequency:** Common
**Cause:** The Keychain does not contain a valid iOS Distribution certificate, or the certificate's private key is missing. The certificate may have expired, been revoked, or been created on a different machine.
**Fix:**
1. Open Keychain Access and search for "Apple Distribution" or "iPhone Distribution." Check expiry.
2. If missing, go to Xcode > Settings > Accounts > Manage Certificates and click "+" to create a new certificate.
3. If the certificate exists but the private key is on another machine, export the `.p12` file from that machine and import it.
4. For CI environments, install the certificate and private key from a stored `.p12` file using `security import`.
5. Ensure the certificate matches what is selected in Signing & Capabilities.
**Related:** `No signing certificate "iOS Development" found`, `codesign failed with exit code 1`

---

### Error: `Provisioning profile "X" doesn't include signing certificate "Y"`
**Category:** Signing
**Frequency:** Common
**Cause:** The provisioning profile was created with a different signing certificate than the one installed in the Keychain. This happens when certificates are renewed or when a team member downloads a profile tied to someone else's certificate.
**Fix:**
1. In the Apple Developer Portal, edit the provisioning profile and select the correct certificate.
2. Download and install the updated profile.
3. Or, use automatic signing in Xcode to let it manage the certificate-profile relationship.
4. Delete stale profiles: `rm -rf ~/Library/MobileDevice/Provisioning\ Profiles/` and let Xcode re-download.
**Related:** `No signing certificate found`, `Provisioning profile doesn't match bundle identifier`

---

### Error: `Provisioning profile "X" doesn't match bundle identifier "Y"`
**Category:** Signing
**Frequency:** Common
**Cause:** The App ID in the provisioning profile does not match the `PRODUCT_BUNDLE_IDENTIFIER` in the target's Build Settings. Even a single character difference (case, typo, prefix) causes this error.
**Fix:**
1. Compare the bundle identifier in Build Settings with the App ID in the Developer Portal.
2. Either update the bundle identifier to match the profile, or create a new profile with the correct App ID.
3. For wildcard profiles (`com.company.*`), ensure the bundle ID falls under that wildcard.
4. Check that you are not using different bundle IDs for Debug vs Release configurations.
**Related:** `No provisioning profiles with a valid signing identity were found`

---

### Error: `No provisioning profiles with a valid signing identity (i.e. certificate and private key pair) matching the bundle identifier "X" were found`
**Category:** Signing
**Frequency:** Common
**Cause:** Xcode cannot find any provisioning profile that both matches the bundle identifier and has a corresponding signing certificate with its private key in the Keychain.
**Fix:**
1. Enable automatic signing -- Xcode will create the App ID, certificate, and profile.
2. If using manual signing: verify all three match -- bundle ID, certificate, and profile.
3. Ensure the Apple Developer account is signed in under Xcode > Settings > Accounts.
4. Check that you are on the correct Team in Signing & Capabilities.
**Related:** `Provisioning profile doesn't match`, `No signing certificate found`

---

### Error: `The entitlements specified in your application's Code Signing Entitlements file are not permitted`
**Category:** Signing
**Frequency:** Moderate
**Cause:** The app's `.entitlements` file requests a capability (Push Notifications, App Groups, HealthKit, etc.) that is not enabled for the App ID in the Developer Portal or not included in the provisioning profile.
**Fix:**
1. In the Developer Portal > Identifiers, select your App ID and enable the missing capability.
2. Regenerate the provisioning profile after enabling the capability.
3. Verify the entitlements file in Xcode matches exactly (key names are case-sensitive).
4. For automatic signing, toggle the capability off and on in Signing & Capabilities to trigger re-provisioning.
**Related:** `Provisioning profile doesn't include the entitlements`

---

### Error: `resource fork, Finder information, or similar detritus not allowed`
**Category:** Signing
**Frequency:** Moderate
**Cause:** Files in the app bundle contain macOS extended attributes (resource forks, Finder metadata) that are not allowed in signed bundles. This happens when files are copied using Finder or extracted from ZIP archives that preserve macOS metadata.
**Fix:**
1. Run `xattr -cr /path/to/project` to recursively strip extended attributes.
2. For CocoaPods resources, run `xattr -cr Pods/`.
3. Add a Run Script Phase before signing: `xattr -cr "${BUILT_PRODUCTS_DIR}"`.
4. Avoid using Finder to copy files into the project -- use Terminal or Xcode's "Add Files."
**Related:** `codesign failed with exit code 1`

---

### Error: `codesign failed with exit code 1`
**Category:** Signing
**Frequency:** Common
**Cause:** This is the generic code signing failure message. The actual cause is in the lines preceding this message in the build log. Common sub-causes: locked Keychain, expired certificate, missing entitlements, resource fork issues, or the binary being modified after signing.
**Fix:**
1. Read the full build log for the specific sub-error.
2. Unlock the Keychain: `security unlock-keychain -p <password> ~/Library/Keychains/login.keychain-db`.
3. For CI, ensure the Keychain is created and unlocked before the build starts.
4. If the error mentions "User interaction is not allowed," add `-A` when importing the certificate or set the Keychain to not lock.
5. Clean DerivedData and rebuild.
**Related:** All other signing errors -- this is the generic wrapper

---

### Error: `Code Sign error: No codesigning identities found: No codesigning identities (i.e. certificate and private key pairs) matching "iPhone Distribution" were available`
**Category:** Signing
**Frequency:** Common
**Cause:** Same root cause as "No signing certificate found" but phrased differently in older Xcode versions. The distribution certificate or its private key is missing from the Keychain.
**Fix:**
1. Follow the same steps as "No signing certificate found."
2. For Xcode 14+, the certificate type changed from "iPhone Distribution" to "Apple Distribution" -- update any hardcoded `CODE_SIGN_IDENTITY` values.
**Related:** `No signing certificate found`

---

### Error: `Embedded provisioning profile "embedded.mobileprovision" not found`
**Category:** Signing
**Frequency:** Moderate
**Cause:** The build expects a provisioning profile to be embedded in the app bundle but cannot find one. This happens with manual signing when no profile is selected, or when the profile file is corrupted.
**Fix:**
1. In Signing & Capabilities, select a valid provisioning profile.
2. Download the profile from the Developer Portal and double-click to install.
3. Verify the profile appears in `~/Library/MobileDevice/Provisioning\ Profiles/`.
4. Switch to automatic signing temporarily to reset the signing configuration.
**Related:** `No provisioning profiles with a valid signing identity`

---

### Error: `Invalid Signature - Code object is not signed at all`
**Category:** Signing
**Frequency:** Rare
**Cause:** The binary in the app bundle is completely unsigned. This can happen when a custom build script replaces the binary after the signing step, or when a framework is manually added without signing.
**Fix:**
1. Ensure the "Embed & Sign" option is selected for all embedded frameworks.
2. Verify that no Run Script Phase modifies the binary after the "Code Signing" step.
3. Manually sign with `codesign -fs "Apple Distribution: Team Name" <path_to_binary>`.
**Related:** `codesign failed with exit code 1`

---

### Error: `Automatic signing is unable to resolve an issue with the "X" target's entitlements`
**Category:** Signing
**Frequency:** Moderate
**Cause:** Automatic signing cannot create a provisioning profile that includes all the entitlements requested by the target. Some entitlements require manual configuration in the Developer Portal (e.g., Apple Pay, Sign in with Apple).
**Fix:**
1. Go to the Developer Portal > Identifiers and enable the required capability on the App ID.
2. Return to Xcode and let automatic signing regenerate the profile.
3. If the capability requires a merchant ID, App Group, or other configuration, complete that setup in the portal first.
4. As a fallback, switch to manual signing and create the profile manually.
**Related:** `The entitlements specified are not permitted`
