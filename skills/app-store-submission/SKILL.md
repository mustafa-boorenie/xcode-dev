---
name: app-store-submission
description: >
  This skill should be used when the user asks about submitting an iOS app to the App Store,
  preparing a build for TestFlight, configuring App Store Connect (screenshots, pricing, metadata),
  understanding why an app was rejected, responding to App Review rejections, complying with Human
  Interface Guidelines, setting up privacy nutrition labels or privacy manifests, handling export
  compliance or age ratings, configuring phased release rollouts, or monitoring post-launch crash
  reports and reviews. Covers the full submission lifecycle from pre-submission checklist through
  post-launch monitoring.
version: 1.0.0
---

# App Store Submission

When assisting with App Store submission, first identify which phase the user is in: pre-submission preparation, TestFlight testing, App Store Connect configuration, review response, or post-launch monitoring. Then apply the relevant section below. For a detailed breakdown of the top 30 rejection reasons with prevention strategies, read `references/rejection-reasons.md`. For a complete HIG compliance checklist, read `references/hig-checklist.md`.

---

## 1. Pre-Submission Checklist

### Build Configuration
- Set the correct **version number** (CFBundleShortVersionString) following semantic versioning (e.g., 1.2.0). This is the marketing version users see.
- Set the **build number** (CFBundleVersion) to a unique integer for each upload. App Store Connect rejects duplicate build numbers for the same version.
- Ensure the **deployment target** matches your intended minimum iOS version. Check that you are not using APIs unavailable on your minimum target.
- Build with the **Release** configuration (not Debug). Debug builds include assertions, extra logging, and are not optimized.
- Verify the **bundle identifier** matches what is registered in App Store Connect and the Apple Developer Portal.

### App Icons
All icon sizes must be provided. Since Xcode 15, a single 1024x1024 icon is sufficient (Xcode generates all sizes). Requirements:
- No transparency (alpha channel). The App Store rejects icons with transparency.
- No rounded corners (the system applies the mask).
- PNG format, sRGB or Display P3 color space.
- The icon must be visually distinct and not resemble Apple's built-in app icons.

### Launch Screen
- Use a storyboard-based launch screen (required since iOS 14). Static launch images are no longer accepted.
- The launch screen must not contain advertising, branding beyond the app icon/name, or interactive elements.
- It should be a simplified version of the app's initial screen to create a seamless transition.

### Info.plist Required Keys
Any app using protected resources must include a usage description string. Missing these causes immediate rejection:

| Key | Required When |
|-----|---------------|
| `NSCameraUsageDescription` | Accessing the camera |
| `NSPhotoLibraryUsageDescription` | Reading from the photo library |
| `NSPhotoLibraryAddUsageDescription` | Saving to the photo library |
| `NSMicrophoneUsageDescription` | Recording audio |
| `NSLocationWhenInUseUsageDescription` | Location access while in use |
| `NSLocationAlwaysAndWhenInUseUsageDescription` | Background location |
| `NSFaceIDUsageDescription` | Face ID authentication |
| `NSHealthShareUsageDescription` | Reading HealthKit data |
| `NSHealthUpdateUsageDescription` | Writing HealthKit data |
| `NSUserTrackingUsageDescription` | App Tracking Transparency |
| `NSBluetoothAlwaysUsageDescription` | Bluetooth access |
| `NSCalendarsUsageDescription` | Calendar access |
| `NSContactsUsageDescription` | Contacts access |

Each description must clearly explain why the app needs the permission and what it does with the data.

### Final Checks
- Test on real devices (not just simulator).
- Test on the minimum supported iOS version.
- Test with airplane mode and poor network conditions.
- Test with accessibility features (VoiceOver, Dynamic Type, Reduce Motion).
- Test the app launch performance (must be responsive within 2-3 seconds).
- Remove all debug logging, test credentials, and placeholder content.
- Ensure all third-party SDKs are production-ready and have required privacy manifests.

---

## 2. TestFlight

### Internal Testing
- Up to 100 internal testers (members of your App Store Connect team).
- Builds are available immediately after processing (no beta review).
- Processing typically takes 5-15 minutes after upload.
- Internal testers can test any build, including ones not yet submitted for external review.

### External Testing
- Up to 10,000 external testers across all groups.
- First build to external testers requires **Beta App Review** (usually 24-48 hours).
- Subsequent builds to the same app version may skip review if changes are minor.
- External testers receive email invitations or can join via a public link.

### Test Groups
- Create named groups (e.g., "Internal QA", "Beta Testers", "VIP Users").
- Assign specific builds to specific groups.
- Each group can have auto-distribute enabled (new builds go out automatically).
- Public links allow anyone to join a group (up to the 10,000 limit).

### Build Processing and Expiration
- Builds expire after **90 days**. Testers are notified before expiration.
- Processing checks the build for basic issues (missing icons, invalid entitlements). Processing failures are reported in App Store Connect.
- Builds that fail processing cannot be distributed and must be re-uploaded.

### Crash Feedback
- TestFlight automatically collects crash reports from testers.
- Testers can provide feedback (text + screenshots) directly from the TestFlight app by taking a screenshot.
- Crash reports and feedback appear in App Store Connect under the build's "Crashes" and "Feedback" tabs.

---

## 3. App Store Connect

### App Setup
- **SKU**: A unique alphanumeric identifier for your app (e.g., `com.example.myapp.v1`). Cannot be changed after creation.
- **Bundle ID**: Must match the bundle identifier in your Xcode project and provisioning profile.
- **Primary Language**: The default language for your App Store listing.
- **Primary/Secondary Category**: Choose categories that best describe your app's main functionality.

### Pricing and Availability
- **Price tier**: 0 (Free) through 87 ($999.99). Prices are set in tiers, not exact amounts (Apple adjusts per region).
- **Availability**: Select which countries/regions to distribute in.
- **Pre-orders**: Available up to 180 days before release (optional).
- **Educational pricing**: Available for Volume Purchase Program (VPP) customers.

### App Preview Videos and Screenshots
- **Screenshots are required** for every device size you support. Current requirements:
  - iPhone 6.9" display (iPhone 16 Pro Max) -- required
  - iPhone 6.7" display (iPhone 15 Plus/Pro Max) -- optional (falls back to 6.9")
  - iPhone 6.5" display (iPhone 11 Pro Max) -- optional
  - iPhone 5.5" display (iPhone 8 Plus) -- optional
  - iPad Pro 13" display -- required if you support iPad
  - iPad Pro 12.9" (6th gen) display -- optional
- **Screenshots**: 2-10 per device size. PNG or JPEG format. Must accurately represent the app experience (no misleading content).
- **App Preview Videos**: Up to 3 per locale, 15-30 seconds each, captured from the app itself.
- **Promotional Text**: 170 characters, can be updated without a new build or review.
- **Description**: 4,000 characters max. Updated only with new versions.
- **Keywords**: 100 characters, comma-separated. Updated only with new versions.
- **What's New**: Visible to users when they update. Should describe changes in the new version.

---

## 4. App Review Process

### Timeline
- Median review time: **24 hours** (as of 2025).
- 90% of submissions reviewed within 48 hours.
- Reviews may take longer during holiday submission surges (November-December).
- Expedited reviews are available for critical bug fixes (request via App Store Connect).

### Common Rejection Reasons

The top reasons apps are rejected (from Apple's transparency reports):

1. **Guideline 2.1 -- Performance: App Completeness**: Crashes, broken links, placeholder content, incomplete features.
2. **Guideline 4.0 -- Design: Copycat**: Apps that mimic other apps or Apple's built-in apps too closely.
3. **Guideline 2.3.3 -- Performance: Accurate Metadata**: Screenshots, descriptions, or previews that don't match the actual app.
4. **Guideline 5.1.1 -- Legal: Data Collection and Storage**: Not clearly disclosing data collection, missing privacy policy, or inadequate data protection.
5. **Guideline 3.1.1 -- Business: In-App Purchase**: Using non-IAP payment methods for digital goods/services.
6. **Guideline 4.2 -- Design: Minimum Functionality**: Apps that are too simple, glorified websites, or provide little value.
7. **Guideline 5.1.2 -- Legal: Data Use and Sharing**: Sharing data with third parties without user consent.
8. **Guideline 1.2 -- Safety: User Generated Content**: Missing content moderation, reporting, and blocking features for UGC.
9. **Guideline 2.5.1 -- Performance: Software Requirements**: Using deprecated APIs, private frameworks, or unsupported technologies.
10. **Guideline 4.3 -- Design: Spam**: Duplicate apps, reskinned templates, or apps with overlapping functionality from the same developer.

### Responding to Rejections
- Review the rejection message in App Store Connect (under "Resolution Center").
- Address each specific issue mentioned.
- If the rejection is unclear, reply in the Resolution Center with a polite request for clarification.
- Include detailed notes explaining how the issue was resolved.
- Provide demo credentials if the reviewer could not access features.
- Attach screenshots or videos demonstrating the fix.
- Resubmit via a new build upload.

### Expedited Reviews
- Available via the "Contact Us" form in App Store Connect or the Resolution Center.
- Valid reasons: critical security fix, time-sensitive event, legal compliance.
- Not guaranteed -- Apple reviews the request and may decline.
- Typically processed within 24 hours if approved.

### App Review Board Appeals
- If you disagree with a rejection and resolution attempts fail, submit an appeal.
- Go to App Store Connect > Resolution Center > Appeal.
- Provide a detailed explanation of why your app complies with the guidelines.
- The App Review Board is a separate team from the initial reviewers.
- Appeals typically take 3-5 business days.

---

## 5. Human Interface Guidelines (HIG)

### Key Principles
1. **Clarity**: Text is legible at every size. Icons are precise and lucid. Adornments are subtle and appropriate. Function motivates design.
2. **Deference**: Content is paramount. The UI helps people understand and interact with content but never competes with it.
3. **Depth**: Visual layers and realistic motion convey hierarchy, impart vitality, and facilitate understanding.

### Platform Patterns iOS Apps Must Follow
- **Tab bar navigation** for top-level sections (up to 5 tabs). Don't use a hamburger menu as the primary navigation on iOS.
- **Navigation bars** with back buttons for hierarchical content. Never override the system back gesture.
- **Large titles** for top-level views (scrolls to standard size as the user scrolls down).
- **Pull to refresh** for content that updates from a server.
- **Swipe actions** on list rows for common actions (delete, archive, etc.).
- **Context menus** (long press) for secondary actions on elements.
- **Safe area insets**: Content must respect the notch, Dynamic Island, home indicator, and status bar.

### Typography
- Use **SF Pro** (system font) or custom fonts that support Dynamic Type.
- Support all Dynamic Type sizes, including accessibility sizes (AX1-AX5).
- Minimum body text size: 17pt at the default Dynamic Type setting.
- Use semantic text styles (`.body`, `.headline`, `.caption`) rather than fixed sizes.

### Color and Dark Mode
- Support both Light and Dark appearance modes.
- Use semantic/system colors (`UIColor.label`, `UIColor.systemBackground`) that automatically adapt.
- Ensure sufficient color contrast (WCAG AA minimum: 4.5:1 for body text, 3:1 for large text).
- Don't rely solely on color to convey information (accessibility for color blindness).

### Accessibility
- All interactive elements must be accessible via VoiceOver.
- Provide meaningful accessibility labels for images, icons, and custom controls.
- Support Dynamic Type for all text content.
- Respect the "Reduce Motion" preference (avoid gratuitous animations).
- Respect the "Reduce Transparency" preference.
- Touch targets must be at least 44x44 points.

### Gestures
- Never override standard system gestures (back swipe, home indicator swipe, notification center swipe).
- Custom gestures should be discoverable and provide visual feedback.
- All gesture-based actions must have an alternative non-gesture method of access.

### Notification UX
- Request notification permission in context (not on first launch).
- Explain the value of notifications before showing the system prompt.
- Use provisional notifications ("Deliver Quietly") for non-critical content.
- Group notifications by topic or conversation.
- Make notifications actionable (notification actions, inline replies).

### Permission Request Patterns
- **Never** request permissions on first launch with no context.
- Show a pre-permission screen explaining why the permission is needed and what value it provides.
- Request permissions at the moment they are needed (e.g., camera permission when the user taps "Scan").
- Handle denied permissions gracefully with clear messaging about how to enable them in Settings.

---

## 6. App Privacy & Compliance

### Privacy Nutrition Labels
App Store Connect requires you to declare all data your app collects. Categories include:
- Contact Info, Health & Fitness, Financial Info, Location, Contacts, User Content, Browsing History, Search History, Identifiers, Usage Data, Diagnostics, Other Data.

For each data type, declare:
- **Purpose**: App Functionality, Analytics, Product Personalization, Third-Party Advertising, Developer's Advertising or Marketing, Other.
- **Linked to Identity**: Whether the data is associated with the user's account or identity.
- **Tracking**: Whether the data is used for tracking across apps/websites owned by other companies.

### App Tracking Transparency (ATT)
- Required if your app collects data for tracking purposes (e.g., IDFA, cross-app tracking).
- Show the ATT prompt (`ATTrackingManager.requestTrackingAuthorization`) before collecting tracking data.
- The `NSUserTrackingUsageDescription` Info.plist key must explain why tracking is needed.
- If the user denies tracking, you must not collect the IDFA or perform cross-app tracking.

### Privacy Manifests
- Since Spring 2024, Apple requires privacy manifest files (`PrivacyInfo.xcprivacy`) for apps and SDKs.
- The manifest declares: required reason APIs used, tracking domains, data collection types.
- Third-party SDKs must include their own privacy manifests. Check with SDK vendors.
- Required reason APIs include: `UserDefaults`, `fileSystemAccess`, `NSProcessInfo.systemUptime`, `disk_space`, and others that can be used for fingerprinting.

### Export Compliance
- If your app uses encryption (including HTTPS, standard libraries), you must declare it.
- Most apps using only standard HTTPS qualify for an exemption (ECCN 5D992).
- Set `ITSEncryptionExportComplianceCode` in Info.plist if you have an approved ECCN.
- Answer the export compliance questionnaire in App Store Connect for each new version.

### Age Ratings
- Complete the age rating questionnaire in App Store Connect. Topics include: violence, sexual content, profanity, drugs, gambling, horror, medical info.
- The questionnaire determines the age rating (4+, 9+, 12+, 17+).
- Be accurate -- an incorrect age rating can lead to rejection or removal.
- Apps rated 17+ may have reduced visibility on the App Store.

### GDPR/CCPA Implications
- Include a privacy policy URL (required by App Store Connect).
- Provide a mechanism for users to request data deletion (required since 2022).
- If you process EU user data, ensure GDPR compliance (consent, data portability, right to erasure).
- For California users, comply with CCPA/CPRA (disclosure of data sale, opt-out, right to know).

---

## 7. Phased Release

### How It Works
After approval, you can release the update gradually over 7 days:

| Day | Percentage of Users |
|-----|-------------------|
| 1   | 1% |
| 2   | 2% |
| 3   | 5% |
| 4   | 10% |
| 5   | 20% |
| 6   | 50% |
| 7   | 100% |

- Users who manually check for updates always get the latest version (phased release only affects automatic updates).
- You can **pause** the rollout at any time if issues are detected.
- You can **resume** a paused rollout.
- You can **release to all users** immediately at any point during the phased rollout.
- Phased release is optional and can be enabled per-version in App Store Connect.

### Monitoring During Rollout
- Watch crash rates in Xcode Organizer and third-party crash reporting (Sentry, Firebase Crashlytics).
- Monitor user reviews for the new version.
- Check backend metrics for unusual patterns.
- If crash rate exceeds your threshold, pause the rollout, investigate, and submit a fix.

---

## 8. Post-Launch

### Monitoring Reviews
- Check App Store Connect > App Analytics > Ratings and Reviews regularly.
- Respond to user reviews directly in App Store Connect (public responses).
- Negative reviews about crashes often indicate device-specific or OS-version-specific issues.
- Use review sentiment as a signal for prioritizing bug fixes and feature requests.

### Crash Reports
- **Xcode Organizer**: View crash reports, energy reports, and disk write reports from real users.
- **Third-party tools**: Sentry, Firebase Crashlytics, Bugsnag provide more granular crash analytics.
- Symbolicate crash reports using the dSYM files from your archive.
- Prioritize crashes by frequency and user impact.

### App Analytics
Available in App Store Connect:
- **Impressions**: How many times your app was viewed on the App Store.
- **Product Page Views**: How many users visited your full product page.
- **App Units**: Downloads (new installs).
- **Re-downloads**: Users who previously had the app re-installing it.
- **Updates**: Users updating to a new version.
- **Sessions**: App usage frequency.
- **Retention**: Day 1, Day 7, Day 28 retention rates.
- **Crashes**: Crash count and crash rate per device/OS.
- **Proceeds**: Revenue from in-app purchases and subscriptions.

### Responding to User Reviews
- Be professional and empathetic.
- Acknowledge the issue and explain what you are doing about it.
- Avoid revealing internal details or making promises about specific timelines.
- If a review describes a bug, try to reproduce it and fix it in the next release.
- Responding to reviews can change negative impressions and shows active maintenance.
- Reviews with developer responses may be updated by the user to a higher rating.

### Version Update Strategy
- Submit updates regularly (every 2-4 weeks) to show active development.
- Include meaningful "What's New" text that highlights user-facing changes.
- Fix critical bugs within 1-2 days using expedited review if necessary.
- Use phased release for significant updates to catch issues early.
- Monitor the rollout for 24-48 hours before releasing to 100%.
