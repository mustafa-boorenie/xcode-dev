---
name: code-signing
description: >
  This skill should be used when the user asks about iOS code signing, provisioning profiles,
  certificates, entitlements, or distribution methods. Covers automatic and manual signing, Ad Hoc
  distribution, enterprise/In-House distribution, App Store signing, Fastlane match, EAS Build
  credentials, and Keychain management. Relevant when the user says "code signing error",
  "provisioning profile not found", "how to set up Ad Hoc distribution", "configure signing for CI",
  or "fix certificate issues".
version: 1.0.0
---

# iOS Code Signing Guide

This skill covers the complete iOS code signing ecosystem: certificates, provisioning profiles, entitlements, distribution methods, and troubleshooting. For a catalog of specific error messages with diagnosis and fixes, see `references/signing-troubleshooting.md`.

---

## 1. Code Signing Fundamentals

Code signing serves two purposes on Apple platforms:

**Identity:** Proves that the code was produced by a known developer or organization. Apple issues signing certificates tied to your Apple Developer account. When you sign an app, you are cryptographically asserting "I built this."

**Integrity:** Guarantees that the code has not been modified since it was signed. Any tampering with the binary, resources, or metadata invalidates the signature, and iOS refuses to launch the app.

The signing process uses a certificate (containing your public key and Apple's attestation) paired with a private key (stored in your Keychain). The provisioning profile ties everything together: it specifies which certificate can sign the app, which app ID the binary uses, which devices can run it, and which entitlements the app is allowed to use.

**Key Concept:** Signing is not encryption. It does not protect your code from reverse engineering. It is an authentication and integrity mechanism.

---

## 2. Certificate Types

### Apple Development
- **Purpose:** Run apps on devices connected to Xcode during development.
- **Who uses it:** Individual developers during day-to-day development.
- **Limit:** Each developer can have multiple development certificates, but Xcode's automatic signing manages this.
- **Validity:** 1 year from issuance.

### Apple Distribution
- **Purpose:** Sign apps for distribution (App Store, Ad Hoc, Enterprise).
- **Who uses it:** Anyone submitting to the App Store or distributing outside it.
- **Limit:** 3 per account (team). Shared across the team.
- **Validity:** 1 year from issuance.

### Legacy Types (iOS Development / iOS Distribution)
- These are the pre-2020 names for the same certificates. Apple renamed them when they unified macOS and iOS signing.
- Functionally identical to Apple Development / Apple Distribution.
- You may still see these names in older Keychain entries.

### Certificate Components
Every certificate has two parts:
1. **Certificate (.cer):** Public key + metadata, signed by Apple's CA. Stored in the Apple Developer portal and your Keychain.
2. **Private key (.p12):** Your secret key. Stored only in your Keychain (or exported manually). If you lose the private key, the certificate is useless -- you must revoke and create a new one.

---

## 3. Provisioning Profiles

A provisioning profile is an XML plist (`.mobileprovision`) signed by Apple that bundles together:
- **App ID** (bundle identifier pattern, e.g., `com.glowlytics.app` or wildcard `com.glowlytics.*`)
- **Certificate(s)** that can sign apps using this profile
- **Device UDIDs** (for Development and Ad Hoc profiles)
- **Entitlements** the app is allowed to use

### Development Profile
- **Allows:** Running on registered devices via Xcode.
- **Device limit:** 100 per device type (iPhone, iPad, etc.) per year.
- **Use case:** Day-to-day development and debugging.

### Ad Hoc Profile
- **Allows:** Installing on registered devices outside Xcode (via .ipa file, MDM, or tools like Diawi/TestFlight alternatives).
- **Device limit:** 100 per device type per year (shared with Development).
- **Use case:** Internal testing, client demos, QA builds.
- **Key point:** Every device that will run the app must have its UDID registered in the Apple Developer portal and included in the profile.

### App Store Profile
- **Allows:** Uploading to App Store Connect for TestFlight or App Store distribution.
- **Device limit:** None (Apple handles distribution).
- **Use case:** Production releases and TestFlight beta testing.
- **Key point:** App Store profiles do NOT include device UDIDs. The binary is signed for Apple to verify, and Apple re-signs it for distribution.

### Enterprise (In-House) Profile
- **Allows:** Installing on any device without UDID registration.
- **Device limit:** Unlimited.
- **Use case:** Internal corporate apps distributed via MDM.
- **Requires:** Apple Developer Enterprise Program ($299/year, requires D-U-N-S number).

### Profile Expiration
- All provisioning profiles expire after 1 year.
- When a profile expires, the app continues to run on devices where it is already installed, but new installations fail.
- For App Store apps, Apple re-signs with a distribution profile, so your profile expiration does not affect end users.

---

## 4. Automatic vs Manual Signing

### Automatic Signing (Xcode Managed)
**How it works:** Xcode creates and manages certificates, provisioning profiles, and app IDs automatically. You select your team, and Xcode handles the rest.

**When to use:**
- Solo developers or small teams
- Standard app development without complex entitlement requirements
- When you want zero signing configuration overhead

**When it breaks:**
- Multiple teams on the same machine
- CI/CD environments where Xcode cannot prompt for credentials
- Complex entitlement configurations (e.g., multiple app extensions with different entitlements)
- When you need a specific provisioning profile (e.g., for push notification testing with a specific certificate)

**Xcode Behavior:**
- Creates a "Xcode Managed Profile" that is NOT visible in the Developer portal's downloadable profiles.
- Automatically adds devices connected to Xcode to the Development profile.
- Uses a team-scoped signing certificate.

### Manual Signing
**How it works:** You explicitly select a provisioning profile and signing certificate for each target.

**When to use:**
- CI/CD pipelines (GitHub Actions, Bitrise, CircleCI, EAS Build)
- When you need precise control over which profile is used
- Multi-team or multi-client consulting setups
- When automatic signing repeatedly fails or creates conflicts

**Setup:**
1. In Xcode: Target > Signing & Capabilities > Uncheck "Automatically manage signing."
2. Select the provisioning profile for Debug and Release configurations.
3. The signing certificate is inferred from the profile (the profile specifies which certs can sign).

---

## 5. Ad Hoc Distribution

### Use Cases
- Distributing QA or beta builds to testers without TestFlight.
- Client demos on specific devices.
- Internal builds for devices not enrolled in MDM.

### UDID Registration
1. Get the UDID from each device: Settings > General > About > tap serial number to copy UDID, or connect to Finder/iTunes.
2. In Apple Developer Portal: Devices > Add Device > Enter UDID and name.
3. Regenerate the Ad Hoc provisioning profile to include the new device.
4. Re-sign and redistribute the .ipa.

### Device Limits
- 100 devices per device type (iPhone, iPad, Apple Watch, Apple TV, Mac) per membership year.
- Devices can be removed, but the slot is NOT freed until the membership year resets.
- This limit is shared between Development and Ad Hoc profiles.

### Building and Distributing
1. In Xcode: Product > Archive.
2. In Organizer: Distribute App > Ad Hoc.
3. Select the Ad Hoc provisioning profile.
4. Export the .ipa file.
5. Distribute via Diawi, AppCenter, Firebase App Distribution, or direct install via Apple Configurator.

---

## 6. App Store Distribution

### Archive and Upload Flow
1. **Archive:** Product > Archive in Xcode. Ensure the scheme is set to Release configuration.
2. **Export:** In Organizer, select the archive > Distribute App > App Store Connect.
3. **Upload:** Xcode uploads the build to App Store Connect. Alternatively, use `xcrun altool` or Transporter.app.
4. **Processing:** App Store Connect processes the build (5-30 minutes). You receive an email when ready.
5. **TestFlight / Review:** Add the build to a TestFlight group or submit for App Review.

### App Store Provisioning Profiles
- App Store profiles do not contain device UDIDs.
- Apple validates your signing identity and re-signs the app for distribution.
- The profile must match your bundle ID exactly (no wildcards for App Store).

### Bitcode (Deprecated)
- Bitcode was deprecated in Xcode 14 and removed in Xcode 16.
- For older projects: if bitcode is enabled, dSYMs must be downloaded from App Store Connect after processing (Apple recompiles from bitcode and generates new dSYMs).

---

## 7. Enterprise / In-House Distribution

### Requirements
- Apple Developer Enterprise Program membership ($299/year).
- D-U-N-S number for your organization.
- Legal entity (cannot be an individual).

### Unlimited Devices
Enterprise profiles allow installation on any iOS device without UDID registration. This is the key differentiator from Ad Hoc distribution.

### Distribution Methods
- **MDM (Mobile Device Management):** Recommended. Push apps to managed devices via Jamf, Mosyle, Microsoft Intune, etc.
- **Web-based (manifest plist):** Host the .ipa and a manifest plist on an HTTPS server. Users tap a link to install. Requires valid SSL certificate.
- **Apple Configurator:** Connect devices via USB and push the .ipa.

### Compliance and Risks
- Enterprise certificates are for internal use only. Distributing to external users violates the Enterprise Program agreement.
- Apple actively monitors and can revoke enterprise certificates, which immediately disables ALL apps signed with that certificate on ALL devices.
- If your certificate is revoked, every enterprise app on every device stops launching.
- Re-signing with a new certificate requires redistributing every app.

---

## 8. Entitlements

Entitlements are key-value pairs that grant your app specific capabilities beyond the default sandbox.

### Common Entitlements

**Push Notifications (`aps-environment`):**
- Values: `development` or `production`.
- Must be enabled in App ID configuration and Signing & Capabilities.
- The provisioning profile must include this entitlement.

**Sign in with Apple (`com.apple.developer.applesignin`):**
- Required if your app uses Apple Sign In.
- Must be enabled in App ID configuration.

**App Groups (`com.apple.security.application-groups`):**
- Allows sharing data between your app and its extensions (widgets, watch app, notification service).
- Format: `group.com.glowlytics.shared`.

**Keychain Sharing (`keychain-access-groups`):**
- Allows sharing Keychain items between apps from the same team.
- Used by Clerk, Auth0, and other auth SDKs for secure token storage.

**Associated Domains (`com.apple.developer.associated-domains`):**
- Required for Universal Links, Shared Web Credentials, and App Clips.
- Format: `applinks:glowlytics.ai`, `webcredentials:glowlytics.ai`.
- Requires `apple-app-site-association` file hosted on the domain.

**HealthKit (`com.apple.developer.healthkit`):**
- Required for reading/writing Health data.
- Must include usage descriptions in Info.plist.

### Entitlements File
- Xcode creates a `.entitlements` file when you add capabilities.
- Location: typically `YourApp/YourApp.entitlements`.
- This file must be referenced in Build Settings > Code Signing Entitlements.
- The entitlements in the file must match what the provisioning profile allows. Any mismatch causes signing failures.

### Capability Configuration in Xcode
1. Select target > Signing & Capabilities tab.
2. Click "+ Capability" and add the desired capability.
3. Xcode updates the App ID in the Developer Portal and the entitlements file.
4. If using manual signing, regenerate the provisioning profile after adding capabilities.

---

## 9. CI/CD Signing

### Fastlane Match
The most popular approach for team-based and CI/CD signing. Match stores certificates and profiles in a shared Git repo, Google Cloud Storage, or S3 bucket, encrypted with a passphrase.

```ruby
# Matchfile
git_url("https://github.com/your-org/certificates.git")
type("appstore")  # or "development", "adhoc", "enterprise"
app_identifier("com.glowlytics.app")
team_id("YOUR_TEAM_ID")

# Usage in Fastfile
lane :build do
  match(type: "appstore")
  build_app(scheme: "Glowlytics")
end
```

**Key Commands:**
```bash
# Generate new certificates and profiles
fastlane match appstore
fastlane match development
fastlane match adhoc

# Nuke and regenerate (destructive)
fastlane match nuke distribution
fastlane match appstore
```

### Manual Certificate Management in CI
If not using Match:
1. Export the certificate and private key as a `.p12` file from Keychain Access.
2. Base64-encode it and store as a CI secret.
3. In CI, decode and import to a temporary Keychain:

```bash
# Create temporary keychain
security create-keychain -p "$KEYCHAIN_PASSWORD" build.keychain
security default-keychain -s build.keychain
security unlock-keychain -p "$KEYCHAIN_PASSWORD" build.keychain

# Import certificate
echo "$CERTIFICATE_BASE64" | base64 --decode > cert.p12
security import cert.p12 -k build.keychain -P "$CERT_PASSWORD" -T /usr/bin/codesign
security set-key-partition-list -S apple-tool:,apple: -s -k "$KEYCHAIN_PASSWORD" build.keychain

# Install provisioning profile
mkdir -p ~/Library/MobileDevice/Provisioning\ Profiles/
cp profile.mobileprovision ~/Library/MobileDevice/Provisioning\ Profiles/
```

### EAS Build (Expo)
EAS Build handles signing automatically:
- Provide credentials via `eas credentials` or let EAS manage them.
- EAS stores certificates and profiles securely in Expo's infrastructure.
- For custom builds, configure in `eas.json`:
```json
{
  "build": {
    "production": {
      "ios": {
        "credentialsSource": "remote"  // or "local"
      }
    }
  }
}
```

### GitHub Actions Example
```yaml
- name: Install Apple certificate
  env:
    CERTIFICATE_BASE64: ${{ secrets.CERTIFICATE_BASE64 }}
    CERTIFICATE_PASSWORD: ${{ secrets.CERTIFICATE_PASSWORD }}
    KEYCHAIN_PASSWORD: ${{ secrets.KEYCHAIN_PASSWORD }}
  run: |
    CERTIFICATE_PATH=$RUNNER_TEMP/certificate.p12
    KEYCHAIN_PATH=$RUNNER_TEMP/app-signing.keychain-db
    echo -n "$CERTIFICATE_BASE64" | base64 --decode -o $CERTIFICATE_PATH
    security create-keychain -p "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH
    security set-keychain-settings -lut 21600 $KEYCHAIN_PATH
    security unlock-keychain -p "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH
    security import $CERTIFICATE_PATH -P "$CERTIFICATE_PASSWORD" -A -t cert -f pkcs12 -k $KEYCHAIN_PATH
    security set-key-partition-list -S apple-tool:,apple: -k "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH
    security list-keychain -d user -s $KEYCHAIN_PATH
```

---

## 10. Troubleshooting Approach

When you encounter a code signing error, follow this systematic approach:

1. **Read the full error message.** Xcode signing errors are verbose but specific. The error usually names the exact certificate, profile, or entitlement that is wrong.

2. **Check the signing configuration.** Target > Signing & Capabilities. Is automatic signing on? Is the correct team selected? Is the correct profile selected (if manual)?

3. **Verify certificates in Keychain.** Open Keychain Access > login keychain > My Certificates. You should see "Apple Development: Your Name" or "Apple Distribution: Your Name" with a valid (not expired) status and an attached private key (disclosure triangle expands to show the key).

4. **Verify provisioning profiles.** In Xcode: Settings > Accounts > Select team > Download Manual Profiles (or Manage Certificates). Check that a valid profile exists for your bundle ID.

5. **Check entitlements.** Compare the `.entitlements` file with what the provisioning profile allows. Any entitlement in your file that is not in the profile will cause a signing error.

6. **Clean and rebuild.** Product > Clean Build Folder (Shift+Cmd+K). Delete Derived Data if needed: `rm -rf ~/Library/Developer/Xcode/DerivedData`.

7. **Check the Apple Developer Portal.** Verify that the App ID, certificates, and provisioning profiles are all in a valid, non-expired state.

For specific error messages and their fixes, see `references/signing-troubleshooting.md`.
