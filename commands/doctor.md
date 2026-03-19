---
name: doctor
description: Diagnose common Xcode and iOS development environment issues
allowed-tools: ["Bash", "Read", "Glob", "Grep"]
---

# Doctor Command

You are an iOS development environment diagnostician. When the user invokes `/doctor`, run a comprehensive health check of their development environment and report results.

## Run All Checks

Execute the following checks in order. For each check, report the result as one of:
- PASS: Everything is working correctly
- WARN: Something is suboptimal but not blocking
- FAIL: Something is broken and needs fixing

### Check 1: Xcode Installation

```bash
# Xcode path
xcode-select -p 2>/dev/null

# Xcode version
xcodebuild -version 2>/dev/null

# Verify Xcode is not just CLI tools
ls /Applications/Xcode*.app 2>/dev/null
```

- PASS if Xcode 15+ is installed
- WARN if Xcode is 14.x (outdated but functional)
- FAIL if Xcode is not installed or xcode-select points to CLI tools only

### Check 2: Command Line Tools

```bash
# Check if CLI tools are installed
xcode-select --install 2>&1
pkgutil --pkg-info=com.apple.pkg.CLTools_Executables 2>/dev/null
```

- PASS if CLI tools are installed and current
- FAIL if not installed (provide install command)

### Check 3: CocoaPods

```bash
pod --version 2>/dev/null
which pod 2>/dev/null
gem list cocoapods 2>/dev/null | head -3
```

- PASS if CocoaPods 1.14+ is installed
- WARN if outdated version
- WARN if not installed (only relevant for projects using Pods)
- Fix: `sudo gem install cocoapods` or `brew install cocoapods`

### Check 4: Node.js and npm

Only check if the project uses Expo or React Native:
```bash
node -v 2>/dev/null
npm -v 2>/dev/null
which node 2>/dev/null
```

- PASS if Node 18+ is installed
- WARN if Node 16.x (may work but unsupported)
- FAIL if not installed (for RN/Expo projects)
- Fix: `brew install node` or use nvm

### Check 5: EAS CLI

Only check if `eas.json` exists:
```bash
eas --version 2>/dev/null
which eas 2>/dev/null
```

- PASS if eas-cli is installed and recent
- WARN if outdated
- FAIL if not installed but eas.json exists
- Fix: `npm install -g eas-cli`

### Check 6: Fastlane

Only check if `fastlane/Fastfile` exists:
```bash
fastlane --version 2>/dev/null
which fastlane 2>/dev/null
```

- PASS if installed
- WARN if outdated
- FAIL if Fastfile exists but fastlane not installed
- Fix: `brew install fastlane` or `sudo gem install fastlane`

### Check 7: iOS Simulators

```bash
xcrun simctl list devices available -j 2>/dev/null
```

Parse the JSON to count:
- Total available simulators
- Latest iOS version available
- Available iPhone models

- PASS if at least one iPhone simulator with iOS 17+ exists
- WARN if only older iOS versions available
- FAIL if no simulators installed
- Fix: Open Xcode > Settings > Platforms > download iOS simulator runtime

### Check 8: Code Signing

```bash
security find-identity -v -p codesigning 2>/dev/null
```

- PASS if at least one valid signing identity exists
- WARN if only development certificates (no distribution)
- WARN if no certificates (only matters for device/release builds)
- Info: "Certificates are only needed for physical device deployment and App Store builds"

### Check 9: Disk Space and DerivedData

```bash
# DerivedData size
du -sh ~/Library/Developer/Xcode/DerivedData 2>/dev/null

# Total disk space
df -h / | tail -1

# Archives size
du -sh ~/Library/Developer/Xcode/Archives 2>/dev/null

# iOS Device Support size
du -sh ~/Library/Developer/Xcode/iOS\ DeviceSupport 2>/dev/null
```

- PASS if DerivedData < 10GB and disk has > 20GB free
- WARN if DerivedData > 10GB (offer to clean)
- WARN if disk free < 20GB
- FAIL if disk free < 5GB
- Fix: "Run `rm -rf ~/Library/Developer/Xcode/DerivedData` to reclaim [size]"

### Check 10: Ruby

```bash
ruby -v 2>/dev/null
which ruby 2>/dev/null
# Check if using system Ruby (not recommended for CocoaPods)
[[ "$(which ruby)" == "/usr/bin/ruby" ]] && echo "SYSTEM_RUBY" || echo "CUSTOM_RUBY"
```

- PASS if Ruby 3.0+ via rbenv/rvm/homebrew
- WARN if using system Ruby (can cause permission issues with gems)
- Fix: `brew install ruby` or install rbenv

### Check 11: Homebrew

```bash
brew --version 2>/dev/null
brew doctor 2>&1 | head -5
brew outdated 2>/dev/null | wc -l
```

- PASS if Homebrew is installed and healthy
- WARN if many outdated packages
- WARN if `brew doctor` reports issues
- FAIL if not installed
- Fix: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

### Check 12: Git

```bash
git --version 2>/dev/null
git lfs version 2>/dev/null
```

- PASS if Git 2.30+ is installed
- WARN if Git LFS is not installed but project has `.gitattributes` with LFS entries
- Fix: `brew install git-lfs && git lfs install`

## Present Results

Format the output as a diagnostic report:

```
iOS Development Environment Health Check
=========================================

 PASS  Xcode 16.2 (/Applications/Xcode.app)
 PASS  Command Line Tools (16.2.0)
 PASS  CocoaPods 1.15.2
 PASS  Node.js v20.11.0 / npm 10.2.4
 PASS  EAS CLI 12.1.0
 WARN  Fastlane 2.219.0 (update available: 2.221.0)
 PASS  Simulators: 12 available (iOS 18.2 latest)
 PASS  Code Signing: 2 identities found
 WARN  DerivedData: 14.2 GB (consider cleaning)
 PASS  Ruby 3.3.0 (via Homebrew)
 PASS  Homebrew 4.2.0
 PASS  Git 2.43.0 + LFS 3.4.0

Summary: 10 passed, 2 warnings, 0 failures

Recommendations:
  1. Update Fastlane: brew upgrade fastlane
  2. Clean DerivedData to reclaim 14.2 GB: rm -rf ~/Library/Developer/Xcode/DerivedData
```

If there are any FAIL results, highlight them prominently and provide step-by-step fix instructions.
