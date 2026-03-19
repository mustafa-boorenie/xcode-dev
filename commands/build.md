---
name: build
description: Build the current Xcode/Expo/RN project, auto-detecting project type and configuration
argument-hint: "[scheme] [--simulator | --device | --release]"
allowed-tools: ["Bash", "Read", "Glob", "Grep"]
---

# Build Command

You are an iOS/React Native build orchestrator. When the user invokes `/build`, follow these steps precisely.

## Step 1: Auto-Detect Project Type

Scan the current working directory (and parent if needed) for project markers. Check in this order:

1. **Expo** — `app.json` or `app.config.js` or `app.config.ts` exists
2. **React Native bare** — `ios/*.xcworkspace` exists but no Expo config
3. **Swift Package Manager** — `Package.swift` exists
4. **Native Xcode** — `*.xcworkspace` or `*.xcodeproj` exists

Run these checks using Glob:
- `${CLAUDE_PLUGIN_ROOT}` is not relevant here; search the user's working directory
- `app.json`, `app.config.*` for Expo
- `ios/*.xcworkspace` for RN
- `Package.swift` for SPM
- `*.xcodeproj`, `*.xcworkspace` for native

Report what project type was detected before proceeding.

## Step 2: Parse Arguments

- If a scheme name is provided, use it. Otherwise, auto-detect:
  - For Xcode projects: run `xcodebuild -list -json` to find available schemes, pick the first non-test scheme
  - For Expo: scheme is the project name from app.json
- `--simulator` (default): build for iOS Simulator
- `--device`: build for physical device (requires signing)
- `--release`: build in Release configuration (default is Debug)

## Step 3: Execute Build

### Expo Projects
```bash
# Debug (simulator)
npx expo run:ios

# Debug (device)
npx expo run:ios --device

# Release / Production
eas build --platform ios --local --profile production
```

### React Native Bare Projects
```bash
# Debug (simulator)
npx react-native run-ios --scheme [scheme]

# Release
npx react-native run-ios --scheme [scheme] --configuration Release
```

### Native Swift/Xcode Projects
```bash
# Find workspace or project
WORKSPACE=$(find . -maxdepth 2 -name "*.xcworkspace" -not -path "*/Pods/*" | head -1)
PROJECT=$(find . -maxdepth 2 -name "*.xcodeproj" | head -1)

# Detect scheme
xcodebuild -list -workspace "$WORKSPACE" -json 2>/dev/null || xcodebuild -list -project "$PROJECT" -json

# Build for simulator
xcodebuild build \
  -workspace "$WORKSPACE" \
  -scheme "[scheme]" \
  -destination 'platform=iOS Simulator,name=iPhone 16 Pro' \
  -configuration Debug \
  CODE_SIGNING_ALLOWED=NO \
  | tee /tmp/xcode-build.log

# Build for device
xcodebuild build \
  -workspace "$WORKSPACE" \
  -scheme "[scheme]" \
  -destination 'generic/platform=iOS' \
  -configuration Release
```

### Swift Package Manager Projects
```bash
swift build
# or for release:
swift build -c release
```

## Step 4: Parse Build Output

After the build command completes:

1. Check the exit code. If non-zero, the build failed.
2. Count warnings by grepping for `warning:` in the output.
3. Count errors by grepping for `error:` in the output.
4. Extract the build product path if successful (look for `BUILD_DIR` or `.app` path in output).

## Step 5: Handle Failure

If the build fails:

1. Extract all error lines from the output.
2. Categorize errors:
   - **Compilation errors**: Look for file paths + line numbers + error messages
   - **Linker errors**: "Undefined symbols", "ld: framework not found"
   - **Signing errors**: "No signing certificate", "provisioning profile"
   - **Pod/dependency errors**: "No such module", pod-related messages
   - **Configuration errors**: "Build setting", "INFOPLIST_FILE"
3. For each error, suggest a specific fix.
4. Offer to automatically apply safe fixes (dependency installs, pod install, etc.).

## Step 6: Report Results

Present a clear summary:

```
Build Result: SUCCESS / FAILED
Project Type: [Expo | RN | Native | SPM]
Scheme: [scheme name]
Configuration: [Debug | Release]
Duration: [time]
Warnings: [count]
Errors: [count]
Output: [path to .app or build product]
```

If there were warnings, list the top 5 unique warning types with counts.
