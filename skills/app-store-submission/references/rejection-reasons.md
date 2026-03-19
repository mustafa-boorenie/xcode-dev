# Top 30 App Store Rejection Reasons

Detailed guide to the most common App Store review rejection reasons, based on Apple's published transparency reports and developer community data.

---

### 2.1: Performance -- App Completeness
**Frequency:** Very Common
**What triggers it:** Crashes during review, broken features, placeholder content ("Lorem ipsum"), incomplete functionality, links that lead to errors, login that doesn't work with the demo credentials provided.
**How to fix:** Test every flow on a real device before submitting. Provide working demo credentials in the App Review notes. Ensure all features shown in screenshots actually work. Remove any beta/debug indicators.
**Prevention:** Run a full QA pass on a production build. Test on the oldest supported iOS version. Test with airplane mode toggled. Verify all API endpoints are live and responding.
**Example:** A reviewer could not complete the onboarding flow because the "Continue" button was unresponsive on iPhone SE. The button's touch target was too small and overlapped with another element.

---

### 2.3.3: Performance -- Accurate Metadata
**Frequency:** Very Common
**What triggers it:** Screenshots that don't match the current app UI, descriptions claiming features that don't exist, app name or subtitle containing generic terms solely for search optimization, misleading app preview videos.
**How to fix:** Update all screenshots to reflect the current version of the app. Remove claims about features not yet implemented. Ensure the app name reflects the app's core function.
**Prevention:** Generate fresh screenshots with every submission using Fastlane snapshot. Review the description against current features. Don't use terms like "best" or "No. 1" without substantiation.
**Example:** App description mentioned "AI-powered photo editing" but the app only had basic color filters with no AI component.

---

### 2.3.7: Performance -- Accurate Metadata (App Icon)
**Frequency:** Common
**What triggers it:** App icon that doesn't relate to the app's purpose, icon that mimics another well-known app, icon containing text that is illegible at small sizes.
**How to fix:** Design an icon that clearly represents your app. Remove tiny text. Ensure it is unique and not confusable with existing apps.
**Prevention:** Test the icon at all sizes (especially the smallest 29pt for Settings). Compare against top apps in your category.
**Example:** A weather app used an icon resembling Apple's built-in Weather app icon.

---

### 2.5.1: Performance -- Software Requirements
**Frequency:** Common
**What triggers it:** Using deprecated APIs that produce warnings or errors, using private/undocumented APIs, embedding a web browser as the primary experience, using UIWebView (deprecated since iOS 12).
**How to fix:** Replace deprecated APIs with their modern equivalents. Remove any private API usage. Migrate from UIWebView to WKWebView. Ensure no third-party SDKs use deprecated APIs.
**Prevention:** Run `xcrun altool --validate-app` before submission. Check compiler warnings for deprecation notices. Audit third-party SDK changelogs for compliance updates.
**Example:** App still used UIWebView via an outdated version of a third-party SDK. Updating the SDK resolved the issue.

---

### 2.5.2: Performance -- Software Requirements (Beta/Test Features)
**Frequency:** Moderate
**What triggers it:** References to "beta", "test", "demo", or "debug" in the UI or metadata. TestFlight-only features visible in the production build. Debug menus accessible to users.
**How to fix:** Remove all test/beta labels. Ensure debug features are compiled out of release builds using `#if DEBUG` preprocessor flags.
**Prevention:** Search the codebase for "beta", "test", "debug" strings in user-facing text. Use build configurations to exclude debug features.
**Example:** The settings screen had a "Debug Mode" toggle visible in the production build.

---

### 3.1.1: Business -- In-App Purchase
**Frequency:** Very Common
**What triggers it:** Selling digital content, subscriptions, or features through a non-IAP payment method (Stripe, PayPal, direct credit card). Linking to an external website for purchases of digital goods. Not offering IAP for content that should use it.
**How to fix:** Implement StoreKit for all digital goods and subscriptions. Physical goods and services (Uber rides, food delivery) are exempt. "Reader" apps (Netflix, Spotify) may link out but cannot sell within the app.
**Prevention:** Review Apple's definition of "digital goods" carefully. If the content is consumed within the app, it must use IAP. Use RevenueCat or StoreKit 2 for implementation.
**Example:** A meditation app sold subscription access via Stripe. Required migration to StoreKit in-app subscriptions.

---

### 3.1.2: Business -- Subscriptions
**Frequency:** Common
**What triggers it:** Subscription that doesn't clearly explain what the user gets, missing subscription terms (price, duration, renewal behavior), no way to manage/cancel subscriptions, aggressive paywall immediately after install with no free content.
**How to fix:** Clearly display subscription price, duration, and renewal terms near the purchase button. Link to Apple's subscription management. Provide meaningful free content or a free trial.
**Prevention:** Follow Apple's subscription UI guidelines exactly. Include "Subscriptions automatically renew unless cancelled" text. Provide a "Restore Purchases" button.
**Example:** Paywall showed "$9.99/month" but didn't mention auto-renewal or provide terms of service links.

---

### 3.2.2: Business -- Other Business Model Issues (Unacceptable)
**Frequency:** Moderate
**What triggers it:** Creating an app solely to advertise or market another product/service, apps that function primarily as advertisements.
**How to fix:** Ensure the app provides standalone value beyond marketing. Add meaningful functionality.
**Prevention:** Ask: "Would users find this app valuable even without the associated product/service?"
**Example:** A restaurant app that only showed a static menu and phone number with no ordering or interactive features.

---

### 4.0: Design -- Copycat
**Frequency:** Common
**What triggers it:** Apps that closely mimic the UI, functionality, or brand identity of another app (especially Apple's own apps). Using icons, layouts, or interaction patterns that could confuse users into thinking this is another app.
**How to fix:** Create original designs. If inspired by another app, differentiate significantly in visual design, interaction patterns, and feature set.
**Prevention:** Compare your app's design against top apps in the category. Ensure your brand identity is distinct.
**Example:** A calculator app used the exact same color scheme, button layout, and font as Apple's built-in Calculator.

---

### 4.2: Design -- Minimum Functionality
**Frequency:** Very Common
**What triggers it:** Apps that are essentially a website wrapped in a WebView, apps with very limited functionality (single-feature apps that could be a website), apps that serve no practical purpose, apps that are just a marketing brochure.
**How to fix:** Add native functionality that goes beyond what a website provides: push notifications, offline access, camera integration, device features, rich interactions. Provide enough features to justify being a standalone app.
**Prevention:** Document what native capabilities your app uses that a website cannot provide. Ensure there are at least 3-5 distinct, meaningful features.
**Example:** A company's app was just a WebView loading their mobile website. Added native push notifications, biometric login, and offline caching to justify native app status.

---

### 4.2.3: Design -- Minimum Functionality (Template/Generic)
**Frequency:** Common
**What triggers it:** Apps built from app templates or app builders without meaningful customization, apps that are indistinguishable from their template.
**How to fix:** Customize the app significantly beyond the template. Add unique features, custom design elements, and original content.
**Prevention:** If using a template, modify it extensively. Apple reviewers are familiar with popular templates.
**Example:** A food delivery app was identical to the template used by 50+ other apps on the store.

---

### 4.3: Design -- Spam
**Frequency:** Common
**What triggers it:** Submitting multiple apps that provide the same or very similar functionality, apps with overlapping features from the same developer, mass-produced apps with only superficial differences.
**How to fix:** Consolidate similar apps into a single app with configurable options or in-app selections. Remove duplicate apps.
**Prevention:** Before creating a new app, consider whether its functionality could be a feature within an existing app.
**Example:** A developer submitted 20 city guide apps that were identical except for the city name and data.

---

### 4.7: Design -- HTML5 Games and Apps
**Frequency:** Moderate
**What triggers it:** HTML5 or web-based games/apps distributed through a native wrapper, apps that serve as an alternative app store or game platform.
**How to fix:** Ensure the core experience uses native frameworks. If using web technologies (React Native, Expo), ensure the app provides a native look and feel.
**Prevention:** Hybrid apps (React Native, Flutter) are generally fine as long as they perform well and follow platform conventions.
**Example:** An app that was purely an HTML5 game inside a WebView with no native integration.

---

### 5.1.1: Legal -- Data Collection and Storage
**Frequency:** Very Common
**What triggers it:** Collecting personal data without a privacy policy, inadequate data protection measures, collecting data not necessary for the app's functionality, not disclosing data collection in the privacy nutrition labels.
**How to fix:** Publish a comprehensive privacy policy. Implement proper data encryption. Only collect data you need. Accurately fill out the privacy questionnaire in App Store Connect.
**Prevention:** Audit all data collection points. Ensure privacy policy URL is valid and covers all data types. Cross-reference your privacy nutrition labels with actual data collection.
**Example:** App collected email, location, and health data but the privacy nutrition label only declared email collection.

---

### 5.1.2: Legal -- Data Use and Sharing
**Frequency:** Common
**What triggers it:** Sharing user data with third parties without disclosure, using data for purposes not disclosed to the user, selling user data.
**How to fix:** Disclose all data sharing in your privacy policy. Obtain user consent before sharing data. Provide opt-out mechanisms.
**Prevention:** Audit all third-party SDKs for data collection behavior. Document all data flows in your privacy policy.
**Example:** App used a third-party analytics SDK that collected device identifiers and shared them with ad networks, undisclosed to users.

---

### 5.1.1(v): Legal -- Account Deletion
**Frequency:** Common
**What triggers it:** Apps that support account creation but don't offer a way to delete the account and associated data from within the app.
**How to fix:** Add an account deletion option in the app's settings or profile screen. The deletion must actually remove server-side data (not just deactivate). Can link to a web flow but must initiate from within the app.
**Prevention:** Implement account deletion as part of the account creation feature. Test that deletion actually removes data from your servers.
**Example:** App had a "Sign Up" flow but no way to delete the account. Added a "Delete Account" button in settings with confirmation dialog and server-side data removal.

---

### 5.1.4: Legal -- Kids Category
**Frequency:** Moderate
**What triggers it:** Kids Category apps that include third-party analytics, advertising, or any tracking. Links out of the app without a parental gate. Collecting personal information from children without COPPA compliance.
**How to fix:** Remove all third-party tracking, analytics, and advertising SDKs. Implement parental gates for any external links. Ensure COPPA compliance.
**Prevention:** If targeting children, review COPPA requirements thoroughly. Use Apple's SKAdNetwork for any attribution needs.
**Example:** A children's coloring app included Firebase Analytics which collected device identifiers.

---

### 5.2.1: Legal -- Intellectual Property (General)
**Frequency:** Moderate
**What triggers it:** Using copyrighted material (images, music, text) without permission, using trademarked names or logos, claiming to be an official app for a service you don't own.
**How to fix:** Remove all unlicensed copyrighted material. Replace with original content or properly licensed assets. If you have permission, provide documentation in the review notes.
**Prevention:** Audit all assets for proper licensing. Use royalty-free resources or create original content.
**Example:** App used stock photos that required a commercial license but only had a personal use license.

---

### 5.3.4: Legal -- Apple Pay
**Frequency:** Moderate
**What triggers it:** Incorrect implementation of Apple Pay, using the Apple Pay button or logo outside of Apple's guidelines, offering Apple Pay for digital goods (must use IAP instead).
**How to fix:** Follow Apple Pay Human Interface Guidelines exactly. Only use Apple Pay for physical goods and services.
**Prevention:** Review the Apple Pay HIG before implementation. Test the complete payment flow.
**Example:** App used a custom-designed button that resembled but didn't exactly match the Apple Pay button specifications.

---

### 1.1.6: Safety -- Objectionable Content (False Information)
**Frequency:** Moderate
**What triggers it:** Apps that spread misinformation, particularly about health, safety, or current events. Health apps making unsubstantiated medical claims.
**How to fix:** Remove unsubstantiated claims. Add appropriate disclaimers. Cite reliable sources. For health apps, include "This is not medical advice" disclaimers.
**Prevention:** Have medical/health claims reviewed by a professional. Include disclaimers on all health-related content.
**Example:** A skin analysis app claimed to "diagnose skin cancer with 99% accuracy" without clinical validation.

---

### 1.2: Safety -- User Generated Content
**Frequency:** Common
**What triggers it:** Apps with UGC (comments, photos, profiles) that lack content moderation, a way to report abuse, and a way to block users.
**How to fix:** Implement: (1) a reporting mechanism for offensive content, (2) the ability to block abusive users, (3) content moderation (automated or manual), (4) clear terms of service prohibiting objectionable content.
**Prevention:** If your app has any user-generated content, implement all four requirements before submission.
**Example:** A social app allowed photo sharing but had no way to report inappropriate images or block users.

---

### 1.4.1: Safety -- Physical Harm
**Frequency:** Moderate
**What triggers it:** Medical apps that could encourage harmful behavior, apps providing dangerous instructions, fitness apps without appropriate safety warnings.
**How to fix:** Add safety disclaimers. Recommend consulting professionals. Don't provide specific medical advice without appropriate qualifications.
**Prevention:** Include disclaimers for any health, fitness, or safety-related functionality.
**Example:** A fasting app recommended extreme fasting protocols without health warnings or disclaimers.

---

### 2.1 (Binary Rejection): Performance -- Crashes on Launch
**Frequency:** Very Common
**What triggers it:** App crashes immediately on launch, crashes during the first user interaction, crashes on specific device types the reviewer happens to use.
**How to fix:** Check crash logs in App Store Connect or your crash reporting service. Test on multiple device types and iOS versions. Fix any launch-time crashes.
**Prevention:** Test the production build on real devices before submission. Check Xcode Organizer for any pre-existing crash reports.
**Example:** App crashed on iPhone SE (3rd generation) because a UI constraint was ambiguous at the smaller screen size.

---

### 2.3.1: Performance -- Hidden Features
**Frequency:** Moderate
**What triggers it:** Features that are undisclosed to users, hidden menus, features that change behavior after review, time-delayed features that activate after approval.
**How to fix:** Make all features discoverable and documented. Don't use remote config to enable features post-review.
**Prevention:** Apple considers post-review behavioral changes a serious violation. Never use feature flags to hide functionality from reviewers.
**Example:** App had a hidden admin panel accessible by tapping the version number 10 times.

---

### 2.3.10: Performance -- Accurate Metadata (Permissions)
**Frequency:** Common
**What triggers it:** Requesting permissions the app doesn't need, usage descriptions that don't clearly explain why the permission is needed, requesting permissions immediately on launch without context.
**How to fix:** Only request permissions you actually use. Write clear, specific usage descriptions. Request permissions in context.
**Prevention:** Audit all permission requests. Remove unused permission keys from Info.plist.
**Example:** App requested camera, microphone, and location permissions on launch, but only used the camera.

---

### 3.1.3(b): Business -- Multiplatform Services
**Frequency:** Moderate
**What triggers it:** Apps that tell users to purchase on the web to avoid Apple's commission, apps that include messaging encouraging users to subscribe outside the app.
**How to fix:** Don't reference external purchase options for digital goods within the app. Offer IAP as the primary purchase method in the app.
**Prevention:** Remove any text or buttons that direct users to purchase outside the app for digital content.
**Example:** App showed a banner saying "Subscribe on our website for a lower price."

---

### 4.1: Design -- Copycats (Name/Icon Confusion)
**Frequency:** Common
**What triggers it:** App name that is confusingly similar to an existing app, especially a popular one. Using generic names with keyword stuffing.
**How to fix:** Choose a unique, distinctive name. Don't include generic category keywords in the app name (e.g., don't name it "Photo Editor - Best Camera App").
**Prevention:** Search the App Store for similar names before choosing yours. Make your name distinctive.
**Example:** An app named "InstaPhoto - Story Editor" was rejected for being confusingly similar to Instagram.

---

### 5.1.3: Legal -- Health, Fitness, and Medical Data
**Frequency:** Moderate
**What triggers it:** Health apps that don't handle sensitive data with appropriate care, sharing health data with third parties without explicit consent, using HealthKit data for advertising.
**How to fix:** Encrypt health data in transit and at rest. Never share health data for advertising. Get explicit consent before sharing health data. Follow HealthKit guidelines.
**Prevention:** Review Apple's HealthKit guidelines. Implement end-to-end encryption for health data. Include a separate health data privacy notice.
**Example:** A fitness app shared workout data with a third-party analytics service without user consent.

---

### 5.6: Legal -- Developer Code of Conduct
**Frequency:** Moderate
**What triggers it:** Manipulating reviews (fake reviews, incentivized reviews), repeated guideline violations, deceptive behavior in the review process.
**How to fix:** Remove any review manipulation mechanisms. Don't offer incentives for reviews. Don't use bots or paid services for reviews.
**Prevention:** Use `SKStoreReviewController.requestReview()` for legitimate review prompts. Never offer in-app rewards for reviews.
**Example:** App offered premium currency in exchange for 5-star App Store reviews.

---

### 3.2.1: Business -- Unacceptable (Gifting Paid Features)
**Frequency:** Moderate
**What triggers it:** Apps that allow one user to purchase premium features as a gift for another user without going through IAP, custom gifting mechanisms that bypass Apple's payment system.
**How to fix:** Use Apple's built-in gift mechanisms or implement gifting through IAP/StoreKit.
**Prevention:** Review Apple's guidelines on gifting digital content. Use official StoreKit APIs.
**Example:** App had a "Gift Premium" button that processed payment through Stripe.

---

### 2.4.5: Performance -- Apple Sites and Services
**Frequency:** Moderate
**What triggers it:** Apps that scrape Apple websites, use Apple services in unauthorized ways, or create interfaces that mimic Apple system experiences.
**How to fix:** Use official Apple APIs and SDKs. Don't scrape Apple websites. Don't create UIs that look like system-level experiences.
**Prevention:** Use Apple's official SDKs for any Apple service integration.
**Example:** App scraped Apple Music's website to display song lyrics without using the MusicKit API.
