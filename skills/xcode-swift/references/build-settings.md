# Xcode Build Settings Reference

Comprehensive reference for critical Xcode build settings, xcconfig syntax, and common misconfigurations.

## Swift and Language Settings

### SWIFT_VERSION

Specifies the Swift language version for the target.

| Value | Meaning |
|-------|---------|
| `5.0` | Swift 5.x language mode (default for most projects) |
| `6.0` | Swift 6 language mode — strict concurrency enforced |

When set at the project level, all targets inherit it. Override per-target when migrating incrementally to Swift 6.

### SWIFT_STRICT_CONCURRENCY

Controls the strictness of concurrency checking without requiring Swift 6 language mode.

| Value | Meaning |
|-------|---------|
| `minimal` | Only check explicitly concurrent code (default in Swift 5 mode) |
| `targeted` | Check `Sendable` conformances and `@Sendable` closures |
| `complete` | Full data-race safety checking (equivalent to Swift 6 enforcement) |

Set to `targeted` or `complete` as a migration step before switching `SWIFT_VERSION` to `6.0`.

### SWIFT_UPCOMING_FEATURE_FLAGS

Opt into specific Swift evolution proposals before they become the default. Space-separated list.

Common flags:
- `ExistentialAny` — require `any` keyword for existential types
- `BareSlashRegexLiterals` — enable `/regex/` literal syntax
- `InferSendableFromCaptures` — infer `Sendable` for closures from captured values
- `StrictConcurrency` — equivalent to `SWIFT_STRICT_CONCURRENCY = complete`
- `GlobalConcurrency` — stricter global variable isolation
- `DisableOutwardActorInference` — stop inferring actor isolation from context

Example: `SWIFT_UPCOMING_FEATURE_FLAGS = ExistentialAny BareSlashRegexLiterals`

### OTHER_SWIFT_FLAGS

Additional flags passed to the Swift compiler. Always use `$(inherited)` when adding flags.

Common values:
- `-D STAGING` — define a custom compilation condition
- `-Xfrontend -warn-long-function-bodies=200` — warn on slow-to-compile functions
- `-Xfrontend -warn-long-expression-type-checking=200` — warn on slow type-checking expressions
- `-enable-actor-data-race-checks` — runtime checks for data races (Debug only)

## Deployment and Platform

### IPHONEOS_DEPLOYMENT_TARGET

Minimum iOS version the app supports. Controls API availability checking. Set at the project level; override per-target only when a framework needs a different floor.

Common values: `16.0`, `17.0`, `18.0`

Equivalent settings for other platforms:
- `MACOSX_DEPLOYMENT_TARGET` (macOS)
- `WATCHOS_DEPLOYMENT_TARGET` (watchOS)
- `TVOS_DEPLOYMENT_TARGET` (tvOS)
- `XROS_DEPLOYMENT_TARGET` (visionOS)

### TARGETED_DEVICE_FAMILY

Controls which device families the app supports.

| Value | Meaning |
|-------|---------|
| `1` | iPhone only |
| `2` | iPad only |
| `1,2` | Universal (iPhone + iPad) |
| `1,2,7` | iPhone + iPad + Apple Vision Pro |

### SUPPORTED_PLATFORMS

Space-separated list of platform identifiers: `iphoneos`, `iphonesimulator`, `macosx`, `watchos`, `watchsimulator`, `appletvos`, `appletvsimulator`, `xros`, `xrsimulator`.

## Code Signing

### CODE_SIGN_IDENTITY

The signing identity used to sign the binary.

| Value | Meaning |
|-------|---------|
| `Apple Development` | Development signing (local builds) |
| `Apple Distribution` | Distribution signing (App Store, Ad Hoc) |
| `iPhone Developer` | Legacy development identity |
| `iPhone Distribution` | Legacy distribution identity |
| `-` | Ad hoc signing (no identity — for macOS CLI tools) |

### CODE_SIGN_STYLE

| Value | Meaning |
|-------|---------|
| `Automatic` | Xcode manages provisioning profiles and signing certificates |
| `Manual` | Developer specifies exact profile and identity |

Use `Automatic` for local development. Use `Manual` for CI/CD where profiles are installed explicitly.

### PRODUCT_BUNDLE_IDENTIFIER

The unique reverse-DNS identifier for the app (e.g., `com.company.appname`). Must match the App ID in the Apple Developer portal. For extensions, use the parent app identifier with a suffix (e.g., `com.company.appname.widget`).

### PROVISIONING_PROFILE_SPECIFIER

When `CODE_SIGN_STYLE = Manual`, set this to the name or UUID of the provisioning profile. Prefer the name for readability.

### DEVELOPMENT_TEAM

The 10-character Apple Developer Team ID. Required for all signed builds.

## Linker and Search Paths

### OTHER_LDFLAGS

Additional linker flags. Always use `$(inherited)`.

Common values:
- `-ObjC` — load all Objective-C categories from static libraries (required by many SDKs)
- `-lz` — link zlib
- `-framework CoreML` — explicitly link a framework
- `-all_load` — load all members from all static libraries

### HEADER_SEARCH_PATHS

Paths to search for C/ObjC header files. Use `$(inherited)` and quote paths with spaces.

### FRAMEWORK_SEARCH_PATHS

Paths to search for frameworks not in the standard SDK locations.

### LIBRARY_SEARCH_PATHS

Paths to search for static and dynamic libraries (`.a`, `.dylib`).

### LD_RUNPATH_SEARCH_PATHS

Runtime search paths for dynamic libraries. Defaults typically include:
- `@executable_path/Frameworks` (iOS apps)
- `@loader_path/Frameworks` (frameworks)
- `@executable_path/../Frameworks` (macOS apps)

## Optimization and Debug

### SWIFT_OPTIMIZATION_LEVEL

| Value | Configuration | Meaning |
|-------|--------------|---------|
| `-Onone` | Debug | No optimization — fastest compilation, full debug info |
| `-O` | Release | Speed optimization |
| `-Osize` | Release (alt) | Size optimization — smaller binary |
| `-Ounchecked` | (rare) | Removes runtime safety checks — dangerous |

### GCC_OPTIMIZATION_LEVEL

Controls optimization for C/ObjC/C++ code. Values: `0` (none), `1`, `2`, `3`, `s` (size), `fast`.

### DEBUG_INFORMATION_FORMAT

| Value | Configuration | Meaning |
|-------|--------------|---------|
| `dwarf` | Debug | DWARF in object files — no dSYM bundle |
| `dwarf-with-dsym` | Release | Generates a `.dSYM` bundle for symbolication |

### SWIFT_COMPILATION_MODE

| Value | Meaning |
|-------|---------|
| `incremental` | Compile changed files only (Debug default) |
| `wholemodule` | Compile all files at once for better optimization (Release default) |

### ENABLE_TESTABILITY

Set to `YES` in Debug to allow `@testable import`. Must be `NO` in Release.

## Build Configuration Patterns

### Recommended Debug Settings

```
SWIFT_OPTIMIZATION_LEVEL = -Onone
SWIFT_COMPILATION_MODE = incremental
DEBUG_INFORMATION_FORMAT = dwarf
ENABLE_TESTABILITY = YES
GCC_PREPROCESSOR_DEFINITIONS = DEBUG=1 $(inherited)
SWIFT_ACTIVE_COMPILATION_CONDITIONS = DEBUG $(inherited)
ONLY_ACTIVE_ARCH = YES
ENABLE_PREVIEWS = YES
```

### Recommended Release Settings

```
SWIFT_OPTIMIZATION_LEVEL = -O
SWIFT_COMPILATION_MODE = wholemodule
DEBUG_INFORMATION_FORMAT = dwarf-with-dsym
ENABLE_TESTABILITY = NO
SWIFT_ACTIVE_COMPILATION_CONDITIONS = $(inherited)
ONLY_ACTIVE_ARCH = NO
VALIDATE_PRODUCT = YES
STRIP_INSTALLED_PRODUCT = YES
COPY_PHASE_STRIP = YES
```

## xcconfig File Syntax

xcconfig files provide a text-based, version-control-friendly way to manage build settings.

### Basic Syntax

```xcconfig
// Comments use double slashes
PRODUCT_BUNDLE_IDENTIFIER = com.company.appname
SWIFT_VERSION = 6.0

// Inherit from lower levels and append
OTHER_LDFLAGS = $(inherited) -ObjC
OTHER_SWIFT_FLAGS = $(inherited) -D STAGING

// Conditional settings based on configuration
SWIFT_OPTIMIZATION_LEVEL[config=Debug] = -Onone
SWIFT_OPTIMIZATION_LEVEL[config=Release] = -O

// Conditional settings based on SDK
IPHONEOS_DEPLOYMENT_TARGET[sdk=iphoneos*] = 17.0
IPHONEOS_DEPLOYMENT_TARGET[sdk=iphonesimulator*] = 17.0

// Conditional settings based on architecture
EXCLUDED_ARCHS[sdk=iphonesimulator*] = arm64
```

### Including Other xcconfig Files

```xcconfig
#include "Shared.xcconfig"
#include? "Local.xcconfig"  // Optional include — no error if missing
```

### Variable Substitution

```xcconfig
APP_NAME = MyApp
PRODUCT_BUNDLE_IDENTIFIER = com.company.$(APP_NAME:lower)
INFOPLIST_KEY_CFBundleDisplayName = $(APP_NAME)
```

### Assigning xcconfig Files

In Xcode, select the project in the navigator, go to the Info tab, and under Configurations, assign xcconfig files to each configuration at the project and target level. CocoaPods generates its own xcconfig files — when using CocoaPods, `#include` the Pods xcconfig in your custom xcconfig files.

## Common Misconfiguration Issues

### Missing $(inherited)

**Symptom**: Linker errors, missing frameworks, pods not linking.
**Cause**: Setting `OTHER_LDFLAGS` or `FRAMEWORK_SEARCH_PATHS` at the target level without `$(inherited)` overwrites values set by CocoaPods or SPM.
**Fix**: Always prefix custom values with `$(inherited)`.

### ONLY_ACTIVE_ARCH in Release

**Symptom**: App crashes on certain devices or App Store rejection.
**Cause**: `ONLY_ACTIVE_ARCH = YES` in Release builds only the architecture of the build machine.
**Fix**: Set `ONLY_ACTIVE_ARCH = NO` for Release configurations.

### Missing -ObjC Linker Flag

**Symptom**: `unrecognized selector sent to instance` at runtime for category methods.
**Cause**: Objective-C categories in static libraries are not loaded without `-ObjC`.
**Fix**: Add `-ObjC` to `OTHER_LDFLAGS`.

### Mismatched PRODUCT_BUNDLE_IDENTIFIER

**Symptom**: Code signing fails, provisioning profile mismatch.
**Cause**: Bundle identifier in build settings does not match the App ID in the Developer portal or the provisioning profile.
**Fix**: Ensure consistency across Xcode build settings, the Developer portal, and any xcconfig overrides.

### SWIFT_VERSION Not Set

**Symptom**: Build error "SWIFT_VERSION must be set to a supported value".
**Cause**: New targets or migrated projects may not have `SWIFT_VERSION` set.
**Fix**: Set `SWIFT_VERSION` at the project level (e.g., `5.0` or `6.0`).

### Incorrect LD_RUNPATH_SEARCH_PATHS

**Symptom**: `dyld: Library not loaded` crash at launch.
**Cause**: Runtime cannot find embedded frameworks because the rpath is wrong.
**Fix**: Ensure `LD_RUNPATH_SEARCH_PATHS` includes `@executable_path/Frameworks` for iOS apps or `@executable_path/../Frameworks` for macOS apps.

### ENABLE_TESTABILITY in Release

**Symptom**: Cannot use `@testable import` in test targets.
**Cause**: `ENABLE_TESTABILITY = NO` in the configuration used for testing.
**Fix**: Set `ENABLE_TESTABILITY = YES` in the Debug configuration and ensure test schemes use Debug.

### EXCLUDED_ARCHS Conflicts

**Symptom**: Build failures when targeting the simulator on Apple Silicon Macs.
**Cause**: Some older dependencies do not include `arm64` simulator slices.
**Fix**: Add `EXCLUDED_ARCHS[sdk=iphonesimulator*] = arm64` as a temporary workaround, or update the dependency to include arm64 simulator support.

### Missing DEVELOPMENT_TEAM

**Symptom**: "Signing requires a development team" error.
**Cause**: `DEVELOPMENT_TEAM` is not set, common on CI machines.
**Fix**: Set `DEVELOPMENT_TEAM` in build settings or pass it via xcodebuild: `xcodebuild DEVELOPMENT_TEAM=XXXXXXXXXX`.
