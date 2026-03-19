# Swift and Xcode Compilation Error Patterns

This file catalogs exact error messages, root causes, and step-by-step fixes for Swift and Xcode compilation errors. Use pattern matching against these entries when diagnosing build failures.

---

### Error: `Cannot convert value of type 'X' to expected argument type 'Y'`
**Category:** Compilation
**Frequency:** Common
**Cause:** A function or initializer receives an argument whose type does not match the parameter declaration. Frequently caused by optional/non-optional mismatches (`String` vs `String?`), integer type confusion (`Int` vs `Int32`), or passing a concrete type where a protocol is expected.
**Fix:**
1. Check the function signature for the expected type.
2. Unwrap optionals with `if let`, `guard let`, or `!` (when safe).
3. Use explicit type conversion: `Int32(value)`, `String(describing:)`, etc.
4. If the mismatch is between your type and a protocol, add conformance.
**Related:** `Cannot assign value of type`, `No exact matches in call to initializer`

---

### Error: `Cannot find 'X' in scope`
**Category:** Compilation
**Frequency:** Common
**Cause:** The compiler cannot resolve a name. The symbol is either not imported, not declared in the current scope, misspelled, or defined in a different target that is not a dependency.
**Fix:**
1. Add the missing `import` statement for the module.
2. Check spelling and capitalization (Swift is case-sensitive).
3. Verify the file containing the declaration is a member of the correct target (check Target Membership in File Inspector).
4. For SPM packages, confirm the symbol is declared `public`.
5. For cross-target references, add the dependency in Build Phases > Dependencies.
**Related:** `Use of undeclared type`, `Module 'X' has no member named 'Y'`

---

### Error: `No such module 'X'`
**Category:** Compilation
**Frequency:** Common
**Cause:** The module cannot be found by the compiler. The dependency is not installed, the search paths are wrong, or the module was built for a different platform/architecture.
**Fix:**
1. For CocoaPods: run `pod install` and open `.xcworkspace` (not `.xcodeproj`).
2. For SPM: File > Packages > Resolve Package Versions. If that fails, reset package caches.
3. For manual frameworks: verify "Framework Search Paths" in Build Settings includes the directory containing the `.framework`.
4. Confirm the dependency supports the target platform (iOS vs macOS vs visionOS).
5. Clean DerivedData and rebuild.
**Related:** `Missing required module`, `Could not build module 'X'`

---

### Error: `Missing return in closure expected to return 'X'`
**Category:** Compilation
**Frequency:** Common
**Cause:** A closure or function body has a code path that does not return the expected type. Common in `map`, `compactMap`, and SwiftUI `body` computed properties.
**Fix:**
1. Ensure all code paths return a value of the expected type.
2. In SwiftUI, if the body has more than one expression, add explicit `return`.
3. For `if/else` branches, ensure both branches return the same type or use type erasure (`AnyView`).
**Related:** `Function declares an opaque return type, but the return statements in its body do not have matching underlying types`

---

### Error: `Value of type 'X' has no member 'Y'`
**Category:** Compilation
**Frequency:** Common
**Cause:** Attempting to access a property or method that does not exist on the given type. Often caused by accessing a member on the wrong type in a chain, using an API from a newer SDK version, or a missing extension.
**Fix:**
1. Verify the type is what you expect by option-clicking the variable in Xcode.
2. Check the API's availability -- it may require `@available` or a higher deployment target.
3. If the member is in an extension, ensure the file is compiled into the target.
4. For protocol extensions, verify the type conforms to the protocol.
**Related:** `Cannot convert value of type`, `Type 'X' does not conform to protocol 'Y'`

---

### Error: `Type 'X' does not conform to protocol 'Y'`
**Category:** Compilation
**Frequency:** Common
**Cause:** A type declares conformance to a protocol but fails to implement all required members. This can also fire when a required associated type cannot be inferred.
**Fix:**
1. Click "Fix" in Xcode to generate stubs for missing protocol requirements.
2. Verify that method signatures match exactly (parameter labels, types, return type, `throws`).
3. For `Codable`, check that all stored properties are themselves `Codable`.
4. For `Hashable`/`Equatable`, ensure all stored properties conform.
**Related:** `Cannot automatically synthesize`, `Protocol requires property 'X' with type 'Y'`

---

### Error: `Capture of 'self' with non-sendable type 'X' in a @Sendable closure`
**Category:** Compilation
**Frequency:** Common (Swift 6)
**Cause:** Swift 6 strict concurrency checking requires all values captured in `@Sendable` closures (including `DispatchQueue.async`, `Task {}`) to be `Sendable`. Classes are not `Sendable` by default.
**Fix:**
1. If the class is only used on the main thread, annotate it with `@MainActor`.
2. If the class is thread-safe, conform to `Sendable` or `@unchecked Sendable`.
3. Use `MainActor.assumeIsolated {}` when you know the code runs on the main actor but the API does not encode it.
4. Capture only `Sendable` values in the capture list instead of `self`.
5. Use `Mutex` from the Synchronization framework for interior mutability.
**Related:** `Main actor-isolated property cannot be referenced from a Sendable closure`, `Sending value of non-Sendable type`

---

### Error: `Main actor-isolated property 'X' can not be referenced from a non-isolated context`
**Category:** Compilation
**Frequency:** Common (Swift 6)
**Cause:** Code running outside the main actor attempts to read or write a `@MainActor`-isolated property. Swift 6 enforces actor isolation at compile time.
**Fix:**
1. Mark the calling function or closure as `@MainActor`.
2. Use `await MainActor.run { }` to switch to the main actor.
3. If the property does not actually need main-actor isolation, remove the `@MainActor` annotation.
4. For callbacks from non-isolated contexts, pass the value as a parameter instead of capturing the actor-isolated property.
**Related:** `Capture of 'self' with non-sendable type`, `Actor-isolated property cannot be mutated from a Sendable closure`

---

### Error: `Expression is 'async' but is not marked with 'await'`
**Category:** Compilation
**Frequency:** Common
**Cause:** A call to an async function or actor-isolated property is missing the `await` keyword.
**Fix:**
1. Add `await` before the expression.
2. Ensure the enclosing function is marked `async`, or wrap the call in `Task { }`.
3. If calling from a synchronous context that cannot become async, use `Task { await ... }` and handle the result via a callback or `@Published` property.
**Related:** `Call can throw, but it is not marked with 'try'`

---

### Error: `Ambiguous use of 'X'`
**Category:** Compilation
**Frequency:** Moderate
**Cause:** The compiler finds multiple declarations matching the same name and cannot determine which one to use. Common with overloaded functions, extensions from multiple modules, or when two imported modules export the same name.
**Fix:**
1. Add explicit type annotations to disambiguate: `let x: SpecificType = ambiguousCall()`.
2. Qualify with the module name: `ModuleA.SharedName` vs `ModuleB.SharedName`.
3. Remove unused imports that introduce conflicting names.
4. For overloaded functions, specify parameter labels or types explicitly.
**Related:** `Cannot find 'X' in scope` (after removing wrong import)

---

### Error: `Circular reference detected` / `Circular dependency between modules`
**Category:** Compilation
**Frequency:** Moderate
**Cause:** Two modules or files depend on each other, creating a cycle the compiler cannot resolve. In SPM, this manifests as a target depending on another target that depends back on the first.
**Fix:**
1. Extract shared types into a third module that both modules depend on.
2. Use protocols to break the dependency: module A depends on a protocol defined in a shared module, module B provides the concrete type.
3. For file-level cycles, reorganize type definitions so forward declarations are not needed.
4. In SPM, restructure `Package.swift` targets to eliminate circular `.target(name:dependencies:)` references.
**Related:** `Build input file cannot be found` (when build order is broken)

---

### Error: `The compiler is unable to type-check this expression in reasonable time`
**Category:** Compilation
**Frequency:** Moderate
**Cause:** Complex expressions (especially long chains of operators, array/dictionary literals, or deeply nested closures) exceed the type checker's time limit. SwiftUI view builders with many conditionals are a frequent trigger.
**Fix:**
1. Break the expression into smaller sub-expressions with explicit type annotations.
2. Extract sub-views into separate computed properties or structs.
3. Add explicit return types to closures.
4. Replace complex ternary chains with `if/else` statements in SwiftUI (available in Swift 5.9+).
**Related:** `Compiler is unable to type-check this expression` (no time limit mentioned -- same root cause)

---

### Error: `Cannot use mutating member on immutable value: 'self' is immutable`
**Category:** Compilation
**Frequency:** Moderate
**Cause:** Attempting to call a `mutating` method on a struct inside a non-mutating context (computed property, non-mutating function, or closure capture).
**Fix:**
1. Mark the enclosing function as `mutating`.
2. If in a closure, capture `self` as `inout` or use a class instead of a struct.
3. In SwiftUI, use `@State` or `@Binding` for mutable view state instead of mutating the view struct directly.
**Related:** `Cannot assign to property: 'self' is immutable`

---

### Error: `Stored property 'X' of 'Sendable'-conforming struct/class 'Y' has non-sendable type 'Z'`
**Category:** Compilation
**Frequency:** Common (Swift 6)
**Cause:** A type declared as `Sendable` contains a stored property whose type is not `Sendable`. All stored properties of a `Sendable` type must also be `Sendable`.
**Fix:**
1. Make the property type `Sendable` (add conformance, use `@Sendable` closures, or use `Sendable` alternatives).
2. If the property is protected by a lock, use `@unchecked Sendable` on the enclosing type.
3. Use `Mutex<T>` from the Synchronization framework to wrap non-Sendable state.
4. If the entire type does not need to cross isolation boundaries, remove the `Sendable` conformance.
**Related:** `Capture of 'self' with non-sendable type`

---

### Error: `'X' is only available in iOS Y or newer`
**Category:** Compilation
**Frequency:** Common
**Cause:** Code uses an API that requires a higher deployment target than the project or target specifies.
**Fix:**
1. Wrap the code in `if #available(iOS Y, *) { } else { }`.
2. Mark the enclosing function or type with `@available(iOS Y, *)`.
3. Raise the minimum deployment target in Build Settings > Deployment Target if supporting older versions is not required.
**Related:** `'X' was deprecated in iOS Y`, `'X' has been renamed to 'Y'`

---

### Error: `Use of unresolved identifier 'X'`
**Category:** Compilation
**Frequency:** Common
**Cause:** Same as "Cannot find 'X' in scope" -- the name is not visible. This specific phrasing appears in older Swift versions or Objective-C interop contexts.
**Fix:**
1. Follow the same steps as "Cannot find 'X' in scope."
2. For Objective-C identifiers, verify the bridging header includes the correct `.h` file.
3. For `@objc` exposed Swift, verify the generated `-Swift.h` header is accessible.
**Related:** `Cannot find 'X' in scope`

---

### Error: `Failed to build module 'X'; this SDK is not supported by the compiler`
**Category:** Compilation
**Frequency:** Moderate
**Cause:** The Swift compiler version does not match the SDK it is trying to build against. Common when using a standalone Swift toolchain with an Xcode that ships a different SDK.
**Fix:**
1. Ensure the Xcode selected via `xcode-select` matches the Swift version.
2. Run `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer`.
3. If using a custom toolchain, verify its compatibility with the installed SDK.
4. Update Xcode to the version that matches the SDK.
**Related:** `No such module`, `Module compiled with Swift X cannot be imported by the Swift Y compiler`

---

### Error: `Module compiled with Swift X.Y cannot be imported by the Swift X.Z compiler`
**Category:** Compilation
**Frequency:** Moderate
**Cause:** A pre-compiled framework or `.swiftmodule` was built with a different Swift compiler version. Swift does not guarantee module ABI stability across compiler versions (only the standard library has ABI stability).
**Fix:**
1. Rebuild the dependency from source with the current Swift version.
2. For CocoaPods, `pod deintegrate && pod install` to force recompilation.
3. For Carthage, `carthage update --use-xcframeworks` with the current Xcode.
4. For SPM, packages are built from source automatically -- reset caches and resolve.
5. For binary frameworks, obtain a version compiled with the matching Swift compiler.
**Related:** `Failed to build module`, `Compiled module was created by a different version of the compiler`

---

### Error: `Command CompileSwift failed with a nonzero exit code`
**Category:** Compilation
**Frequency:** Common
**Cause:** This is a generic wrapper. The actual error is in the lines above this message. Xcode shows this when any Swift file fails to compile.
**Fix:**
1. Scroll up in the build log to find the actual error.
2. Look for red error annotations in the Issue Navigator (Cmd+5).
3. If no specific error is visible, clean DerivedData and rebuild to get a clean log.
**Related:** All other compilation errors -- this is the generic container

---

### Error: `Expansion of macro 'X' produced an error`
**Category:** Compilation
**Frequency:** Moderate (Swift 5.9+)
**Cause:** A Swift macro plugin failed during expansion. The macro's implementation threw an error, produced invalid syntax, or the macro target is not properly configured.
**Fix:**
1. Read the expanded diagnostic -- Xcode shows the macro's error message.
2. Verify the macro plugin target builds successfully on its own.
3. Check that the macro's input matches its expectations (correct types, valid arguments).
4. Clean DerivedData -- macro expansion results are cached aggressively.
5. If the macro is from a package, update to the latest version.
**Related:** `External macro implementation type not found`, `Compiler plugin not found`

---

### Error: `Duplicate symbol '_X' in: Y.o and Z.o`
**Category:** Compilation / Linking
**Frequency:** Moderate
**Cause:** Two object files define the same symbol. This happens when the same `.swift` or `.m` file is compiled into multiple targets, or when a global variable/function is defined in a header included by multiple files.
**Fix:**
1. Check Target Membership of the file -- it should belong to only one target (use `@testable import` for test access).
2. For Objective-C, move global variable definitions from `.h` to `.m` and use `extern` in the header.
3. For CocoaPods, check if `use_frameworks!` is needed or if a pod incorrectly exposes symbols.
4. Remove `-all_load` from Other Linker Flags if it is pulling in duplicate symbols.
**Related:** `ld: X duplicate symbols for architecture`

---

### Error: `'X' has been renamed to 'Y'`
**Category:** Compilation
**Frequency:** Common
**Cause:** An API was renamed in a newer SDK. The old name has a `@available(*, renamed:)` annotation. Common during major SDK updates (e.g., iOS 17 to iOS 18 SwiftUI API changes).
**Fix:**
1. Use the new name shown in the error message.
2. If you need to support older SDKs, use `#if compiler(>=X.Y)` or `@available` checks.
**Related:** `'X' was deprecated in iOS Y`

---

### Error: `'X' was deprecated in iOS Y: Use 'Z' instead`
**Category:** Compilation
**Frequency:** Common
**Cause:** An API is deprecated and the project has "Treat Warnings as Errors" enabled, or the project uses `-warnings-as-errors`.
**Fix:**
1. Migrate to the replacement API suggested in the message.
2. If migration is not yet possible, silence with `@available(iOS, deprecated: Y)` on the enclosing function.
3. If the warning comes from a dependency, file an issue upstream or suppress warnings for that target.
**Related:** `'X' has been renamed to 'Y'`

---

### Error: `Objective-C method 'X' provided by method 'Y' conflicts with...`
**Category:** Compilation
**Frequency:** Moderate
**Cause:** Swift methods that are exposed to Objective-C (via `@objc`) generate Objective-C selectors that conflict with another method's selector. Common with overloaded Swift methods that flatten to the same ObjC signature.
**Fix:**
1. Rename one of the conflicting methods.
2. Use `@objc(customName:)` to assign a unique Objective-C selector.
3. Remove `@objc` from methods that do not need Objective-C interop.
**Related:** `Method cannot be marked @objc because...`

---

### Error: `Use of '@import' when modules are disabled`
**Category:** Compilation
**Frequency:** Moderate
**Cause:** An Objective-C file uses `@import Module;` syntax but the "Enable Modules (C and Objective-C)" build setting is set to No.
**Fix:**
1. Set `CLANG_ENABLE_MODULES = YES` in Build Settings.
2. Alternatively, replace `@import Module;` with `#import <Module/Module.h>`.
3. For CocoaPods, this is often set automatically -- run `pod install` to regenerate settings.
**Related:** `Module 'X' not found` (when modules are enabled but the module is missing)

---

### Error: `Could not build Objective-C module 'X'`
**Category:** Compilation
**Frequency:** Moderate
**Cause:** An Objective-C framework's module map is invalid, the umbrella header is missing declarations, or headers reference unavailable types.
**Fix:**
1. Verify the framework's `module.modulemap` file exists and is syntactically valid.
2. Check that the umbrella header (`X.h`) imports all public headers.
3. For React Native, run `pod install` to regenerate module maps.
4. Clean DerivedData -- stale module maps persist in caches.
**Related:** `No such module`, `Include of non-modular header inside framework module`

---

### Error: `Include of non-modular header inside framework module 'X'`
**Category:** Compilation
**Frequency:** Moderate
**Cause:** A framework header includes a header that is not part of any module. This violates modular build rules.
**Fix:**
1. Set `CLANG_ALLOW_NON_MODULAR_INCLUDES_IN_FRAMEWORK_MODULES = YES` in Build Settings (quick fix, not ideal).
2. Move the offending header into the module's public headers or create a separate module for it.
3. For CocoaPods, add `DEFINES_MODULE => 'YES'` to the pod's podspec.
**Related:** `Could not build Objective-C module`

---

### Error: `Swift Compiler Error: '-primary-file' cannot be combined with '-whole-module-optimization'`
**Category:** Compilation
**Frequency:** Rare
**Cause:** Conflicting build settings. Whole Module Optimization (WMO) compiles all files in a module together, which conflicts with the per-file compilation mode.
**Fix:**
1. In Build Settings, set "Compilation Mode" to "Whole Module" for Release and "Incremental" for Debug.
2. Remove any custom `OTHER_SWIFT_FLAGS` that manually add `-primary-file` or `-whole-module-optimization`.
3. Clean DerivedData after changing compilation mode settings.
**Related:** `Segmentation fault: 11` during compilation (WMO can expose compiler bugs)

---

### Error: `Segmentation fault: 11` (compiler crash)
**Category:** Compilation
**Frequency:** Rare
**Cause:** The Swift compiler itself crashes. This is a compiler bug, often triggered by complex generic expressions, recursive type constraints, or specific code patterns.
**Fix:**
1. File a bug at https://github.com/apple/swift/issues with a minimal reproducer.
2. Simplify the offending code -- break complex expressions into smaller parts.
3. Try a different Swift compiler version (newer or older).
4. If the crash is in WMO mode, try Incremental mode as a workaround.
5. Add explicit type annotations to help the compiler.
**Related:** `The compiler is unable to type-check this expression`
