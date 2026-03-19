---
name: ios-sdk-ecosystem
description: >
  This skill should be used when the user asks about integrating third-party SDKs into iOS, React
  Native, or Expo apps. Covers RevenueCat (paywalls, subscriptions, error codes), PostHog (analytics,
  feature flags, session replay), Clerk (auth), Firebase (Crashlytics, push notifications, analytics),
  Sentry (error tracking, source maps), Stripe, OneSignal, Amplitude, Segment, Mixpanel, Auth0,
  Supabase, and Expo Updates. Relevant when the user mentions SDK setup, configuration errors,
  version compatibility, or common integration gotchas.
version: 1.0.0
---

# iOS SDK Ecosystem Guide

This skill covers SDK integration patterns across the iOS, React Native, and Expo ecosystems. It provides installation steps, configuration guidance, common error resolution, and version compatibility notes for the most widely used mobile SDKs.

For deep-dive references on specific SDKs, see the `references/` directory.

---

## Tier 1 SDKs — Full Coverage

### RevenueCat (In-App Purchases & Subscriptions)

**What it does:** Wraps StoreKit and Google Play Billing into a unified subscription management layer. Handles receipt validation, entitlement checking, subscription lifecycle events, and analytics. Use it when you need subscriptions, consumables, or any IAP without building your own receipt validation server.

**Installation:**
- **Expo (managed):** `npx expo install react-native-purchases react-native-purchases-ui` — requires a config plugin or custom dev client since StoreKit native modules are needed.
- **Bare RN:** `npm install react-native-purchases react-native-purchases-ui && cd ios && pod install`
- **Native Swift:** Add `RevenueCat` via SPM (`https://github.com/RevenueCat/purchases-ios.git`)

**Key Configuration:**
1. Call `Purchases.configure({ apiKey })` exactly once, at app startup (before any UI renders).
2. Use the **platform-specific** API key (Apple key for iOS, Google key for Android). Using the wrong platform key is a silent failure.
3. Set `appUserID` after authentication to link purchases to your user system.
4. Configure offerings, packages, and entitlements in the RevenueCat dashboard before testing.

**Top 5 FAQs / Common Issues:**
1. **Error 23 (CONFIGURATION_ERROR):** SDK already configured. Guard `configure()` with a flag or catch and silence this error.
2. **Products return empty:** Ensure Paid Applications agreement is signed in App Store Connect, products are in "Ready to Submit" or "Approved" state, and you are using the correct API key.
3. **Sandbox purchases fail silently:** Sign into a Sandbox Apple ID under Settings > App Store (not your real Apple ID).
4. **Entitlement not granted after purchase:** Check that the product is attached to a package, the package is in an offering, and the offering is set as current.
5. **RevenueCatUI.Paywall shows blank:** The current offering must have at least one package with a valid product. Test in sandbox with StoreKit configuration file.

**Error Codes:** See `references/revenuecat-guide.md` for complete error code reference (Error 0 through Error 25).

**Version Compatibility:**
- `react-native-purchases` v8+ requires RN 0.72+. v7.x supports RN 0.68+.
- `react-native-purchases-ui` v9.12+ requires `react-native-purchases` v8+.
- iOS deployment target must be 13.0+ (v8) or 11.0+ (v7).

---

### PostHog (Product Analytics & Feature Flags)

**What it does:** Product analytics with event tracking, feature flags, session replay, A/B testing, and user identification. Use it for understanding user behavior, gating features, and running experiments.

**Installation:**
- **Expo/RN:** `npx expo install posthog-react-native` (or `npm install posthog-react-native`)
- **Native Swift:** Add `PostHog` via SPM or CocoaPods (`pod 'PostHog'`)

**Key Configuration:**
1. Wrap your app in `<PostHogProvider apiKey={key} options={{ host }}>`.
2. Set `host` to your PostHog instance URL (default: `https://us.i.posthog.com` or `https://eu.i.posthog.com`).
3. Call `posthog.identify(userId)` after authentication.
4. All calls are no-ops when the API key is empty, making it safe to omit in development.

**Top 5 FAQs / Common Issues:**
1. **Events not appearing in dashboard:** Check API key correctness, host URL, and flush interval. Events batch by default; call `posthog.flush()` to force.
2. **Feature flags returning null:** Flags load asynchronously. Use `onFeatureFlags` callback or `posthog.reloadFeatureFlags()` before checking.
3. **Session replay shows blank screens:** Privacy masking is aggressive by default. Configure `sessionReplayConfig` to unmask specific views.
4. **High event volume warnings:** Use `posthog.optOut()` for internal users, or configure sampling.
5. **Identify not linking events:** Call `identify` before `capture`. Anonymous events before identification are linked via `distinct_id`.

**Error Codes:** PostHog is fire-and-forget; errors are logged but do not throw. Check device logs for `[PostHog]` prefixed warnings.

**Version Compatibility:**
- `posthog-react-native` v3+ requires RN 0.71+. v2.x supports RN 0.64+.
- Session replay requires `posthog-react-native` v3.2+.
- iOS deployment target: 13.0+.

---

### Clerk (Authentication)

**What it does:** Drop-in authentication with email/password, OAuth (Apple, Google), MFA, and user management. Provides React hooks and pre-built UI components. Use it when you need auth without building a custom identity server.

**Installation:**
- **Expo:** `npx expo install @clerk/clerk-expo` — requires `expo-secure-store` for token caching.
- **Bare RN:** `npm install @clerk/clerk-expo expo-secure-store && cd ios && pod install`
- **Native Swift:** Use Clerk's REST API or web SDK in a WKWebView (no native Swift SDK).

**Key Configuration:**
1. Wrap your app in `<ClerkProvider publishableKey={key} tokenCache={tokenCache}>`.
2. Build a `tokenCache` using `expo-secure-store` (`getToken`/`saveToken`/`clearToken`).
3. Use `useAuth()` for session state, `useUser()` for user data, `useSignIn()`/`useSignUp()` for auth flows.
4. For backend auth, pass `getToken()` as a Bearer token; verify with Clerk's JWT verification or JWKS endpoint.

**Top 5 FAQs / Common Issues:**
1. **"Clerk has not been loaded yet":** Ensure `ClerkProvider` wraps all components that use Clerk hooks.
2. **OAuth redirect fails:** Configure `expo-auth-session` redirect URI in Clerk dashboard. Use `useOAuth` hook with `startOAuthFlow`.
3. **Token cache errors on Android:** `expo-secure-store` has size limits. Ensure tokens are not excessively large.
4. **Session lost on app restart:** Verify `tokenCache` is correctly implemented and `expo-secure-store` is installed.
5. **Sign-up email verification loop:** Ensure you call `signUp.prepareEmailAddressVerification()` then `signUp.attemptEmailAddressVerification({ code })` in sequence.

**Version Compatibility:**
- `@clerk/clerk-expo` v2 requires Expo SDK 51+ and RN 0.73+.
- v1.x supports Expo SDK 48+ and RN 0.71+.

---

### Firebase (Crashlytics, Push Notifications, Analytics)

**What it does:** Suite of backend services including crash reporting (Crashlytics), push notifications (FCM), analytics, remote config, and more. Use individual modules as needed.

**Installation:**
- **Expo:** Use `@react-native-firebase/*` packages with config plugins. Requires custom dev client (`npx expo prebuild`).
- **Bare RN:** `npm install @react-native-firebase/app @react-native-firebase/crashlytics && cd ios && pod install`
- **Native Swift:** Add via SPM (`https://github.com/firebase/firebase-ios-sdk.git`)

**Key Configuration:**
1. Download `GoogleService-Info.plist` from Firebase Console and add to Xcode project (must be in the main target).
2. For Expo, use `expo-build-properties` to set `GoogleService-Info.plist` path in `app.json`.
3. Initialize Firebase before any other Firebase calls (RN: happens automatically; Swift: `FirebaseApp.configure()`).
4. For Crashlytics: enable dSYM upload in build phases. For push: configure APNs key in Firebase Console.

**Top 5 FAQs / Common Issues:**
1. **Crashes not appearing:** dSYMs not uploaded. Add Firebase Crashlytics run script build phase or use `firebase crashlytics:symbols:upload`.
2. **Push notifications not received:** APNs key/certificate not configured in Firebase Console, or `application:didRegisterForRemoteNotificationsWithDeviceToken:` not forwarding token.
3. **"Default app has not been configured yet":** `GoogleService-Info.plist` missing from target or wrong bundle ID.
4. **Firebase conflicts with other SDKs:** gRPC version conflicts. Use `pod 'gRPC-C++', :modular_headers => true` workaround.
5. **Analytics events delayed:** Events batch and upload at intervals. Force upload with `Analytics.logEvent` followed by app backgrounding in debug.

**Error Codes & Version Notes:** See `references/firebase-sentry-guide.md` for detailed Crashlytics and FCM troubleshooting.

---

### Sentry (Error Tracking & Performance)

**What it does:** Real-time error tracking, performance monitoring, and release health for React Native and native iOS. Captures JS exceptions, native crashes, breadcrumbs, and transaction traces.

**Installation:**
- **Expo:** `npx expo install @sentry/react-native` — requires config plugin and custom dev client.
- **Bare RN:** `npm install @sentry/react-native && npx @sentry/wizard@latest -i reactNative`
- **Native Swift:** Add `Sentry` via SPM (`https://github.com/getsentry/sentry-cocoa.git`)

**Key Configuration:**
1. Call `Sentry.init({ dsn, environment, release })` at app entry point.
2. Wrap root component with `Sentry.wrap()` for automatic error boundary and performance instrumentation.
3. Upload source maps: `npx sentry-cli react-native appcenter` or configure in `metro.config.js`.
4. Upload dSYMs for native crash symbolication.

**Top 5 FAQs / Common Issues:**
1. **Source maps not matching:** Bundle version or release name mismatch. Ensure `release` and `dist` match between upload and runtime.
2. **Native crashes unsymbolicated:** dSYMs not uploaded. Use `sentry-cli debug-files upload` or Xcode build phase.
3. **Breadcrumbs missing:** Default integrations may be disabled. Check `defaultIntegrations` and `integrations` config.
4. **PII in error reports:** Configure `beforeSend` callback to scrub sensitive data. Use `sendDefaultPii: false`.
5. **Performance transactions not appearing:** Enable `tracesSampleRate` (e.g., `0.2` for 20% sampling).

**Version Compatibility:**
- `@sentry/react-native` v6+ requires RN 0.73+. v5.x supports RN 0.65+.
- iOS deployment target: 13.0+ (v6) or 11.0+ (v5).

---

## Tier 2 SDKs — Setup & Common Errors

### Stripe (Payments)

**Description:** Payment processing for one-time charges, subscriptions, and payment sheets. `@stripe/stripe-react-native` provides a pre-built payment sheet and card input components.

**Installation:** `npm install @stripe/stripe-react-native && cd ios && pod install`. For Expo, use the config plugin.

**Setup Gotchas:**
- Must call `initStripe({ publishableKey, merchantIdentifier })` before presenting payment sheet.
- Apple Pay requires the Apple Pay capability in Xcode and a valid merchant ID.
- `StripeProvider` must wrap your app.

**Common Errors:**
1. **"No such PaymentIntent":** Client secret is invalid or expired. Generate a new one server-side.
2. **Apple Pay sheet not appearing:** Merchant ID not configured, or device not set up for Apple Pay.
3. **"StripeModule is not defined":** Native module not linked. Run `pod install` and rebuild.

### OneSignal (Push Notifications)

**Description:** Push notification delivery and management with segmentation, A/B testing, and analytics. Alternative to raw APNs/FCM.

**Installation:** `npm install react-native-onesignal && cd ios && pod install`. For Expo, use `onesignal-expo-plugin`.

**Setup Gotchas:**
- Requires APNs key (p8) or certificate (p12) uploaded to OneSignal dashboard.
- Call `OneSignal.initialize(appId)` at app startup.
- Notification permission must be requested separately: `OneSignal.Notifications.requestPermission(true)`.

**Common Errors:**
1. **Notifications not received:** APNs key not uploaded or wrong team ID in OneSignal.
2. **"OneSignal requires a valid app ID":** App ID is null or empty string.
3. **Duplicate notifications:** Multiple `initialize()` calls or multiple push SDKs registered.

### Amplitude (Analytics)

**Description:** Product analytics with user tracking, cohorts, and behavioral analysis. More enterprise-focused than PostHog.

**Installation:** `npm install @amplitude/analytics-react-native && cd ios && pod install`.

**Setup Gotchas:**
- Call `init(apiKey)` once at startup. Subsequent calls are ignored.
- Use `setUserId()` after auth, `identify()` for user properties.

**Common Errors:**
1. **Events not appearing:** Wrong API key or data region (US vs EU).
2. **"Amplitude not initialized":** `init()` not called before `track()`.
3. **User merge issues:** Anonymous ID not properly aliased to authenticated ID.

### Segment (Customer Data Platform)

**Description:** Routes analytics events to multiple downstream tools (Mixpanel, Amplitude, etc.) via a single SDK.

**Installation:** `npm install @segment/analytics-react-native && cd ios && pod install`.

**Setup Gotchas:**
- Create a React Native source in Segment dashboard to get the write key.
- Device-mode destinations require separate packages (e.g., `@segment/analytics-react-native-firebase`).

**Common Errors:**
1. **Events not reaching destinations:** Destination not enabled in Segment dashboard or wrong write key.
2. **Missing device-mode events:** Cloud-mode doesn't forward all event types. Install device-mode integration.
3. **"Analytics not ready":** `await analytics.setup(writeKey)` must resolve before tracking.

### Mixpanel (Analytics)

**Description:** Event analytics with funnels, retention, and A/B testing. Strong in funnel analysis and user flow visualization.

**Installation:** `npm install mixpanel-react-native`.

**Setup Gotchas:**
- Call `new Mixpanel(token, trackAutomaticEvents)` and then `mixpanel.init()`.
- `trackAutomaticEvents` should be `false` on iOS to avoid App Store review issues.

**Common Errors:**
1. **Events delayed:** Mixpanel batches events. Call `mixpanel.flush()` to force send.
2. **Distinct ID confusion:** Call `mixpanel.identify(userId)` after login to merge anonymous and authenticated profiles.
3. **"Token is invalid":** Wrong project token (use the token, not the API secret).

---

## Tier 3 SDKs — Quick Reference

### Auth0

**When to use:** Enterprise SSO, SAML, or when you need advanced identity features (anomaly detection, brute-force protection) beyond what Clerk provides.

**Setup:** `npm install react-native-auth0`. Configure `Auth0.plist` for iOS with domain and client ID. Use `useAuth0()` hook for login/logout. Requires Universal Links for callback URLs.

### Supabase

**When to use:** Open-source Firebase alternative with Postgres, auth, storage, and realtime subscriptions. Good for when you want SQL access and self-hosting options.

**Setup:** `npm install @supabase/supabase-js`. Initialize with `createClient(url, anonKey)`. Use `supabase.auth` for authentication, `supabase.from('table')` for data. Pair with `expo-secure-store` for token persistence in RN.

### Expo Updates (OTA Updates)

**When to use:** Push JS bundle updates without going through App Store review. Use for bug fixes and minor UI changes; not for native code changes.

**Setup:** Built into Expo managed workflow. Configure `updates` in `app.json` with `fallbackToCacheTimeout` and `checkAutomatically`. Use `expo-updates` API for manual update checks. EAS Update is the recommended hosting backend.

### CodePush (App Center)

**When to use:** OTA updates for bare React Native apps (being sunset by Microsoft; prefer Expo Updates or custom solution for new projects).

**Setup:** `npm install react-native-code-push`. Wrap root component with `codePush()` HOC. Configure deployment keys per environment. Note: App Center is scheduled for retirement; plan migration.

---

## Cross-Cutting Concerns

### SDK Initialization Order
Many SDKs must be initialized in a specific order. Recommended sequence:
1. Error tracking (Sentry) -- capture errors from all other SDKs
2. Analytics (PostHog/Amplitude) -- track SDK initialization events
3. Auth (Clerk/Auth0) -- must be ready before gated features
4. Purchases (RevenueCat) -- configure after auth so user ID can be set
5. Push (OneSignal/Firebase) -- request permission after onboarding

### Expo Config Plugins
When using Expo managed workflow, many SDKs require config plugins that modify native code at prebuild time. Always check if a `withXxx` config plugin exists before ejecting. Common pattern in `app.json`:
```json
{
  "plugins": [
    "@sentry/react-native/expo",
    "react-native-purchases",
    "onesignal-expo-plugin"
  ]
}
```

### Testing SDKs
- Use sandbox/test environments for all SDKs in development.
- RevenueCat: Use StoreKit configuration files in Xcode for deterministic testing.
- PostHog: Use a separate project for development events.
- Sentry: Set `environment: 'development'` to filter dev errors.
- Firebase: Use separate `GoogleService-Info.plist` for debug and release.

For detailed reference material, see:
- `references/revenuecat-guide.md` -- Complete RevenueCat integration guide
- `references/posthog-guide.md` -- PostHog analytics and feature flags guide
- `references/firebase-sentry-guide.md` -- Firebase and Sentry deep dive
