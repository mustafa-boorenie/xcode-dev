# PostHog Deep Reference Guide

Complete reference for integrating PostHog into iOS, React Native, and Expo apps for product analytics, feature flags, session replay, and experimentation.

---

## Installation

### React Native / Expo
```bash
# Expo managed or bare RN
npx expo install posthog-react-native
# or
npm install posthog-react-native
```

No native module linking required -- `posthog-react-native` is a pure JS SDK that uses `fetch` and `AsyncStorage`.

### Native iOS (Swift)
```swift
// Swift Package Manager
// Add: https://github.com/PostHog/posthog-ios.git

// CocoaPods
// pod 'PostHog', '~> 3.0'
```

---

## Configuration

### React Native Provider Setup
```tsx
import { PostHogProvider } from 'posthog-react-native';

function App() {
  return (
    <PostHogProvider
      apiKey="phc_xxxxx"
      options={{
        host: 'https://us.i.posthog.com', // or https://eu.i.posthog.com
        // Flush interval in seconds (default: 30)
        flushInterval: 30,
        // Max batch size before auto-flush (default: 20)
        flushAt: 20,
        // Enable session replay
        enableSessionReplay: true,
        sessionReplayConfig: {
          maskAllTextInputs: true,
          maskAllImages: false,
        },
      }}
    >
      <YourApp />
    </PostHogProvider>
  );
}
```

### Hook Usage
```tsx
import { usePostHog } from 'posthog-react-native';

function MyComponent() {
  const posthog = usePostHog();

  // Track event
  posthog.capture('button_pressed', { button_name: 'start_scan' });

  // Identify user
  posthog.identify(userId, { email, name });

  // Check feature flag
  const isEnabled = posthog.isFeatureEnabled('new_paywall');
}
```

### Safe No-Op Pattern
PostHog calls are safe to make when the API key is empty or the provider is not mounted. The SDK will silently no-op. This makes it safe to omit the API key in development:

```typescript
const POSTHOG_API_KEY = process.env.POSTHOG_API_KEY || '';
// All posthog calls become no-ops when key is empty
```

---

## Event Tracking Patterns

### identify(distinctId, properties?)
Links all future events to a specific user. Call after authentication.
```typescript
posthog.identify(userId, {
  email: user.email,
  name: user.fullName,
  subscription_tier: 'pro',
});
```

**Important:** `identify` merges the anonymous user's events with the identified user. Call it once per session after login, not on every render.

### capture(event, properties?)
Records a custom event.
```typescript
posthog.capture('scan_completed', {
  signal_count: 5,
  processing_time_ms: 3200,
  had_lesions: true,
});
```

**Best Practices:**
- Use `snake_case` for event names and property keys.
- Keep event names action-oriented: `scan_started`, `paywall_viewed`, `product_added`.
- Avoid high-cardinality properties (e.g., don't include full base64 images).
- Include context that helps analysis: screen name, feature flag variants, user tier.

### screen(screenName, properties?)
Records a screen view. Useful for funnel analysis.
```typescript
posthog.screen('Paywall', { source: 'camera_tab' });
```

If using React Navigation, auto-capture screen views:
```typescript
import { useNavigationState } from '@react-navigation/native';

// Track screen changes
const routeName = useNavigationState(state => state.routes[state.index]?.name);
useEffect(() => {
  if (routeName) posthog.screen(routeName);
}, [routeName]);
```

### group(groupType, groupKey, properties?)
Associates user with a group (e.g., organization, team).
```typescript
posthog.group('company', 'company_123', {
  name: 'Acme Inc',
  plan: 'enterprise',
});
```

### reset()
Resets the user identity. Call on logout.
```typescript
posthog.reset();
```

---

## Feature Flags

### Basic Usage
```typescript
// Boolean flag
const showNewUI = posthog.isFeatureEnabled('new_dashboard');

// Multivariate flag
const variant = posthog.getFeatureFlagPayload('pricing_experiment');
// Returns: 'control' | 'variant_a' | 'variant_b'
```

### Waiting for Flags to Load
Flags load asynchronously after SDK initialization. If you check a flag immediately, it may return `undefined`.

```typescript
// Option 1: onFeatureFlags callback
posthog.onFeatureFlags((flags) => {
  const enabled = posthog.isFeatureEnabled('my_flag');
  // Now safe to use
});

// Option 2: Reload and await
await posthog.reloadFeatureFlags();
const enabled = posthog.isFeatureEnabled('my_flag');
```

### Bootstrap Flags
Pre-load flag values to avoid flickering:
```tsx
<PostHogProvider
  apiKey={key}
  options={{
    bootstrap: {
      featureFlags: {
        'new_paywall': true,
        'pricing_experiment': 'variant_a',
      },
    },
  }}
>
```

### Local Evaluation
For server-side or performance-sensitive use cases, evaluate flags locally without network requests:
```typescript
// Requires feature flag definitions to be loaded
const flags = posthog.getFeatureFlag('my_flag');
```

### Feature Flag Payloads
Attach JSON payloads to flags for dynamic configuration:
```typescript
const payload = posthog.getFeatureFlagPayload('onboarding_config');
// Returns whatever JSON you configured in the PostHog dashboard
// e.g., { screens: ['welcome', 'goals', 'scan'], skip_paywall: true }
```

---

## Session Replay

### Configuration
```tsx
<PostHogProvider
  apiKey={key}
  options={{
    enableSessionReplay: true,
    sessionReplayConfig: {
      // Mask all text input fields (recommended for PII)
      maskAllTextInputs: true,
      // Mask all images
      maskAllImages: false,
      // Capture network requests
      captureNetworkTelemetry: true,
      // Masking for Android (RN)
      androidMaskAllTextInputs: true,
      // iOS screenshot interval (milliseconds)
      iOSScreenshotInterval: 1000,
    },
  }}
>
```

### Privacy Controls
- **Text masking:** All text inputs are masked by default. Disable per-component with `posthogMask={false}` prop (custom, not built-in -- you would use view tagging).
- **Image masking:** Disabled by default. Enable `maskAllImages` for apps with user-generated content.
- **Sensitive screens:** Call `posthog.pauseSessionRecording()` on sensitive screens (payment, health data) and `posthog.resumeSessionRecording()` when leaving.

### Network Recording
When `captureNetworkTelemetry` is enabled, PostHog captures request/response metadata (URL, status code, duration). Request/response bodies are NOT captured by default.

**Warning:** If you enable body capture, ensure no PII or tokens leak into recordings. Configure a `networkPayloadCapture` function to redact sensitive headers.

---

## Common Issues and Solutions

### 1. Events Not Appearing in Dashboard

**Symptoms:** `capture()` calls succeed without error, but events do not show in PostHog.

**Diagnosis:**
- Check the API key is correct (starts with `phc_`).
- Verify the host URL matches your PostHog instance (US: `us.i.posthog.com`, EU: `eu.i.posthog.com`, self-hosted: your domain).
- Check flush interval -- events batch and send every 30 seconds by default.
- Look for network errors in device logs (filter for `posthog`).

**Fix:**
```typescript
// Force flush immediately
posthog.flush();

// Verify configuration
console.log('PostHog distinct_id:', posthog.getDistinctId());
```

**Prevention:** Set up a test event in your initialization code and verify it appears before building out full tracking.

### 2. Feature Flags Returning Null/Undefined

**Symptoms:** `isFeatureEnabled()` returns `undefined` or `null` instead of `true`/`false`.

**Diagnosis:** Flags load asynchronously after initialization. If checked before loading completes, they return `undefined`.

**Fix:**
```typescript
// Wait for flags
posthog.onFeatureFlags(() => {
  // Now safe to check flags
  const enabled = posthog.isFeatureEnabled('my_flag');
});

// Or bootstrap known values
options: {
  bootstrap: {
    featureFlags: { 'my_flag': false } // Default until loaded
  }
}
```

**Prevention:** Always use `onFeatureFlags` callback or bootstrap values. Never gate critical paths on `undefined` flag state.

### 3. Session Replay Shows Blank or Black Screens

**Symptoms:** Session recordings show black rectangles or completely blank content.

**Diagnosis:** Privacy masking is too aggressive, or the replay SDK version does not support React Native's rendering method.

**Fix:**
- Set `maskAllImages: false` if images are not sensitive.
- Ensure `posthog-react-native` is v3.2+ (session replay support).
- Check that the iOS deployment target is 13.0+.
- On Android, ensure `androidMaskAllTextInputs` is not masking entire views.

**Prevention:** Test session replay early in development with minimal masking, then increase masking as needed.

### 4. High Event Volume / Cost Concerns

**Symptoms:** Monthly event quota is being consumed faster than expected.

**Diagnosis:** Autocapture or frequent polling events are generating high volume.

**Fix:**
- Disable autocapture if using manual event tracking: `autocapture: false`.
- Increase `flushInterval` to batch more events per request.
- Sample events: only capture a percentage of high-frequency events.
- Use `posthog.optOut()` for internal team members or debug builds.

**Prevention:** Define an event taxonomy before implementation. Track only events that drive decisions.

### 5. Opt-Out / GDPR Compliance

**Symptoms:** Need to respect user opt-out preferences for privacy regulations.

**Fix:**
```typescript
// Opt out (stops all tracking)
posthog.optOut();

// Opt back in
posthog.optIn();

// Check status
const isOptedOut = posthog.isOptedOut();
```

For GDPR, call `posthog.optOut()` by default and `posthog.optIn()` only after explicit consent.

**Data Deletion:** Use PostHog's API or dashboard to delete user data:
```
POST /api/person/{distinct_id}/delete
```

---

## PostHog + RevenueCat Integration

Connect revenue data to product analytics for cohort analysis and revenue attribution.

### Server-Side Webhook
Configure a RevenueCat webhook to forward events to PostHog:
1. In RevenueCat dashboard > Integrations, add a Webhook.
2. URL: `https://us.i.posthog.com/capture/` (or your PostHog host).
3. Map RevenueCat events to PostHog events:
   - `INITIAL_PURCHASE` -> `subscription_started`
   - `RENEWAL` -> `subscription_renewed`
   - `CANCELLATION` -> `subscription_cancelled`

### Client-Side Event Forwarding
After a purchase, capture the event in PostHog:
```typescript
const { customerInfo } = await Purchases.purchasePackage(pkg);
if (customerInfo.entitlements.active['Glow Pro']) {
  posthog.capture('subscription_started', {
    product_id: pkg.product.identifier,
    price: pkg.product.price,
    currency: pkg.product.currencyCode,
    period_type: customerInfo.entitlements.active['Glow Pro'].periodType,
  });
}
```

### Revenue Attribution
Use PostHog's group analytics to attribute revenue:
```typescript
posthog.capture('$set', {
  $set: {
    subscription_tier: 'pro',
    subscription_start: new Date().toISOString(),
    ltv: totalRevenue,
  },
});
```

---

## Native iOS (Swift) Quick Reference

```swift
import PostHog

// Configuration
let config = PostHogConfig(apiKey: "phc_xxxxx")
config.host = "https://us.i.posthog.com"
config.captureScreenViews = true
config.captureApplicationLifecycleEvents = true
PostHogSDK.shared.setup(config)

// Track event
PostHogSDK.shared.capture("button_pressed", properties: ["button": "scan"])

// Identify
PostHogSDK.shared.identify("user_123", userProperties: ["email": "user@example.com"])

// Feature flag
let enabled = PostHogSDK.shared.isFeatureEnabled("my_flag")

// Reset on logout
PostHogSDK.shared.reset()
```

---

## Debugging Tips

1. **Enable debug logging:**
   ```typescript
   options: { debug: true }
   ```
   This logs all events to the console before sending.

2. **Check distinct ID:**
   ```typescript
   const id = posthog.getDistinctId();
   ```
   Search for this ID in PostHog dashboard to find your test events.

3. **Force flush:**
   ```typescript
   posthog.flush();
   ```
   Immediately sends all queued events.

4. **Verify from PostHog dashboard:**
   Go to Activity > Live Events to see events arriving in real-time.

5. **Network inspection:**
   Use React Native debugger or Proxyman to inspect requests to `posthog.com/capture/`.
