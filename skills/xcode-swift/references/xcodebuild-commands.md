# xcodebuild CLI Quick Reference

Complete reference for `xcodebuild`, `xcrun simctl`, and `xcrun devicectl` commands for building, testing, archiving, and managing simulators and devices.

## Project and Workspace Discovery

### List Schemes and Targets

```bash
# List all targets, build configurations, and schemes in a project
xcodebuild -list -project MyApp.xcodeproj

# List all schemes in a workspace
xcodebuild -list -workspace MyApp.xcworkspace
```

### Show Build Settings

```bash
# Show resolved build settings for a scheme
xcodebuild -showBuildSettings -workspace MyApp.xcworkspace -scheme MyApp

# Show a specific setting
xcodebuild -showBuildSettings -workspace MyApp.xcworkspace -scheme MyApp | grep PRODUCT_BUNDLE_IDENTIFIER

# Show build settings for a specific configuration
xcodebuild -showBuildSettings -workspace MyApp.xcworkspace -scheme MyApp -configuration Release
```

### Show SDKs and Destinations

```bash
# List available SDKs
xcodebuild -showsdks

# List available destinations for a scheme
xcodebuild -showdestinations -workspace MyApp.xcworkspace -scheme MyApp
```

## Building

### Basic Build

```bash
# Build a workspace scheme for iOS Simulator
xcodebuild build \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16'

# Build a project target
xcodebuild build \
  -project MyApp.xcodeproj \
  -target MyApp \
  -configuration Debug \
  -destination 'platform=iOS Simulator,name=iPhone 16'
```

### Common Destination Strings

```bash
# iOS Simulator (by name)
-destination 'platform=iOS Simulator,name=iPhone 16'
-destination 'platform=iOS Simulator,name=iPhone 16 Pro Max'
-destination 'platform=iOS Simulator,name=iPad Pro 13-inch (M4)'

# iOS Simulator (by OS version)
-destination 'platform=iOS Simulator,name=iPhone 16,OS=18.0'

# Physical iOS device
-destination 'platform=iOS,name=My iPhone'
-destination 'generic/platform=iOS'

# macOS
-destination 'platform=macOS'
-destination 'platform=macOS,arch=arm64'

# Mac Catalyst
-destination 'platform=macOS,variant=Mac Catalyst'

# watchOS Simulator
-destination 'platform=watchOS Simulator,name=Apple Watch Series 10 (46mm)'

# visionOS Simulator
-destination 'platform=visionOS Simulator,name=Apple Vision Pro'

# Any eligible destination (useful for CI)
-destination 'generic/platform=iOS Simulator'
```

### Build with Overrides

```bash
# Override build settings on the command line
xcodebuild build \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  SWIFT_VERSION=6.0 \
  DEVELOPMENT_TEAM=XXXXXXXXXX \
  CODE_SIGN_IDENTITY="-"

# Build with a custom derived data path
xcodebuild build \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -derivedDataPath ./build/DerivedData
```

### Quiet and Verbose Output

```bash
# Minimal output (recommended for CI)
xcodebuild build -workspace MyApp.xcworkspace -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -quiet

# Pipe through xcbeautify or xcpretty for readable output
xcodebuild build -workspace MyApp.xcworkspace -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  2>&1 | xcbeautify
```

## Testing

### Run Tests

```bash
# Run all tests
xcodebuild test \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16'

# Run tests with a result bundle for structured output
xcodebuild test \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -resultBundlePath ./build/TestResults.xcresult

# Run tests without building (assumes build artifacts exist)
xcodebuild test-without-building \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16'
```

### Run Specific Tests

```bash
# Run a specific test class
xcodebuild test \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -only-testing:MyAppTests/LoginViewModelTests

# Run a specific test method
xcodebuild test \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -only-testing:MyAppTests/LoginViewModelTests/testLoginSuccess

# Skip specific tests
xcodebuild test \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -skip-testing:MyAppUITests
```

### Test Plans

```bash
# Run tests with a specific test plan
xcodebuild test \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -testPlan IntegrationTests

# List available test plans
xcodebuild test \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -enumerate-tests
```

### Parallel and Repeated Testing

```bash
# Run tests on multiple simulators in parallel
xcodebuild test \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -destination 'platform=iOS Simulator,name=iPad Pro 13-inch (M4)' \
  -parallel-testing-enabled YES

# Repeat tests to check for flakiness
xcodebuild test \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -test-iterations 5 \
  -retry-tests-on-failure
```

## Archiving and Exporting

### Create an Archive

```bash
# Archive for distribution
xcodebuild archive \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'generic/platform=iOS' \
  -archivePath ./build/MyApp.xcarchive \
  -allowProvisioningUpdates
```

### Export from Archive

```bash
# Export an IPA from an archive
xcodebuild -exportArchive \
  -archivePath ./build/MyApp.xcarchive \
  -exportPath ./build/Export \
  -exportOptionsPlist ExportOptions.plist \
  -allowProvisioningUpdates
```

### ExportOptions.plist Examples

**App Store distribution:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>method</key>
    <string>app-store-connect</string>
    <key>destination</key>
    <string>upload</string>
    <key>signingStyle</key>
    <string>automatic</string>
    <key>teamID</key>
    <string>XXXXXXXXXX</string>
</dict>
</plist>
```

**Ad Hoc distribution:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>method</key>
    <string>ad-hoc</string>
    <key>signingStyle</key>
    <string>automatic</string>
    <key>teamID</key>
    <string>XXXXXXXXXX</string>
    <key>thinning</key>
    <string>&lt;none&gt;</string>
</dict>
</plist>
```

## Clean Builds

```bash
# Clean build artifacts
xcodebuild clean \
  -workspace MyApp.xcworkspace \
  -scheme MyApp

# Clean and build in one step
xcodebuild clean build \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16'

# Nuclear option: delete derived data entirely
rm -rf ~/Library/Developer/Xcode/DerivedData/MyApp-*

# Delete ALL derived data (use with caution)
rm -rf ~/Library/Developer/Xcode/DerivedData/
```

## Simulator Management (xcrun simctl)

### List and Query

```bash
# List all simulators (booted, shutdown, available)
xcrun simctl list devices

# List only available devices
xcrun simctl list devices available

# List in JSON format (useful for parsing)
xcrun simctl list devices available -j

# List device types
xcrun simctl list devicetypes

# List runtimes
xcrun simctl list runtimes
```

### Lifecycle

```bash
# Boot a simulator
xcrun simctl boot "iPhone 16"

# Boot by UDID (more reliable in CI)
xcrun simctl boot 12345678-ABCD-EFGH-IJKL-123456789012

# Shutdown a simulator
xcrun simctl shutdown "iPhone 16"

# Shutdown all running simulators
xcrun simctl shutdown all

# Erase a simulator (reset to factory state)
xcrun simctl erase "iPhone 16"

# Erase all simulators
xcrun simctl erase all

# Delete a simulator
xcrun simctl delete "iPhone 16"

# Delete all unavailable simulators (cleanup)
xcrun simctl delete unavailable
```

### App Management

```bash
# Install an app on a booted simulator
xcrun simctl install booted ./build/Debug-iphonesimulator/MyApp.app

# Launch an installed app
xcrun simctl launch booted com.company.myapp

# Launch with arguments and environment variables
xcrun simctl launch booted com.company.myapp --argument1 --argument2

# Terminate a running app
xcrun simctl terminate booted com.company.myapp

# Uninstall an app
xcrun simctl uninstall booted com.company.myapp
```

### Diagnostics and Capture

```bash
# Take a screenshot
xcrun simctl io booted screenshot screenshot.png

# Record video (press Ctrl+C to stop)
xcrun simctl io booted recordVideo recording.mp4

# Open a URL in the simulator
xcrun simctl openurl booted "myapp://deeplink/path"

# Send a push notification
xcrun simctl push booted com.company.myapp notification.apns

# Get the app container path
xcrun simctl get_app_container booted com.company.myapp data

# View simulator logs
xcrun simctl spawn booted log stream --predicate 'subsystem == "com.company.myapp"'
```

### Create and Manage

```bash
# Create a new simulator
xcrun simctl create "My Test iPhone" "iPhone 16" "iOS18.0"

# Clone a simulator (preserves state)
xcrun simctl clone "iPhone 16" "iPhone 16 Clone"

# Set appearance (light/dark)
xcrun simctl ui booted appearance dark

# Set status bar overrides (for screenshots)
xcrun simctl status_bar booted override \
  --time "09:41" \
  --batteryState charged \
  --batteryLevel 100 \
  --cellularMode active \
  --cellularBars 4
```

## Physical Device Management (xcrun devicectl)

### List Devices

```bash
# List all connected physical devices
xcrun devicectl list devices

# List available device properties
xcrun devicectl list availableDevices
```

### App Management on Devices

```bash
# Install an app on a physical device
xcrun devicectl device install app --device <UDID> ./build/MyApp.app

# Launch an app on a physical device
xcrun devicectl device process launch --device <UDID> com.company.myapp

# Terminate an app
xcrun devicectl device process terminate --device <UDID> com.company.myapp
```

### Device Diagnostics

```bash
# Take a screenshot from a physical device
xcrun devicectl device info screenshot --device <UDID> --output screenshot.png

# Get device info
xcrun devicectl device info details --device <UDID>
```

## Common Flags Reference

| Flag | Purpose |
|------|---------|
| `-quiet` | Suppress xcodebuild output except warnings and errors |
| `-verbose` | Show all build commands in full |
| `-resultBundlePath PATH` | Save a structured .xcresult bundle |
| `-allowProvisioningUpdates` | Allow Xcode to update provisioning automatically |
| `-allowProvisioningDeviceRegistration` | Allow automatic device registration |
| `-derivedDataPath PATH` | Override derived data location |
| `-parallelizeTargets` | Build independent targets in parallel |
| `-jobs N` | Limit number of parallel build jobs |
| `-enableCodeCoverage YES` | Collect code coverage during testing |
| `-enableAddressSanitizer YES` | Enable ASan for memory error detection |
| `-enableThreadSanitizer YES` | Enable TSan for data race detection |
| `-enableUndefinedBehaviorSanitizer YES` | Enable UBSan |
| `-skipMacroValidation` | Skip validation of Swift macro packages |
| `-skipPackagePluginValidation` | Skip validation of SPM plugins |
| `-disableAutomaticPackageResolution` | Do not resolve SPM packages automatically |
| `-clonedSourcePackagesDirPath PATH` | Override SPM package checkout location |

## CI/CD Patterns

### Typical CI Build and Test Pipeline

```bash
# 1. Resolve packages (optional, for caching)
xcodebuild -resolvePackageDependencies \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -clonedSourcePackagesDirPath ./SPMCache

# 2. Build for testing
xcodebuild build-for-testing \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -derivedDataPath ./build/DerivedData \
  -quiet

# 3. Run tests without rebuilding
xcodebuild test-without-building \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -derivedDataPath ./build/DerivedData \
  -resultBundlePath ./build/TestResults.xcresult \
  -enableCodeCoverage YES

# 4. Archive
xcodebuild archive \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -destination 'generic/platform=iOS' \
  -archivePath ./build/MyApp.xcarchive \
  -allowProvisioningUpdates \
  -quiet

# 5. Export
xcodebuild -exportArchive \
  -archivePath ./build/MyApp.xcarchive \
  -exportPath ./build/Export \
  -exportOptionsPlist ExportOptions.plist \
  -allowProvisioningUpdates
```

### Upload to App Store Connect

```bash
# Upload using xcrun altool (deprecated but still works)
xcrun altool --upload-app \
  -f ./build/Export/MyApp.ipa \
  -t ios \
  --apiKey YOUR_API_KEY_ID \
  --apiIssuer YOUR_ISSUER_ID

# Upload using xcrun notarytool (for macOS apps)
xcrun notarytool submit MyApp.dmg \
  --key path/to/AuthKey.p8 \
  --key-id YOUR_API_KEY_ID \
  --issuer YOUR_ISSUER_ID \
  --wait
```

## Troubleshooting

### Common Build Failures

| Error | Solution |
|-------|---------|
| `No profiles for 'com.x.y' found` | Check bundle ID matches, run with `-allowProvisioningUpdates` |
| `module 'X' not found` | Clean derived data, resolve SPM packages, check framework search paths |
| `Linker command failed` | Check `OTHER_LDFLAGS` for `$(inherited)`, verify framework linking |
| `Command PhaseScriptExecution failed` | Check Run Script phase, ensure scripts are executable |
| `The sandbox is not in sync with the Podfile.lock` | Run `pod install` |
| `Signing requires a development team` | Set `DEVELOPMENT_TEAM` or use `-allowProvisioningUpdates` |

### Inspect Build Logs

```bash
# Show the build log path
xcodebuild build -workspace MyApp.xcworkspace -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 16' \
  -resultBundlePath ./BuildResult.xcresult

# View result bundle contents
xcrun xcresulttool get --path ./BuildResult.xcresult --format json
```
