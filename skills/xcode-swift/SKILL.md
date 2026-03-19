---
name: xcode-swift
description: >
  This skill should be used when the user asks about Xcode project configuration, Swift compilation,
  SwiftUI development, or Apple platform build tooling. Covers xcodeproj/xcworkspace structure,
  build settings and xcconfig files, Swift 6 concurrency migration, SwiftUI previews and navigation,
  AppDelegate and storyboard patterns, xcodebuild CLI usage, simulator management, SPM and CocoaPods
  dependency resolution, and multi-platform targets (iOS, macOS, watchOS, tvOS, visionOS). Relevant
  when the user says "fix my Xcode build error", "set up SwiftUI previews", "configure build settings",
  "migrate to Swift concurrency", or "add an SPM dependency".
version: 1.0.0
---

# Xcode & Swift Development Skill

Use Xcode 16+ or Xcode 26+ for all modern Apple platform development with Swift 5.9+/6.0+ and SwiftUI. This plugin bundles **XcodeBuildMCP** for building, testing, debugging, simulator management, and LLDB integration — use those tools directly for any Xcode operation.

For build setting misconfigurations, see `references/build-settings.md`. For xcodebuild CLI usage and CI patterns, see `references/xcodebuild-commands.md`.

## Xcode Project Structure

Understand the two primary project container formats and how they organize build logic.

### xcodeproj vs xcworkspace

An `.xcodeproj` is a single-project container holding targets, build configurations, and file references. An `.xcworkspace` is a multi-project container that aggregates multiple `.xcodeproj` files and SPM/CocoaPods dependencies into a unified build graph. When a workspace exists, always open and build via the workspace — never the standalone project — to ensure dependency resolution is correct.

### Schemes and Targets

A **target** defines a single product (app, framework, extension, test bundle). Each target has its own build settings, source files, and dependencies. A **scheme** defines which targets to build, the build configuration to use, and actions (Build, Run, Test, Profile, Analyze, Archive). Shared schemes live in `xcshareddata/` and should be committed to version control. User schemes in `xcuserdata/` must not be committed.

### Build Configurations

Every project ships with **Debug** and **Release** configurations. Debug enables `SWIFT_OPTIMIZATION_LEVEL = -Onone`, `DEBUG_INFORMATION_FORMAT = dwarf`, and the `DEBUG` compilation condition. Release uses `-O` or `-Osize`, `dwarf-with-dsym`, and strips debug symbols. Create custom configurations (e.g., Staging) by duplicating Debug or Release and overriding specific settings.

### Build Settings Hierarchy

Settings resolve in this priority order (highest wins):

1. **Target-level** build settings
2. **xcconfig file** assigned to the target
3. **Project-level** build settings
4. **xcconfig file** assigned to the project
5. **Xcode defaults**

Use `$(inherited)` in xcconfig files and target settings to inherit values from lower levels rather than replacing them. This is critical for flags like `OTHER_LDFLAGS` and `OTHER_SWIFT_FLAGS` where frameworks append their own values.

See [references/build-settings.md](references/build-settings.md) for a comprehensive build settings reference.

## Swift Compilation

### Module System

Swift compiles each target into a **module**. The module name defaults to `PRODUCT_MODULE_NAME` (which defaults to `TARGET_NAME`). Import modules with `import ModuleName`. When mixing Swift and Objective-C within the same target, Xcode generates a bridging header (`TargetName-Bridging-Header.h`) for ObjC-to-Swift and a generated header (`TargetName-Swift.h`) for Swift-to-ObjC. Set `SWIFT_OBJC_BRIDGING_HEADER` to the bridging header path. For framework targets, use `DEFINES_MODULE = YES` and a module map instead.

### Swift Version and Language Mode

Set `SWIFT_VERSION` to `5.0`, `6.0`, or the appropriate version. Swift 6 enables strict concurrency checking by default. For incremental migration, set `SWIFT_STRICT_CONCURRENCY` to `minimal`, `targeted`, or `complete` while remaining on Swift 5 language mode. Use `SWIFT_UPCOMING_FEATURE_FLAGS` to opt into specific Swift evolution proposals before they become default (e.g., `ExistentialAny`, `BareSlashRegexLiterals`, `InferSendableFromCaptures`).

### Strict Concurrency

Swift 6 enforces data-race safety at compile time. Key patterns:

- Mark types that cross isolation boundaries as `Sendable` or use `@Sendable` closures.
- Use `actor` for mutable shared state. Use `@MainActor` for UI-bound types.
- Prefer `async/await` over completion handlers. Use `Task {}` to bridge from synchronous to asynchronous code. Use `withCheckedContinuation` or `withCheckedThrowingContinuation` to wrap callback-based APIs.
- Use `@preconcurrency import` to suppress warnings from modules not yet updated for concurrency.
- For global mutable state, use `nonisolated(unsafe)` as a last resort and document why it is safe.

### SPM vs CocoaPods Dependency Resolution

Swift Package Manager resolves dependencies from `Package.swift` (for packages) or Xcode's package dependency list (for app targets). SPM uses semantic versioning with a shared `Package.resolved` lockfile — commit this file for applications, omit it for libraries.

CocoaPods resolves from `Podfile` and generates a `Pods.xcodeproj` inside a workspace. Run `pod install` to regenerate from the lockfile. Run `pod update PodName` to update a specific dependency. Never edit `Pods/` directly.

When mixing SPM and CocoaPods, ensure no dependency appears in both systems. If a pod also offers an SPM package, prefer SPM. For pods without SPM support, keep them in CocoaPods and reference the workspace.

## SwiftUI Development

### Previews

Use the `#Preview` macro (Xcode 15+) for lightweight previews:

```swift
#Preview("Detail View") {
    DetailView(item: .sample)
        .environment(AppState())
}
```

Previews compile a separate module. Avoid heavy initialization (network calls, database setup) in preview code. Use preview-specific mock data and `@Observable` classes with sample state. When previews fail, check the diagnostic report in the canvas — common causes are missing environment objects, force-unwrapped optionals, and compile errors in unrelated files.

### View Lifecycle and State Management

Use modern observation patterns (iOS 17+ / macOS 14+):

- `@Observable` macro on reference-type models replaces `ObservableObject`/`@Published`.
- `@State` owns value types or `@Observable` objects local to a view.
- `@Binding` passes writable access to a child view.
- `@Environment` injects shared dependencies. Register with `.environment(object)`.
- `@Bindable` creates bindings to properties of an `@Observable` object.

For backward compatibility with iOS 16, use `ObservableObject` with `@Published` properties and `@StateObject`/`@ObservedObject`/`@EnvironmentObject`.

### Navigation

Use `NavigationStack` (replaces `NavigationView`) with value-based, type-safe navigation:

```swift
NavigationStack(path: $router.path) {
    ContentView()
        .navigationDestination(for: Route.self) { route in
            destinationView(for: route)
        }
}
```

For tab-based apps, use `TabView` with `Tab` (iOS 18+) or `.tabItem` (earlier). For modal presentation, use `.sheet`, `.fullScreenCover`, or `.inspector`.

### SwiftUI + UIKit Interop

Wrap UIKit views with `UIViewRepresentable` (implement `makeUIView`, `updateUIView`, `Coordinator`). Wrap UIKit view controllers with `UIViewControllerRepresentable`. For hosting SwiftUI inside UIKit, use `UIHostingController`. When bridging, manage the coordinator pattern carefully — it handles delegate callbacks and two-way data flow.

## AppDelegate and Storyboard

### UIApplicationDelegate Lifecycle

For apps using `@main` with `App` protocol (SwiftUI lifecycle), inject an AppDelegate via `@UIApplicationDelegateAdaptor(AppDelegate.self) var appDelegate`. The delegate handles push notification registration, deep links, background tasks, and third-party SDK initialization that requires `application(_:didFinishLaunchingWithOptions:)`.

### SceneDelegate

For UIKit-lifecycle apps, `UISceneDelegate` manages window scenes. `scene(_:willConnectTo:options:)` sets up the root view controller. Multi-window support on iPad requires proper scene configuration in `Info.plist` under `UIApplicationSceneManifest`.

### Info.plist Configuration

Critical keys include:

- `UILaunchStoryboardName` — required for all iOS apps, even SwiftUI apps (set to `LaunchScreen`).
- `UIApplicationSceneManifest` — scene configuration for UIKit lifecycle apps.
- `NSCameraUsageDescription`, `NSPhotoLibraryUsageDescription`, etc. — privacy permission strings.
- `ITSAppUsesNonExemptEncryption` — set to `NO` if not using custom encryption.
- `CFBundleURLTypes` — custom URL schemes for deep linking.

### Storyboard vs Programmatic UI

Storyboard-based UI uses Interface Builder with segues and IBOutlet/IBAction connections. Programmatic UI builds view hierarchies in code with Auto Layout constraints or SwiftUI. Modern projects overwhelmingly favor SwiftUI or programmatic UIKit. A `LaunchScreen.storyboard` remains required even for SwiftUI apps — it must be a static storyboard with no custom classes.

## Build System

### xcodebuild CLI

Use `xcodebuild` for command-line builds, testing, and archiving. It respects the same build settings as Xcode.app. Always specify `-workspace` or `-project`, `-scheme`, and `-destination`. Use `-quiet` for cleaner CI output. Use `-resultBundlePath` to capture structured test results.

See [references/xcodebuild-commands.md](references/xcodebuild-commands.md) for a complete command reference.

### Derived Data

Xcode stores intermediate build products in `~/Library/Developer/Xcode/DerivedData/`. Each project gets a hashed subdirectory. To force a fully clean build, delete the project's derived data folder or use `xcodebuild clean`. Override the location with `-derivedDataPath`.

### Build Phases

Build phases execute in order for each target:

1. **Dependencies** — build dependent targets first.
2. **Compile Sources** — compile `.swift`, `.m`, `.mm`, `.c`, `.cpp` files.
3. **Link Binary With Libraries** — link frameworks and libraries.
4. **Copy Bundle Resources** — copy assets, storyboards, xibs, localization files.
5. **Run Script** — custom shell scripts (linting, code generation, asset catalog processing).

Run Script phases should set **Input Files** and **Output Files** for incremental builds. Without these, the script runs on every build. For Xcode 16+, use "Based on dependency analysis" option with file lists.

### Xcode 16+ and 26+ Changes

Xcode 16 introduced explicit modules, improved build parallelism, and the `@Observable` macro in previews. Xcode 26 (announced WWDC 2025) brings Liquid Glass design language, enhanced Swift 6.2 concurrency defaults, and new platform SDKs. Always check release notes for build system behavior changes when upgrading Xcode versions.

## XcodeBuildMCP Integration

This plugin bundles **XcodeBuildMCP**, providing 78+ tools accessible to Claude for direct Xcode operations. Use these tools for:

- **Building** — trigger builds for any scheme/target/configuration without leaving the conversation.
- **Testing** — run unit tests and UI tests, read test results, re-run failures.
- **Debugging** — attach LLDB, set breakpoints, inspect variables, evaluate expressions.
- **Simulator Management** — list, boot, shutdown, install apps, take screenshots, record video.
- **Device Management** — interact with physical devices via `xcrun devicectl`.
- **Code Signing** — inspect provisioning profiles, certificates, and entitlements.
- **Project Inspection** — read build settings, list schemes/targets, inspect Info.plist values.

When the user asks to build, test, run, or debug an Xcode project, prefer using XcodeBuildMCP tools over raw `xcodebuild` commands. The MCP tools handle common edge cases (workspace detection, scheme disambiguation, destination selection) and return structured results.

## Package Management

### Swift Package Manager

`Package.swift` declares products, targets, and dependencies with semantic version requirements. Key operations:

- **Add dependency**: add to `dependencies` array, then add the product to the target's `dependencies`.
- **Resolve**: `swift package resolve` or Xcode resolves automatically on open.
- **Update**: `swift package update` updates within version constraints.
- **Binary targets**: use `binaryTarget(name:url:checksum:)` for precompiled XCFrameworks.
- **Plugins**: build tool plugins (e.g., SwiftLint, SwiftGen) run during compilation.

### CocoaPods

`Podfile` specifies dependencies with version constraints. Key operations:

- `pod install` — install from lockfile (or resolve if no lockfile).
- `pod update PodName` — update a specific pod.
- `pod repo update` — refresh the spec repo.
- `pod deintegrate` — remove CocoaPods from a project.

Set `use_frameworks!` for Swift pods or dynamic frameworks. Use `use_frameworks! :linkage => :static` for static linking (faster launch times).

### Mixing SPM and CocoaPods

When both systems coexist, CocoaPods manages the workspace. SPM packages appear in the project navigator under "Package Dependencies." Ensure no overlapping dependencies. If migrating from CocoaPods to SPM, move one dependency at a time and verify the build after each migration.
