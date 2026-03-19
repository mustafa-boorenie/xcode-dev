# RevenueCat Deep Reference Guide

Complete reference for integrating RevenueCat into iOS, React Native, and Expo apps for in-app purchases and subscription management.

---

## Installation

### React Native / Expo
```bash
# Expo managed (requires custom dev client)
npx expo install react-native-purchases react-native-purchases-ui

# Bare React Native
npm install react-native-purchases react-native-purchases-ui
cd ios && pod install
```

Add the config plugin to `app.json` for Expo:
```json
{
  "plugins": ["react-native-purchases"]
}
```

### Native Swift (SPM)
Add package: `https://github.com/RevenueCat/purchases-ios.git`
Minimum iOS deployment target: 13.0 (v5+).

---

## Configuration

### API Keys
- Generate platform-specific API keys in RevenueCat dashboard under Project Settings > API Keys.
- **Apple API key** starts with `appl_`. **Google API key** starts with `goog_`.
- Never use an Apple key on Android or vice versa -- purchases will silently fail.

### Initialization
```typescript
import Purchases from 'react-native-purchases';

// Call ONCE at app startup, before any UI renders
await Purchases.configure({ apiKey: 'appl_xxxxx' });
```

Guard against double configuration:
```typescript
let configured = false;
async function initRevenueCat() {
  if (configured) return;
  try {
    await Purchases.configure({ apiKey });
    configured = true;
  } catch (e: any) {
    if (e.code === 23) {
      // CONFIGURATION_ERROR: already configured, safe to ignore
      configured = true;
    } else {
      throw e;
    }
  }
}
```

### App User IDs and Auth Integration
By default, RevenueCat generates anonymous IDs. To link purchases to your auth system (Clerk, Firebase Auth, Auth0):

```typescript
// After user signs in
await Purchases.logIn(clerkUserId);

// After user signs out
await Purchases.logOut();
```

**Important:** Call `logIn()` after `configure()`. If you call it before, the SDK throws.

### Clerk Integration Pattern
```typescript
const { userId } = useAuth(); // Clerk hook

useEffect(() => {
  if (userId) {
    Purchases.logIn(userId);
  } else {
    Purchases.logOut();
  }
}, [userId]);
```

---

## Offerings, Packages, and Entitlements Model

RevenueCat uses a three-level hierarchy:

### Entitlements
- Define what a user has access to (e.g., "Glow Pro", "premium", "all_features").
- An entitlement is either active or inactive for a given user.
- Check entitlements, not products, to gate features.

```typescript
const customerInfo = await Purchases.getCustomerInfo();
const isActive = customerInfo.entitlements.active['Glow Pro']?.isActive ?? false;
```

### Offerings
- Groups of packages presented to users. One offering is marked as "current" (default).
- Use offerings to A/B test pricing and packaging.

```typescript
const offerings = await Purchases.getOfferings();
const current = offerings.current;
```

### Packages
- A package wraps a single StoreKit product within an offering.
- Standard package types: `$rc_monthly`, `$rc_annual`, `$rc_weekly`, `$rc_lifetime`, or custom.

```typescript
const monthlyPackage = current?.availablePackages.find(
  p => p.packageType === 'MONTHLY'
);
```

### Wiring It Together (Dashboard)
1. Create products in App Store Connect (e.g., `com.glowlytics.pro.monthly`).
2. In RevenueCat: Create entitlement "Glow Pro".
3. Create offering "default" with a monthly package pointing to the product.
4. Attach the product to the "Glow Pro" entitlement.
5. Set "default" as the current offering.

---

## Paywall Implementation

### RevenueCatUI.Paywall (Pre-Built)
```tsx
import RevenueCatUI from 'react-native-purchases-ui';

function PaywallScreen() {
  return (
    <RevenueCatUI.Paywall
      options={{ offering: offerings.current }}
      onPurchaseCompleted={({ customerInfo }) => {
        // Check entitlement
      }}
      onRestoreCompleted={({ customerInfo }) => {
        // Check entitlement
      }}
      onDismiss={() => {
        // User closed paywall
      }}
    />
  );
}
```

**Requirements for RevenueCatUI.Paywall:**
- The current offering must have at least one package with a valid, approved product.
- Products must be in "Ready to Submit" or "Approved" state in App Store Connect.
- The Paid Applications agreement must be signed.
- A paywall template must be configured in the RevenueCat dashboard.

### Custom Paywall
If you need full UI control, fetch offerings and build your own:
```typescript
const offerings = await Purchases.getOfferings();
const packages = offerings.current?.availablePackages ?? [];

// Display packages with custom UI, then purchase:
const { customerInfo } = await Purchases.purchasePackage(selectedPackage);
```

---

## Subscription Lifecycle

### Purchase Flow
1. User selects a package.
2. `Purchases.purchasePackage(pkg)` triggers StoreKit payment sheet.
3. On success, RevenueCat validates the receipt server-side.
4. `customerInfo` is returned with updated entitlements.

### Renewal
- RevenueCat automatically tracks renewals via Apple's Server Notifications (configure in App Store Connect > App > App Store Server Notifications > URL).
- Webhook URL format: `https://api.revenuecat.com/v1/incoming-webhooks/apple`

### Expiration
- Check `customerInfo.entitlements.active['entitlement_name']` -- if absent, subscription expired.
- `expirationDate` on an entitlement tells you when it expired or will expire.

### Grace Period
- Apple offers a 16-day or 6-day billing grace period (configurable in App Store Connect).
- During grace period, `isActive` remains `true` but `billingIssueDetectedAt` is set.
- RevenueCat surfaces this in `customerInfo`.

### Restore Purchases
```typescript
const customerInfo = await Purchases.restorePurchases();
```
Always provide a "Restore Purchases" button -- App Store review requires it.

---

## Free Trial Implementation

### App Store Connect Setup
1. Create a subscription with an introductory offer (free trial).
2. Set duration (e.g., 7 days) and type ("Free Trial").
3. RevenueCat detects the trial automatically.

### Checking Trial Status
```typescript
const customerInfo = await Purchases.getCustomerInfo();
const entitlement = customerInfo.entitlements.active['Glow Pro'];
if (entitlement) {
  const periodType = entitlement.periodType; // 'TRIAL', 'INTRO', 'NORMAL'
  const isTrialing = periodType === 'TRIAL';
}
```

### Eligibility Check
```typescript
const offerings = await Purchases.getOfferings();
const pkg = offerings.current?.availablePackages[0];
if (pkg?.product.introPrice) {
  // User is eligible for introductory offer
}
```

---

## Error Codes Reference

### Error 0 — UNKNOWN_ERROR
**Meaning:** An unexpected error occurred.
**Action:** Log the full error and retry. If persistent, check RevenueCat status page.

### Error 1 — PURCHASE_CANCELLED
**Meaning:** User cancelled the purchase (dismissed the StoreKit sheet).
**Action:** Do nothing. Do not show an error message. This is normal user behavior.
```typescript
try {
  await Purchases.purchasePackage(pkg);
} catch (e: any) {
  if (e.code === 1 || e.userCancelled) return; // Silently ignore
  // Handle real errors
}
```

### Error 2 — STORAGE_ERROR
**Meaning:** Error accessing device storage for receipt or cache.
**Action:** Retry. If persistent, clear app data and reinstall.

### Error 3 — PURCHASE_NOT_ALLOWED
**Meaning:** Device or account is not allowed to make purchases.
**Causes:** Parental controls, MDM restrictions, or App Store sandbox not configured.
**Action:** Check device restrictions. In sandbox, ensure sandbox account is signed in.

### Error 6 — RECEIPT_ALREADY_IN_USE
**Meaning:** Another RevenueCat app user ID already owns this receipt.
**Causes:** User logged into a different account and purchased, or anonymous-to-identified user migration collision.
**Action:** Prompt user to restore purchases on the correct account, or contact support.

### Error 10 — NETWORK_ERROR
**Meaning:** Network request to RevenueCat backend failed.
**Causes:** No internet, DNS issues, or RevenueCat outage.
**Action:** Retry with exponential backoff. Check `https://status.revenuecat.com`.

### Error 12 — PRODUCT_NOT_AVAILABLE
**Meaning:** The requested product is not available for purchase.
**Causes:** Product not approved in App Store Connect, Paid Applications agreement not signed, wrong bundle ID, or product identifier mismatch.
**Action:**
1. Verify Paid Applications agreement is signed.
2. Verify product status is "Ready to Submit" or "Approved" in App Store Connect.
3. Verify product identifier matches exactly (case-sensitive).
4. Wait 15-30 minutes after creating products for propagation.

### Error 21 — INVALID_CREDENTIALS
**Meaning:** The API key is invalid.
**Causes:** Wrong API key, key revoked, or using Apple key on Android (or vice versa).
**Action:** Verify the API key in RevenueCat dashboard. Ensure platform matches.

### Error 23 — CONFIGURATION_ERROR
**Meaning:** SDK is already configured or configuration is invalid.
**Causes:** `Purchases.configure()` called more than once, or invalid configuration parameters.
**Action:** This is the most common error. Guard against double configuration:
```typescript
try {
  await Purchases.configure({ apiKey });
} catch (e: any) {
  if (e.code === 23) return; // Already configured
  throw e;
}
```

### Error 25 — INVALID_SUBSCRIBER_ATTRIBUTES
**Meaning:** Subscriber attributes contain invalid keys or values.
**Causes:** Reserved attribute key used (e.g., `$email` with invalid format), or value exceeds 500 characters.
**Action:** Validate attribute keys and values before setting. Use `Purchases.setAttributes({ key: value })`.

---

## Testing

### Sandbox Testing (iOS)
1. Create a sandbox tester in App Store Connect > Users and Access > Sandbox Testers.
2. On device: Settings > App Store > Sandbox Account (iOS 16+) or sign in when prompted during purchase.
3. Sandbox subscriptions renew at accelerated rates (monthly = 5 min, yearly = 1 hour).

### StoreKit Testing in Xcode
1. Create a StoreKit Configuration File (`.storekit`) in your Xcode project.
2. Define products matching your App Store Connect products.
3. In scheme settings, set StoreKit Configuration to your file.
4. Purchases go through local StoreKit testing environment (no network needed).
5. RevenueCat works with StoreKit testing as of SDK v4+.

### Production Testing
- Use TestFlight with sandbox accounts for pre-release testing.
- RevenueCat Sandbox dashboard shows sandbox transactions separately.
- Verify webhook delivery in RevenueCat dashboard > Project > Integrations.

---

## Common Gotchas

1. **Calling `configure()` twice:** Throws Error 23. Guard with a boolean flag or catch and ignore.

2. **Wrong API key platform:** Using Apple key on Android returns empty offerings with no error. Always use platform-specific keys.

3. **Entitlement name mismatch:** Entitlement ID in code must exactly match the dashboard (case-sensitive). `"Glow Pro"` is not `"glow_pro"`.

4. **Products not showing in offerings:** After creating products in App Store Connect, wait 15-30 minutes. Verify:
   - Paid Applications agreement signed
   - Product identifiers match exactly
   - Products are in "Ready to Submit" state
   - Products are attached to packages in RevenueCat dashboard

5. **RevenueCatUI.Paywall blank:** Ensure the current offering has a paywall template configured in the RevenueCat dashboard, and at least one package with a valid product.

6. **Subscription not active after purchase in sandbox:** Sandbox subscriptions auto-renew a limited number of times (6 renewals for monthly). After that, the subscription expires. Create a new sandbox account to test again.

7. **`getCustomerInfo()` returning stale data:** RevenueCat caches customer info. Call `invalidateCustomerInfoCache()` before `getCustomerInfo()` if you need fresh data.

8. **Anonymous to identified user transfer:** When calling `logIn()` for the first time, RevenueCat transfers the anonymous user's purchases to the identified user. If another identified user already owns those purchases, you get Error 6.
