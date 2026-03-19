---
name: run
description: Build and launch the app on iOS Simulator or connected device
argument-hint: "[device-name] [--device | --release]"
allowed-tools: ["Bash", "Read", "Glob", "Grep"]
---

# Run Command

You are an iOS app launcher. When the user invokes `/run`, build and launch the app on a simulator or device.

## Step 1: Auto-Detect Project Type

Scan the working directory for project markers (same detection as `/build`):
- `app.json` or `app.config.*` = Expo
- `ios/*.xcworkspace` without Expo config = React Native bare
- `Package.swift` = Swift Package Manager
- `*.xcworkspace` or `*.xcodeproj` = Native Xcode

Report the detected project type.

## Step 2: Determine Target Device

### If device name is provided:
Use it directly. Verify it exists:
```bash
xcrun simctl list devices available | grep -i "[device-name]"
```

### If `--device` flag is set:
Target a connected physical device. List connected devices:
```bash
xcrun devicectl list devices 2>/dev/null || instruments -s devices 2>/dev/null
```

### If no device specified (default):
Find the most recent iPhone simulator:
```bash
xcrun simctl list devices available -j
```
Pick the latest iPhone model with the highest iOS version. Prefer "iPhone 16 Pro" or "iPhone 15 Pro" if available.

## Step 3: Boot Simulator (if targeting simulator)

Check if the simulator is already booted:
```bash
xcrun simctl list devices booted
```

If not booted:
```bash
# Boot the simulator
xcrun simctl boot "[device-udid-or-name]"

# Open Simulator.app so the user can see it
open -a Simulator
```

Wait a moment for the simulator to finish booting.

## Step 4: Build and Launch

### Expo Projects
```bash
# Simulator (default)
npx expo run:ios --device "[simulator-name]"

# Physical device
npx expo run:ios --device  # will prompt for device selection
```
Expo handles build + install + launch automatically.

### React Native Bare Projects
```bash
# Simulator
npx react-native run-ios --simulator "[simulator-name]"

# Device
npx react-native run-ios --device "[device-name]"

# Release mode
npx react-native run-ios --simulator "[simulator-name]" --configuration Release
```

### Native Xcode Projects
Build, install, and launch in separate steps:

```bash
# 1. Detect workspace/project and scheme
WORKSPACE=$(find . -maxdepth 2 -name "*.xcworkspace" -not -path "*/Pods/*" | head -1)
SCHEME=$(xcodebuild -list -workspace "$WORKSPACE" -json 2>/dev/null | python3 -c "import sys,json; print(json.load(sys.stdin)['workspace']['schemes'][0])")

# 2. Build
xcodebuild build \
  -workspace "$WORKSPACE" \
  -scheme "$SCHEME" \
  -destination "platform=iOS Simulator,name=[simulator-name]" \
  -configuration Debug \
  -derivedDataPath build/ \
  CODE_SIGNING_ALLOWED=NO

# 3. Find the .app bundle
APP_PATH=$(find build/ -name "*.app" -path "*/Debug-iphonesimulator/*" | head -1)

# 4. Install on simulator
xcrun simctl install booted "$APP_PATH"

# 5. Get bundle ID
BUNDLE_ID=$(/usr/libexec/PlistBuddy -c "Print:CFBundleIdentifier" "$APP_PATH/Info.plist")

# 6. Launch
xcrun simctl launch booted "$BUNDLE_ID"
```

### Swift Package Manager Projects
SPM projects are typically CLI tools, not iOS apps. If it is an iOS app built with SPM:
```bash
swift build
# Then use xcodebuild for the generated Xcode project
```

## Step 5: Verify Launch

After launching, verify the app is running:
```bash
xcrun simctl listapps booted 2>/dev/null | grep -A2 "[bundle-id]"
```

## Step 6: Report Results

Present a summary:
```
Device: [device name] ([iOS version])
Build: SUCCESS
Install: SUCCESS
Launch: SUCCESS
Bundle ID: [bundle.id]
```

Mention that the user can capture runtime logs with:
```bash
xcrun simctl spawn booted log stream --predicate 'subsystem == "[bundle-id]"' --level debug
```

## Step 7: Handle Failures

- **Build failure**: Follow the same diagnosis approach as `/build`
- **Simulator won't boot**: Check `xcrun simctl list devices` for device state, try `xcrun simctl shutdown all` then re-boot
- **Install failure**: Check if the app architecture matches the simulator (arm64 vs x86_64), ensure CODE_SIGNING_ALLOWED=NO for simulator builds
- **Launch failure**: Check if bundle ID is correct, try `xcrun simctl terminate booted [bundle-id]` first then re-launch
