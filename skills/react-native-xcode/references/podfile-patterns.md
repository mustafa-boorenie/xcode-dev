# Common Podfile Patterns for React Native / Expo

## Standard Expo Podfile Structure

After `npx expo prebuild`, the generated Podfile follows this structure:

```ruby
require File.join(File.dirname(`node --print "require.resolve('expo/package.json')"`), "scripts/autolinking")
require File.join(File.dirname(`node --print "require.resolve('react-native/package.json')"`), "scripts/react_native_pods")

require 'json'
podfile_properties = JSON.parse(File.read(File.join(__dir__, 'Podfile.properties.json'))) rescue {}

ENV['RCT_NEW_ARCH_ENABLED'] = podfile_properties['newArchEnabled'] == 'true' ? '1' : '0'
ENV['EX_DEV_CLIENT_NETWORK_INSPECTOR'] = podfile_properties['EX_DEV_CLIENT_NETWORK_INSPECTOR']

platform :ios, podfile_properties['ios.deploymentTarget'] || '15.1'
install! 'cocoapods',
  :deterministic_uuids => false

prepare_react_native_project!

target 'YourApp' do
  use_expo_modules!
  config = use_native_modules!

  use_react_native!(
    :path => config[:reactNativePath],
    :hermes_enabled => podfile_properties['expo.jsEngine'] == nil || podfile_properties['expo.jsEngine'] == 'hermes',
    :app_path => "#{Pod::Config.instance.installation_root}/..",
  )

  post_install do |installer|
    react_native_post_install(
      installer,
      config[:reactNativePath],
      :mac_catalyst_enabled => false,
    )
  end
end
```

Key points:
- `use_expo_modules!` auto-links all installed Expo packages.
- `use_native_modules!` auto-links all React Native community packages.
- `use_react_native!` configures the React Native pod with Hermes, Fabric, and other options.
- `Podfile.properties.json` stores build properties set by `expo-build-properties` config plugin.

## use_frameworks! (Static vs Dynamic)

### Static Frameworks (Recommended for Most Projects)

```ruby
use_frameworks! :linkage => :static
```

Static linking is the default and most compatible option. Most React Native libraries expect static linking. Use this when a dependency (such as Firebase) requires `use_frameworks!`.

### Dynamic Frameworks

```ruby
use_frameworks! :linkage => :dynamic
```

Dynamic linking produces separate `.framework` bundles. Required by some enterprise SDKs. Drawbacks: larger app size, slower launch time, and incompatibility with certain RN packages that assume static linking.

### Selective Framework Linking

When only one pod requires frameworks but others break with `use_frameworks!`, use a pre-install hook:

```ruby
pre_install do |installer|
  installer.pod_targets.each do |pod|
    if pod.name.eql?('SomeSpecificPod')
      def pod.build_type
        Pod::BuildType.static_framework
      end
    end
  end
end
```

### Common Issue: use_frameworks! Breaking Pods

Some pods (especially those with C++ code or resource bundles) fail with `use_frameworks!`. Symptoms include "module not found" errors or missing resources at runtime. Fix by switching to `:linkage => :static` or by adding `$RNFirebaseAsStaticFramework = true` (Firebase-specific workaround) before the target block.

## Flipper Integration

### Enabling Flipper (Development Only)

```ruby
use_react_native!(
  :path => config[:reactNativePath],
  :flipper_configuration => FlipperConfiguration.enabled(["Debug"], { 'Flipper' => '0.182.0' }),
)
```

Flipper provides network inspection, layout hierarchy, and database browsing during development.

### Disabling Flipper (Recommended for CI and Production)

```ruby
use_react_native!(
  :path => config[:reactNativePath],
  :flipper_configuration => FlipperConfiguration.disabled,
)
```

Disable Flipper to reduce build times by 30-60 seconds. Flipper pods are large and compile slowly. In Expo, set `"ios.flipper": false` in `expo-build-properties` plugin configuration.

Flipper is deprecated in React Native 0.74+ and removed by default in new projects. If you are on RN 0.74+, you do not need Flipper configuration in the Podfile.

## Hermes Configuration

### Enabling Hermes (Default Since RN 0.70)

```ruby
use_react_native!(
  :path => config[:reactNativePath],
  :hermes_enabled => true,
)
```

In Expo, Hermes is controlled via `app.json`:

```json
{
  "expo": {
    "jsEngine": "hermes"
  }
}
```

### Disabling Hermes (Falling Back to JSC)

```ruby
use_react_native!(
  :path => config[:reactNativePath],
  :hermes_enabled => false,
)
```

In Expo:

```json
{
  "expo": {
    "jsEngine": "jsc"
  }
}
```

After changing the JS engine, run `cd ios && rm -rf Pods Podfile.lock && pod install` to ensure the correct engine pods are installed.

## Custom Pod Sources

### Adding a Private Spec Repo

```ruby
source 'https://github.com/CocoaPods/Specs.git'  # Default CDN
source 'https://github.com/YourOrg/Specs.git'     # Private repo

platform :ios, '15.1'
```

Place `source` declarations at the top of the Podfile, before any `target` block. When you add a custom source, you must also explicitly include the default CocoaPods spec source.

### Using a Git-Based Pod

```ruby
pod 'SomePrivateSDK', :git => 'https://github.com/YourOrg/SomePrivateSDK.git', :tag => '1.2.3'
```

Place this inside the `target` block, after `use_react_native!`.

### Using a Local Pod

```ruby
pod 'LocalModule', :path => '../packages/LocalModule'
```

Useful for monorepo setups or vendored native SDKs.

## Post-Install Hooks

### Build Settings Overrides

```ruby
post_install do |installer|
  react_native_post_install(
    installer,
    config[:reactNativePath],
    :mac_catalyst_enabled => false,
  )

  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      # Override deployment target for all pods
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.1'

      # Disable bitcode (deprecated since Xcode 14)
      config.build_settings['ENABLE_BITCODE'] = 'NO'

      # Suppress warnings in pods
      config.build_settings['GCC_WARN_INHIBIT_ALL_WARNINGS'] = 'YES'
    end
  end
end
```

### Targeted Build Setting Override

```ruby
post_install do |installer|
  react_native_post_install(installer, config[:reactNativePath])

  installer.pods_project.targets.each do |target|
    if target.name == 'SpecificPod'
      target.build_configurations.each do |config|
        config.build_settings['SWIFT_VERSION'] = '5.0'
        config.build_settings['OTHER_CFLAGS'] = '-fmodules'
      end
    end
  end
end
```

### Fixing Code Signing for Resource Bundles

Some pods generate resource bundle targets that inherit code signing settings, causing "Signing for X requires a development team" errors. Fix with:

```ruby
post_install do |installer|
  react_native_post_install(installer, config[:reactNativePath])

  installer.pods_project.targets.each do |target|
    if target.respond_to?(:product_type) && target.product_type == 'com.apple.product-type.bundle'
      target.build_configurations.each do |config|
        config.build_settings['CODE_SIGNING_ALLOWED'] = 'NO'
      end
    end
  end
end
```

## Minimum Deployment Target Bumps

When a pod requires a higher deployment target than your project's minimum:

### Option 1: Raise the Global Target

```ruby
platform :ios, '16.0'
```

This is the cleanest approach when you can drop support for older iOS versions.

### Option 2: Override in Post-Install

```ruby
post_install do |installer|
  react_native_post_install(installer, config[:reactNativePath])

  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      if config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'].to_f < 15.1
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.1'
      end
    end
  end
end
```

### Option 3: expo-build-properties (Expo Projects)

```json
{
  "expo": {
    "plugins": [
      ["expo-build-properties", {
        "ios": {
          "deploymentTarget": "16.0"
        }
      }]
    ]
  }
}
```

## M1/ARM64 Simulator Exclusions (Legacy)

This section applies to projects that still support Xcode 12-13 era toolchains or use pre-built binary pods that lack arm64 simulator slices.

```ruby
post_install do |installer|
  react_native_post_install(installer, config[:reactNativePath])

  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['EXCLUDED_ARCHS[sdk=iphonesimulator*]'] = 'arm64'
    end
  end
end
```

**Note:** This exclusion forces Rosetta simulation on Apple Silicon Macs. It is a legacy workaround. Modern RN and Expo projects (RN 0.71+, Expo SDK 49+) should not need this. If you encounter "building for iOS Simulator, but linking in object file built for iOS" errors on a modern project, the fix is to update the offending pod rather than exclude architectures.
