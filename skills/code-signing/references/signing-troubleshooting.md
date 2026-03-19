# Code Signing Troubleshooting Reference

Comprehensive catalog of iOS code signing errors with diagnosis and resolution.

---

### Error: "Signing certificate not found" / "No signing certificate 'iOS Distribution' found"

**When:** Build or archive.

**Cause:** The signing certificate referenced by the provisioning profile is not installed in the Keychain, or the private key is missing.

**Diagnosis:**
1. Open Keychain Access > login keychain > My Certificates.
2. Look for "Apple Distribution: Your Name" (or "iPhone Distribution" for legacy).
3. If the certificate is present, expand it -- there should be a private key underneath. If there is no private key, the certificate is unusable.
4. If the certificate is not present at all, it was never installed on this machine.

**Fix:**
- If the private key is missing: The original developer who created the certificate must export the `.p12` (certificate + private key) from their Keychain and share it with you. Import the `.p12` into your Keychain.
- If the certificate is missing entirely: Download it from the Apple Developer Portal (Certificates section) and double-click to install. If the private key was generated on another machine, you still need the `.p12` export.
- If using Fastlane Match: Run `fastlane match appstore` (or `development`/`adhoc`) to pull certificates from your shared repo.

**Prevention:** Use Fastlane Match or a shared credential system. Never rely on certificates existing only on one developer's machine.

---

### Error: "Provisioning profile doesn't include signing certificate"

**When:** Build.

**Cause:** The provisioning profile was generated with a different certificate than the one you are trying to sign with. The profile contains a list of allowed certificates, and yours is not in it.

**Diagnosis:**
1. In Xcode: Build Settings > Signing > look at the selected provisioning profile and signing identity.
2. Open the provisioning profile in a text editor (or use `security cms -D -i profile.mobileprovision`) and check the `DeveloperCertificates` array.
3. Compare the certificate serial numbers with what is in your Keychain.

**Fix:**
- Regenerate the provisioning profile in the Apple Developer Portal, including your current certificate.
- Or, install the certificate that the profile was created with (get the `.p12` from the original developer).
- If using automatic signing: Uncheck and re-check "Automatically manage signing" to force Xcode to regenerate.

**Prevention:** When rotating certificates, always regenerate all provisioning profiles that reference the old certificate.

---

### Error: "No profiles for 'com.example.app' were found"

**When:** Build.

**Cause:** No provisioning profile exists for the bundle identifier, or the profile is not installed on the machine.

**Diagnosis:**
1. Check the bundle identifier in Target > General > Identity > Bundle Identifier.
2. In Apple Developer Portal > Profiles, search for a profile matching this bundle ID.
3. On the machine, check `~/Library/MobileDevice/Provisioning Profiles/` for installed profiles.

**Fix:**
- Create a provisioning profile in the Apple Developer Portal for your bundle ID.
- Download and install it (double-click, or Xcode > Settings > Accounts > Download Manual Profiles).
- If using automatic signing: ensure the correct team is selected and the App ID is registered.

**Prevention:** Register your App ID and create profiles before the first build. If using EAS Build or Match, this is handled automatically.

---

### Error: "A valid provisioning profile for this executable was not found"

**When:** Installing on a device (run or ad hoc install).

**Cause:** The app is signed, but the device is not included in the provisioning profile (for Development/Ad Hoc), or the profile has expired.

**Diagnosis:**
1. Check profile type: Development and Ad Hoc profiles include device UDIDs. App Store profiles do not (and cannot be used for direct device install).
2. Verify the device UDID is in the profile: `security cms -D -i profile.mobileprovision | grep -A 100 ProvisionedDevices`.
3. Check profile expiration: `security cms -D -i profile.mobileprovision | grep ExpirationDate`.

**Fix:**
- Add the device UDID to the Apple Developer Portal > Devices.
- Regenerate the provisioning profile to include the new device.
- Re-sign and reinstall the app.
- If the profile expired: renew it in the Developer Portal.

**Prevention:** For Ad Hoc testing, maintain a script that checks all testers' UDIDs are included before building.

---

### Error: "The application's Info.plist does not contain a valid CFBundleVersion"

**When:** Archive or upload to App Store Connect.

**Cause:** `CFBundleVersion` (build number) is missing, empty, or contains invalid characters in Info.plist.

**Diagnosis:**
1. Check Target > General > Identity > Build. The value must be a string of period-separated integers (e.g., "1", "1.0", "1.0.1").
2. In Info.plist, verify `CFBundleVersion` is set and is not a placeholder like `$(CURRENT_PROJECT_VERSION)` that resolves to empty.

**Fix:**
- Set a valid build number in Target > General > Identity > Build.
- In Build Settings, ensure `CURRENT_PROJECT_VERSION` is set to a valid value.
- For Expo, set `ios.buildNumber` in `app.json`.

**Prevention:** Automate build number incrementing in CI/CD (Fastlane `increment_build_number` or EAS Build auto-increment).

---

### Error: "Code signing is required for product type 'Application' in SDK 'iphoneos...'"

**When:** Build.

**Cause:** No signing identity is configured for the target. This often happens when opening a project from a different developer or CI environment.

**Diagnosis:**
1. Target > Signing & Capabilities: check if a team is selected.
2. Build Settings > Signing > Code Signing Identity: should be "Apple Development" (Debug) or "Apple Distribution" (Release), not empty or "Don't Code Sign".

**Fix:**
- Select your team in Signing & Capabilities.
- If using manual signing, select a valid provisioning profile.
- In CI, ensure certificates are imported before building.

**Prevention:** Never commit `CODE_SIGN_IDENTITY = ""` to version control. Use `.xcconfig` files or build settings that reference environment variables for CI.

---

### Error: "resource fork, Finder information, or similar detritus not allowed"

**When:** Archive or code signing.

**Cause:** Files in the app bundle contain extended attributes (resource forks) that are not allowed in signed bundles. This commonly happens when files are downloaded from the internet or copied from a macOS Finder operation that adds metadata.

**Diagnosis:**
```bash
xattr -lr /path/to/YourApp.app
```
Look for `com.apple.ResourceFork`, `com.apple.FinderInfo`, or other extended attributes.

**Fix:**
```bash
# Remove extended attributes from the entire project
xattr -cr /path/to/your/project

# Or target specific files
find /path/to/project -name "*.png" -exec xattr -c {} \;
```

**Prevention:** Add a pre-build script to strip extended attributes. Avoid using Finder drag-and-drop for adding assets to the project.

---

### Error: "Embedded binary is not signed with the same certificate as the parent app"

**When:** Build or archive, when the app contains app extensions, frameworks, or embedded binaries.

**Cause:** The app extension (e.g., notification service extension, widget, watch app) is signed with a different certificate than the main app.

**Diagnosis:**
1. Check signing settings for ALL targets in the project, not just the main app target.
2. Each extension must use a provisioning profile that contains the same signing certificate as the main app.

**Fix:**
- Ensure all targets use the same team.
- If using manual signing, ensure all targets use profiles generated with the same distribution certificate.
- If using automatic signing, Xcode should handle this -- try toggling automatic signing off and on for all targets.

**Prevention:** In CI, use Fastlane Match with `match(type: "appstore", app_identifier: ["com.app", "com.app.widget", "com.app.notification-service"])` to ensure consistent signing across all targets.

---

### Error: "Profile doesn't match the entitlements file's value for the [aps-environment / com.apple.developer.associated-domains / ...] entitlement"

**When:** Build.

**Cause:** The `.entitlements` file requests an entitlement that the provisioning profile does not include, or the entitlement values do not match.

**Diagnosis:**
1. Open the `.entitlements` file and note the entitlements listed.
2. Inspect the provisioning profile: `security cms -D -i profile.mobileprovision` and check the `Entitlements` section.
3. Compare the two. Every entitlement in the `.entitlements` file must have a corresponding entry in the profile.

**Fix:**
- If the entitlement is missing from the profile:
  1. In Apple Developer Portal > Identifiers > select your App ID > enable the capability.
  2. Regenerate the provisioning profile.
  3. Download and install the new profile.
- If the entitlement value does not match (e.g., `aps-environment` is `development` in the file but the profile is for `production`): use the correct build configuration (Debug for development, Release for production).

**Prevention:** After adding any capability in Xcode, regenerate your provisioning profiles. With automatic signing, Xcode does this for you.

---

### Error: Expired Certificates or Provisioning Profiles

**When:** Build, archive, or device install.

**Cause:** Apple certificates are valid for 1 year. Provisioning profiles are valid for 1 year (or less if the underlying certificate expires first).

**Diagnosis:**
1. Keychain Access > My Certificates: check expiration dates. Expired certificates show a red "X".
2. Check profiles: `security cms -D -i profile.mobileprovision | grep ExpirationDate`.
3. Apple Developer Portal > Certificates/Profiles: expired items are marked.

**Fix:**
1. Create a new certificate in the Developer Portal (or Xcode > Settings > Accounts > Manage Certificates > "+").
2. Regenerate all provisioning profiles that used the expired certificate.
3. Download and install the new certificate and profiles.
4. Update CI/CD secrets with the new certificate `.p12` and profiles.

**Prevention:** Set calendar reminders 30 days before certificate expiration. Use Fastlane Match, which handles renewal. Monitor with `fastlane match nuke` + regenerate on a schedule.

---

### Error: Keychain Access Denied in CI / "The specified item could not be found in the keychain"

**When:** Build in CI/CD environment (GitHub Actions, Bitrise, CircleCI, Jenkins).

**Cause:** The CI runner's Keychain does not contain the signing certificate, or `codesign` does not have permission to access it.

**Diagnosis:**
```bash
# List certificates in the keychain
security find-identity -v -p codesigning

# Check which keychain is default
security default-keychain

# Check keychain access permissions
security dump-keychain | grep -i "access"
```

**Fix:**
```bash
# Create and configure CI keychain
security create-keychain -p "$PASSWORD" build.keychain
security default-keychain -s build.keychain
security unlock-keychain -p "$PASSWORD" build.keychain

# Import certificate with codesign access
security import cert.p12 -k build.keychain -P "$CERT_PASSWORD" -T /usr/bin/codesign

# Critical: set partition list to allow codesign access without prompt
security set-key-partition-list -S apple-tool:,apple: -s -k "$PASSWORD" build.keychain
```

**Prevention:** Always include the `set-key-partition-list` command in CI scripts. Without it, `codesign` is denied Keychain access even though the certificate is imported.

---

### Error: Automatic Signing Cannot Resolve Conflicts / "Automatic signing failed"

**When:** Build with automatic signing enabled.

**Cause:** Xcode's automatic signing cannot resolve ambiguity -- multiple teams, conflicting profiles, or capabilities that require manual configuration.

**Diagnosis:**
1. Check if multiple Apple Developer accounts are signed in (Xcode > Settings > Accounts).
2. Check if the bundle ID is registered under multiple teams.
3. Look for specific sub-errors in the Xcode issue navigator.

**Fix:**
- Remove extra teams from Xcode > Settings > Accounts if not needed.
- Switch to manual signing and explicitly select the correct profile.
- Delete derived data and the Xcode managed provisioning profiles: `~/Library/MobileDevice/Provisioning Profiles/`.

**Prevention:** For projects with multiple targets or teams, use manual signing with Fastlane Match.

---

### Error: Push Notification Entitlement Missing / "Missing Push Notification Entitlement"

**When:** Uploading to App Store Connect (shows as a warning email from Apple after upload).

**Cause:** The app binary links against `UserNotifications.framework` or includes push notification code, but the `aps-environment` entitlement is not present in the provisioning profile.

**Diagnosis:**
1. Check Target > Signing & Capabilities for "Push Notifications" capability.
2. Check the `.entitlements` file for `aps-environment`.
3. Check the App ID in the Developer Portal for push notifications being enabled.

**Fix:**
1. Add the "Push Notifications" capability in Target > Signing & Capabilities.
2. Ensure the App ID has push notifications enabled in the Developer Portal.
3. Regenerate the provisioning profile.
4. Rebuild and re-upload.

**Prevention:** Add the Push Notifications capability at the start of the project, even before implementing push functionality.

---

### Error: Associated Domains Entitlement Mismatch / "Invalid entitlement 'com.apple.developer.associated-domains'"

**When:** Build.

**Cause:** The associated domains entitlement is configured in the `.entitlements` file, but the App ID does not have the Associated Domains capability enabled, or the provisioning profile was generated before the capability was added.

**Diagnosis:**
1. Check `.entitlements` file for `com.apple.developer.associated-domains`.
2. Check App ID in Developer Portal for "Associated Domains" being enabled.
3. Inspect provisioning profile entitlements.

**Fix:**
1. Enable "Associated Domains" on the App ID in the Developer Portal.
2. Regenerate the provisioning profile.
3. Download and install the new profile.

**Prevention:** Always regenerate provisioning profiles after changing App ID capabilities.

---

### Error: Team ID Mismatch Between App Target and Extension

**When:** Build or archive with app extensions.

**Cause:** The main app target and an extension target are configured with different team IDs. This can happen when extensions are added from templates or when team membership changes.

**Diagnosis:**
1. Check the team selected in Signing & Capabilities for EACH target.
2. In Build Settings, check `DEVELOPMENT_TEAM` for each target.

**Fix:**
- Set the same team for all targets: main app, extensions, watch app, etc.
- If using `.xcconfig` files, ensure `DEVELOPMENT_TEAM` is consistent across all configurations.

**Prevention:** When adding extensions, immediately verify the team matches the main app. In CI, use a single `DEVELOPMENT_TEAM` variable applied to all targets.

---

### Error: "codesign wants to access key ... in your keychain" (Prompt in CI)

**When:** Build in CI/CD.

**Cause:** macOS is prompting for Keychain access, but CI environments have no UI to respond to prompts.

**Diagnosis:** This is always a CI configuration issue -- the `set-key-partition-list` command was not run after importing the certificate.

**Fix:**
```bash
security set-key-partition-list -S apple-tool:,apple: -s -k "$KEYCHAIN_PASSWORD" build.keychain
```

This command must run AFTER `security import` and uses the keychain password (not the certificate password).

**Prevention:** Include this command in every CI signing setup script. It is the most commonly missed step.

---

### Error: "App installation failed: This application's application-identifier entitlement does not match that of the installed application"

**When:** Installing a dev/ad hoc build on a device that already has the app installed (potentially from a different signing configuration).

**Cause:** The `application-identifier` entitlement (TeamID + BundleID) in the new build does not match the existing installation. This happens when the app was previously installed with a different team or signing identity.

**Diagnosis:** The app on the device was signed by a different team or with a different bundle ID variant.

**Fix:**
- Delete the existing app from the device and reinstall.
- Or ensure the team ID and bundle ID match exactly between the old and new builds.

**Prevention:** Use consistent team IDs and bundle IDs across all build configurations. Avoid switching teams mid-project.
