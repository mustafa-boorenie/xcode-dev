# Firebase & Sentry Deep Reference Guide

Complete reference for integrating Firebase (Crashlytics, Push Notifications, Analytics) and Sentry (Error Tracking, Performance) into iOS, React Native, and Expo apps.

---

# Firebase

## Crashlytics

### Setup

**React Native / Expo:**
```bash
npm install @react-native-firebase/app @react-native-firebase/crashlytics
cd ios && pod install
```

For Expo, add to `app.json`:
```json
{
  "plugins": [
    "@react-native-firebase/app",
    "@react-native-firebase/crashlytics"
  ]
}
```

**Native Swift:**
```swift
// SPM: https://github.com/firebase/firebase-ios-sdk.git
// Select FirebaseCrashlytics product

import FirebaseCrashlytics
// In AppDelegate:
FirebaseApp.configure()
```

### GoogleService-Info.plist
1. Download from Firebase Console > Project Settings > Your Apps > iOS.
2. Add to Xcode project root, ensuring it is included in the main app target.
3. The bundle ID in the plist must match your app's bundle ID exactly.

**Common mistake:** Adding the plist to the project navigator without adding it to the target's "Copy Bundle Resources" build phase.

### dSYM Upload
Crashlytics needs dSYM files to symbolicate native crashes.

**Automatic (Build Phase Script):**
Add a "Run Script" build phase after "Compile Sources":
```bash
"${PODS_ROOT}/FirebaseCrashlytics/run"
```
With input files:
```
${DWARF_DSYM_FOLDER_PATH}/${DWARF_DSYM_FILE_NAME}/Contents/Resources/DWARF/${TARGET_NAME}
$(SRCROOT)/$(BUILT_PRODUCTS_DIR)/$(INFOPLIST_PATH)
```

**Manual Upload:**
```bash
firebase crashlytics:symbols:upload --app=YOUR_APP_ID path/to/dSYMs
```

**Bitcode-enabled apps:** Download dSYMs from App Store Connect (Activity > Build > Download dSYM) and upload manually, since Xcode-generated dSYMs are replaced during App Store processing.

### Crash Grouping
Crashlytics groups crashes by stack trace. To improve grouping:

```typescript
// Custom keys for context
crashlytics().setAttribute('user_tier', 'pro');
crashlytics().setAttribute('screen', 'camera');

// Custom log lines (appear in crash report timeline)
crashlytics().log('Starting skin analysis');

// Non-fatal error recording
crashlytics().recordError(new Error('Analysis timeout'));
```

### Custom Keys and Logs
```typescript
import crashlytics from '@react-native-firebase/crashlytics';

// Set user identifier (hashed, not PII)
crashlytics().setUserId(hashedUserId);

// Key-value pairs (up to 64 keys, values up to 1024 chars)
crashlytics().setAttribute('subscription_active', 'true');
crashlytics().setAttributes({
  scan_count: '15',
  last_scan_date: '2026-03-19',
});

// Log messages (circular buffer, last ~64KB kept)
crashlytics().log('User opened camera');
crashlytics().log(`Processing photo: ${photoSize} bytes`);
```

### Common Issues

**Crashes not appearing in dashboard:**
- dSYMs not uploaded. Check Firebase Console > Crashlytics > "Missing dSYMs" alert.
- Crashlytics batches crashes and uploads on next app launch, not immediately.
- In debug mode, crashes may be caught by the debugger before Crashlytics can record them. Test in release mode.
- New apps: first crash report can take up to 24 hours to appear.

**"Default app has not been configured yet":**
- `GoogleService-Info.plist` is not in the main target or has wrong bundle ID.
- `FirebaseApp.configure()` (Swift) or `@react-native-firebase/app` not initialized before other Firebase modules.

**Crash-free users showing 0%:**
- Crashlytics needs real user sessions to calculate crash-free rate. Simulator sessions may not count.
- Ensure `crashlytics().setCrashlyticsCollectionEnabled(true)` is called (it's true by default).

---

## Push Notifications (FCM)

### APNs Configuration
1. In Apple Developer Portal, create an APNs Key (recommended over certificate):
   - Certificates, Identifiers & Profiles > Keys > Create Key
   - Enable "Apple Push Notifications service (APNs)"
   - Download the `.p8` file (you can only download it once)
2. In Firebase Console > Project Settings > Cloud Messaging:
   - Under "Apple app configuration", upload the APNs key
   - Enter Key ID and Team ID

### Setup

**React Native:**
```bash
npm install @react-native-firebase/app @react-native-firebase/messaging
cd ios && pod install
```

**Native Swift:**
```swift
import FirebaseMessaging

// In AppDelegate
UNUserNotificationCenter.current().delegate = self
Messaging.messaging().delegate = self

// Request permission
UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .sound, .badge]) { granted, error in
    // Handle result
}
application.registerForRemoteNotifications()

// Get FCM token
func messaging(_ messaging: Messaging, didReceiveRegistrationToken fcmToken: String?) {
    // Send token to your server
}
```

### Notification Handling

**Foreground (app is open):**
```typescript
import messaging from '@react-native-firebase/messaging';

messaging().onMessage(async remoteMessage => {
  // Show local notification or in-app banner
  // By default, FCM does NOT show notifications when app is in foreground
});
```

**Background (app is in background):**
```typescript
messaging().setBackgroundMessageHandler(async remoteMessage => {
  // Handle data-only messages
  // Do NOT update UI here (app is not visible)
});
```

**Quit state (app was terminated):**
```typescript
// Check if app was opened from a notification
const initialNotification = await messaging().getInitialNotification();
if (initialNotification) {
  // Navigate to relevant screen
}
```

### Common Issues

**Notifications not received:**
- APNs key not uploaded to Firebase Console, or wrong Team ID / Key ID.
- Device token not registered: ensure `application.registerForRemoteNotifications()` is called.
- Background modes not enabled: Xcode > Target > Signing & Capabilities > Background Modes > Remote notifications.
- Push Notifications capability not added to the App ID in Apple Developer Portal.
- Simulator: push notifications only work on physical devices (or iOS 16+ simulators with limitations).

**Notifications received but not displayed:**
- Foreground messages are not displayed by default. You must show a local notification or custom UI.
- Notification payload missing `notification` key (data-only messages are silent).
- Notification content (title/body) is empty.

**"APNs token has not been set yet":**
- `registerForRemoteNotifications()` not called, or called before permission was granted.
- Running on simulator (no APNs support on older simulators).

**Duplicate notifications:**
- Multiple FCM token registrations (e.g., calling `getToken()` multiple times and sending to server each time).
- Both APNs and FCM delivering the same notification (ensure your server uses only FCM, not raw APNs).

---

## Analytics

### Event Logging
```typescript
import analytics from '@react-native-firebase/analytics';

// Standard events
await analytics().logEvent('scan_completed', {
  signal_count: 5,
  processing_time: 3200,
});

// Screen tracking
await analytics().logScreenView({
  screen_name: 'Paywall',
  screen_class: 'PaywallScreen',
});
```

### User Properties
```typescript
await analytics().setUserId(userId);
await analytics().setUserProperty('subscription_tier', 'pro');
```

### Common Issues

**Events not appearing in dashboard:**
- Firebase Analytics has a ~1 hour delay for event processing. Use DebugView for real-time testing.
- Enable debug mode: `adb shell setprop debug.firebase.analytics.app com.your.app` (Android) or launch with `-FIRDebugEnabled` argument (iOS).

**Event parameter limits:**
- Event name: max 40 characters, alphanumeric + underscores.
- Parameters: max 25 custom parameters per event, keys max 40 chars, values max 100 chars.
- Exceeding limits silently drops parameters.

---

## Firebase SDK Conflicts

Firebase uses gRPC internally, which can conflict with other SDKs.

**gRPC version conflicts:**
Add to `Podfile`:
```ruby
pod 'gRPC-C++', :modular_headers => true
pod 'gRPC-Core', :modular_headers => true
```

**Multiple Firebase products:**
Always use matching versions of all `@react-native-firebase/*` packages. Mismatched versions cause cryptic native crashes.

**Firebase + Sentry conflict:**
Both SDKs hook into crash handling. Initialize Sentry first, then Firebase Crashlytics. Sentry's `beforeSend` can filter out Firebase-internal errors.

---

# Sentry

## Installation

### React Native / Expo
```bash
# Expo managed
npx expo install @sentry/react-native

# Bare RN (with wizard for automatic setup)
npm install @sentry/react-native
npx @sentry/wizard@latest -i reactNative
```

The wizard automatically:
- Adds the Sentry Gradle plugin (Android)
- Adds the Sentry build phase for source map upload (iOS)
- Creates `sentry.properties` with auth token and org/project info

For Expo, add to `app.json`:
```json
{
  "plugins": [
    ["@sentry/react-native/expo", {
      "organization": "your-org",
      "project": "your-project"
    }]
  ]
}
```

### Native Swift (SPM)
Add package: `https://github.com/getsentry/sentry-cocoa.git`

```swift
import Sentry

SentrySDK.start { options in
    options.dsn = "https://xxxxx@sentry.io/xxxxx"
    options.environment = "production"
    options.tracesSampleRate = 0.2
    options.enableAutoPerformanceTracing = true
}
```

---

## Configuration

### React Native Initialization
```typescript
import * as Sentry from '@sentry/react-native';

Sentry.init({
  dsn: 'https://xxxxx@sentry.io/xxxxx',
  environment: __DEV__ ? 'development' : 'production',
  release: `com.glowlytics.app@${version}+${buildNumber}`,
  dist: buildNumber,
  tracesSampleRate: 0.2, // 20% of transactions
  enableAutoSessionTracking: true,
  attachStacktrace: true,
  // Filter out known non-actionable errors
  beforeSend(event) {
    if (event.exception?.values?.[0]?.value?.includes('Network request failed')) {
      return null; // Drop network errors
    }
    return event;
  },
});
```

### Wrap Root Component
```typescript
export default Sentry.wrap(App);
```
This adds an error boundary and automatic performance instrumentation.

---

## Source Maps Upload

Source maps are critical for readable JS stack traces in production.

### Automatic (Build Phase / EAS Build)
The Sentry wizard or Expo config plugin configures automatic upload during builds.

### Manual Upload
```bash
# Upload source maps for a specific release
npx sentry-cli react-native appcenter \
  --release-name "com.glowlytics.app@1.0.0+42" \
  --dist "42" \
  --sourcemap-output ./sourcemaps

# Or upload directly
npx sentry-cli sourcemaps upload \
  --release "com.glowlytics.app@1.0.0+42" \
  --dist "42" \
  ./sourcemaps
```

### Key Requirement
The `release` and `dist` values at upload time must exactly match the values set in `Sentry.init()` at runtime. Any mismatch causes source maps to not apply, and you see minified stack traces.

---

## Native Crash Symbolication

### dSYM Upload
Native iOS crashes (ObjC/Swift) require dSYM files for symbolication.

**Automatic (Build Phase):**
The Sentry wizard adds a build phase that runs:
```bash
sentry-cli debug-files upload --include-sources PATH_TO_DSYMS
```

**Manual Upload:**
```bash
sentry-cli debug-files upload \
  --org your-org \
  --project your-project \
  path/to/dSYMs/
```

**Bitcode builds:** Download dSYMs from App Store Connect and upload to Sentry, same as Firebase Crashlytics.

---

## Performance Monitoring

### Transactions and Spans
```typescript
// Automatic: navigation transactions (React Navigation integration)
const routingInstrumentation = new Sentry.ReactNavigationInstrumentation();

Sentry.init({
  integrations: [
    new Sentry.ReactNativeTracing({
      routingInstrumentation,
    }),
  ],
});

// Manual transaction
const transaction = Sentry.startTransaction({
  name: 'skin-analysis',
  op: 'task',
});

const span = transaction.startChild({
  op: 'http.request',
  description: 'POST /api/vision/analyze',
});

// ... do work ...

span.finish();
transaction.finish();
```

### Automatic Instrumentation
With `ReactNativeTracing`, Sentry automatically traces:
- Screen navigation (React Navigation)
- HTTP requests (`fetch` and `XMLHttpRequest`)
- App start time
- Slow and frozen frames

---

## Common Issues and Solutions

### 1. Source Maps Not Matching

**Symptoms:** Stack traces show minified variable names like `e`, `t`, `n` instead of original source.

**Diagnosis:**
- In Sentry, click on an event and look for "Source Maps" processing note.
- Check if `release` and `dist` match between upload and runtime.
- Look for "Missing source maps" or "Source map not found" warnings.

**Fix:**
1. Ensure `release` format matches: `${bundleId}@${version}+${buildNumber}`.
2. Ensure `dist` matches the build number.
3. Re-upload source maps with correct release/dist values.
4. Verify source maps are uploaded: `sentry-cli releases files YOUR_RELEASE list`.

**Prevention:** Automate source map upload in CI/CD. Never manually set release/dist -- derive from `app.json` or `Info.plist`.

### 2. Breadcrumbs Missing

**Symptoms:** Error events show no breadcrumbs (navigation, user actions, console logs).

**Diagnosis:** Default integrations may have been overridden.

**Fix:**
```typescript
Sentry.init({
  // Don't override defaultIntegrations unless necessary
  integrations: (defaultIntegrations) => [
    ...defaultIntegrations,
    // Add custom integrations here
  ],
  enableAutoSessionTracking: true,
  attachStacktrace: true,
});
```

Add manual breadcrumbs for important actions:
```typescript
Sentry.addBreadcrumb({
  category: 'scan',
  message: 'User started skin scan',
  level: 'info',
});
```

### 3. PII in Error Reports

**Symptoms:** User emails, tokens, or personal data appearing in Sentry events.

**Fix:**
```typescript
Sentry.init({
  sendDefaultPii: false, // Default is false
  beforeSend(event) {
    // Scrub sensitive data
    if (event.request?.headers) {
      delete event.request.headers['Authorization'];
    }
    if (event.user) {
      delete event.user.email;
      delete event.user.ip_address;
    }
    return event;
  },
  beforeBreadcrumb(breadcrumb) {
    // Scrub sensitive breadcrumb data
    if (breadcrumb.category === 'fetch' && breadcrumb.data?.url?.includes('/auth')) {
      breadcrumb.data.body = '[REDACTED]';
    }
    return breadcrumb;
  },
});
```

### 4. Too Many Events / Rate Limiting

**Symptoms:** Sentry quota exhausted or events being rate-limited.

**Fix:**
```typescript
Sentry.init({
  sampleRate: 0.5, // Only send 50% of error events
  tracesSampleRate: 0.1, // Only trace 10% of transactions
  beforeSend(event) {
    // Filter out known non-actionable errors
    const message = event.exception?.values?.[0]?.value || '';
    if (message.includes('Network request failed')) return null;
    if (message.includes('AbortError')) return null;
    return event;
  },
});
```

### 5. Sentry + Firebase Crashlytics Conflict

**Symptoms:** Some crashes reported in one system but not the other, or crash handlers interfering.

**Fix:**
- Initialize Sentry first, then Firebase Crashlytics.
- Sentry captures both JS and native crashes. Crashlytics captures only native crashes.
- For React Native, Sentry is generally sufficient alone. If you need both:
  ```typescript
  // Initialize Sentry first
  Sentry.init({ dsn: '...' });
  // Then Firebase
  crashlytics().setCrashlyticsCollectionEnabled(true);
  ```

### 6. Events Not Sending in Development

**Symptoms:** Events work in production but not in development/debug mode.

**Diagnosis:** By default, `__DEV__` mode may interfere with Sentry's error capture (React Native's LogBox catches errors first).

**Fix:**
```typescript
Sentry.init({
  dsn: '...',
  // Enable in development for testing
  enableInExpoDevelopment: true, // Expo-specific
  debug: true, // Logs Sentry actions to console
});
```

---

## Version Compatibility

| SDK Version | Min RN Version | Min iOS Target | Notes |
|-------------|---------------|----------------|-------|
| @sentry/react-native 6.x | 0.73+ | 13.0 | Latest, performance v2 |
| @sentry/react-native 5.x | 0.65+ | 11.0 | Stable, widely used |
| @react-native-firebase/* 20.x | 0.73+ | 13.0 | Latest |
| @react-native-firebase/* 18.x | 0.71+ | 12.0 | Stable |

---

## SDK Initialization Order (Recommended)

When using both Firebase and Sentry in the same app:

1. **Sentry** -- Initialize first to capture all subsequent errors, including from other SDK initialization.
2. **Firebase App** -- Core Firebase initialization (`FirebaseApp.configure()` or `@react-native-firebase/app` auto-init).
3. **Firebase Crashlytics** -- After core Firebase is ready.
4. **Firebase Analytics** -- Can be initialized at any point after core Firebase.
5. **Firebase Messaging** -- After analytics, request notification permission during onboarding (not at launch).
