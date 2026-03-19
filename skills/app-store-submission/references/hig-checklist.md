# Human Interface Guidelines Compliance Checklist

A comprehensive checklist organized by area, covering Apple's Human Interface Guidelines requirements for iOS apps. Use this before every App Store submission.

---

## Visual Design

### Typography
- [ ] App uses the system font (SF Pro) or a custom font that supports Dynamic Type
- [ ] All text respects Dynamic Type settings (scales with user preferences)
- [ ] All text is legible at the default Dynamic Type size (17pt body minimum)
- [ ] App supports all accessibility text sizes (AX1 through AX5)
- [ ] Text truncation is handled gracefully (ellipsis, scrolling, or multi-line expansion)
- [ ] Semantic text styles are used where appropriate (`.headline`, `.body`, `.caption`, `.footnote`)
- [ ] Font weights create clear visual hierarchy (bold for headings, regular for body)
- [ ] Line spacing and paragraph spacing provide comfortable reading rhythm
- [ ] Text in buttons and controls is readable at all Dynamic Type sizes

### Color
- [ ] App supports both Light Mode and Dark Mode
- [ ] Dark Mode uses true dark backgrounds (not just inverted colors)
- [ ] System/semantic colors are used where appropriate (`UIColor.label`, `.systemBackground`, `.secondaryLabel`)
- [ ] Custom colors adapt to both appearances (light and dark variants provided)
- [ ] Tint/accent color is consistent throughout the app
- [ ] Color contrast meets WCAG AA standards (4.5:1 for body text, 3:1 for large text and UI components)
- [ ] Color is never the sole indicator of state or meaning (pair with icons, text, or shapes)
- [ ] Vibrant colors are used sparingly for emphasis and interactive elements
- [ ] Backgrounds provide sufficient contrast for overlaid text and controls
- [ ] System colors are used for standard controls (destructive actions use `.systemRed`)

### Dark Mode
- [ ] All screens render correctly in Dark Mode
- [ ] Images and illustrations work in both modes (no white borders on transparent images)
- [ ] SF Symbols adapt to the current appearance
- [ ] Shadows are adjusted for Dark Mode (shadows are less visible on dark backgrounds; use subtle overlays instead)
- [ ] Elevated surfaces use `.secondarySystemBackground` or `.tertiarySystemBackground`
- [ ] Status bar content is visible in both modes
- [ ] Launch screen matches the current appearance mode
- [ ] No hard-coded white or black values that break in the opposite mode

### SF Symbols
- [ ] SF Symbols are used for standard icons (settings gear, share arrow, plus, etc.)
- [ ] Symbol rendering mode matches the context (monochrome, hierarchical, palette, multicolor)
- [ ] Symbol weight matches the adjacent text weight
- [ ] Symbol size scales with Dynamic Type when used alongside text
- [ ] Custom symbols follow SF Symbols design guidelines (if applicable)
- [ ] Symbols have appropriate accessibility labels

### Layout and Spacing
- [ ] Content respects safe area insets (notch, Dynamic Island, home indicator, status bar)
- [ ] Consistent spacing and margins throughout the app (8pt grid recommended)
- [ ] Content is not clipped or overlapping on any supported device size
- [ ] Landscape orientation is either properly supported or explicitly disabled
- [ ] iPad layout uses appropriate adaptations (sidebars, split views, popovers)
- [ ] Scroll views have appropriate content insets
- [ ] Keyboard appearance doesn't obscure input fields

---

## Navigation

### Tab Bars
- [ ] Tab bar is used for top-level navigation (3-5 tabs recommended)
- [ ] Tab bar is visible on all primary screens (not hidden during normal use)
- [ ] Each tab has a clear, recognizable icon and short label
- [ ] Active tab is visually distinct from inactive tabs
- [ ] Tab bar uses SF Symbols for icons (recommended)
- [ ] Tapping the active tab scrolls to the top or returns to the root of that tab's navigation
- [ ] Badge counts on tabs are used sparingly and meaningfully
- [ ] Tab order is consistent and doesn't change

### Navigation Stacks
- [ ] Back button is present and functional on all pushed screens
- [ ] The system back swipe gesture works correctly (not overridden)
- [ ] Navigation bar title reflects the current screen
- [ ] Large titles are used for top-level screens and collapse on scroll
- [ ] Navigation bar button items are clear and not overcrowded (2-3 max)
- [ ] Deep navigation stacks provide a way to jump back to root
- [ ] Navigation state is preserved when switching tabs

### Modals
- [ ] Modals are used for focused, self-contained tasks (compose, filter, settings)
- [ ] Sheet modals (`.sheet`) are used for non-critical content (can be dismissed by swiping down)
- [ ] Full-screen modals are used only for immersive experiences (camera, media player)
- [ ] Modals have a clear dismiss action (Cancel, Done, X, or swipe down)
- [ ] Modals don't stack more than one level deep (avoid modal on modal)
- [ ] Dismiss confirmation is shown when the user has unsaved changes
- [ ] Modal presentations use appropriate detents (`.medium`, `.large`) for sheets

### Search
- [ ] Search is accessible from a prominent location (search bar, tab, or navigation item)
- [ ] Search bar uses the system `UISearchController` or SwiftUI `.searchable`
- [ ] Search results update in real-time or with minimal delay
- [ ] Empty search state provides suggestions or recent searches
- [ ] No-results state has a clear message (not just a blank screen)
- [ ] Search scope bars are used when searching across multiple categories
- [ ] Search is dismissible (Cancel button or swipe down)

---

## Controls

### Buttons
- [ ] Primary actions use filled/prominent buttons
- [ ] Secondary actions use tinted or outlined buttons
- [ ] Destructive actions use red/`.destructive` style with confirmation
- [ ] Button labels clearly describe the action (verbs: "Save", "Delete", "Share")
- [ ] Minimum touch target size is 44x44 points
- [ ] Buttons provide visual feedback on press (highlight state)
- [ ] Disabled buttons are visually distinct (dimmed) and not interactive
- [ ] Icon-only buttons have accessibility labels

### Toggles and Switches
- [ ] Standard `UISwitch` / `Toggle` is used for binary on/off settings
- [ ] Toggle state is immediately clear (on = green, off = gray)
- [ ] Toggling takes effect immediately (no "Save" button needed)
- [ ] Toggle label clearly describes what is being enabled/disabled

### Text Fields
- [ ] Text fields have clear placeholder text
- [ ] Appropriate keyboard type is set (`.emailAddress`, `.numberPad`, `.URL`, etc.)
- [ ] Text fields support autocorrect and auto-capitalization where appropriate
- [ ] Secure text entry is used for passwords
- [ ] Clear button is available for text fields with content
- [ ] Input validation provides real-time feedback (not just on submit)
- [ ] Error states are clearly indicated (red border, error message)
- [ ] Text fields are not obscured by the keyboard (scroll or adjust layout)

### Pickers and Selection
- [ ] Standard pickers are used for bounded selections (date, time, options)
- [ ] Date pickers use the compact or inline style (not the old scroll wheel for most cases)
- [ ] Segmented controls are used for 2-5 mutually exclusive options
- [ ] Menus (`.menu`) are used for actions and selections on iOS 14+
- [ ] Action sheets are used for a set of actions triggered by a control
- [ ] Selection state is visually clear (checkmark, highlight, fill)

---

## Content

### Lists
- [ ] Standard list styles are used (`UITableView` / SwiftUI `List`)
- [ ] List rows have comfortable height (44pt minimum for tappable rows)
- [ ] Swipe actions are provided for common operations (delete, archive, flag)
- [ ] Leading swipe actions are used for positive actions (pin, mark as read)
- [ ] Trailing swipe actions are used for destructive or dismissive actions (delete, archive)
- [ ] Pull-to-refresh is available for server-fetched content
- [ ] Section headers group related content logically
- [ ] Disclosure indicators (`>`) are shown for rows that navigate to detail views
- [ ] Multi-select is supported for batch operations where appropriate

### Grids
- [ ] Grid layouts use consistent spacing and sizing
- [ ] Grid items are tappable with clear feedback
- [ ] Grid adapts to different screen sizes (different column counts)
- [ ] Grid uses lazy loading for large datasets (`LazyVGrid` / `UICollectionView`)

### Empty States
- [ ] Every list/collection has an empty state (not just a blank screen)
- [ ] Empty states include an illustration or icon, explanatory text, and a call-to-action
- [ ] Empty states guide the user toward the next step ("Add your first item")
- [ ] Empty states are visually centered and well-designed (not an afterthought)

### Loading States
- [ ] Loading indicators are shown when content is being fetched
- [ ] Skeleton screens or shimmer effects are used for content-heavy screens (preferred over spinners)
- [ ] Activity indicators use the system style (`UIActivityIndicatorView` / `ProgressView`)
- [ ] Long-running operations show determinate progress when possible
- [ ] Loading states don't block the entire UI (use inline loading where possible)
- [ ] Error states with retry options are shown when loading fails

---

## System Integration

### Notifications
- [ ] Permission is requested in context (not on first launch)
- [ ] A pre-permission screen explains the value of notifications before the system prompt
- [ ] Notification content is meaningful and actionable
- [ ] Notification categories and actions are defined for common responses
- [ ] Rich notifications (images, media) are used where appropriate
- [ ] Notification grouping is configured by thread or category
- [ ] Users can customize notification preferences within the app
- [ ] Badge counts are accurate and updated promptly
- [ ] Time-sensitive notifications are used only for truly time-critical alerts
- [ ] App handles notification tap by navigating to relevant content

### Widgets
- [ ] Widgets show glanceable, relevant information (not interactive forms)
- [ ] Multiple widget sizes are supported (small, medium, large, extra large)
- [ ] Widget content is updated at appropriate intervals
- [ ] Widget tap deep-links to relevant content in the app
- [ ] Widget design is clean and uncluttered for each size
- [ ] Widgets use the system font and respect Dynamic Type

### Shortcuts and Siri
- [ ] App Shortcuts are defined for common actions (if applicable)
- [ ] Shortcuts have clear, concise phrases
- [ ] Shortcut results are displayed correctly in the Shortcuts app
- [ ] Siri suggestions surface relevant app actions

### ShareSheet
- [ ] Standard share sheet (`UIActivityViewController`) is used for sharing content
- [ ] Shared content is formatted correctly for common targets (Messages, Mail, social media)
- [ ] Custom share actions are provided only when they add clear value
- [ ] Share sheet is accessible from contextually appropriate locations

---

## Accessibility

### VoiceOver
- [ ] All interactive elements are accessible via VoiceOver
- [ ] All images have meaningful `accessibilityLabel` descriptions
- [ ] Decorative images are marked with `accessibilityElementsHidden = true` or `isAccessibilityElement = false`
- [ ] Custom views implement proper accessibility traits (`.button`, `.header`, `.link`, `.adjustable`)
- [ ] VoiceOver navigation order is logical (top to bottom, left to right)
- [ ] Grouped elements use `accessibilityElement(children: .combine)` where appropriate
- [ ] Custom actions are provided for complex interactions (e.g., swipe actions exposed as accessibility custom actions)
- [ ] Modal views trap VoiceOver focus correctly
- [ ] Screen changes are announced with `UIAccessibility.post(notification: .screenChanged)`
- [ ] Value changes are announced with `.announcement` notifications

### Dynamic Type
- [ ] All text scales with Dynamic Type (preferably using semantic text styles)
- [ ] Layouts adapt to larger text sizes (text wraps, scrolls, or adjusts)
- [ ] UI doesn't break at the largest accessibility sizes (AX5)
- [ ] Important information is not clipped at large text sizes
- [ ] Images and icons scale proportionally with text (optional but recommended)

### Color Contrast
- [ ] Body text has at least 4.5:1 contrast ratio against its background
- [ ] Large text (18pt+ regular, 14pt+ bold) has at least 3:1 contrast ratio
- [ ] UI components (borders, icons, focus indicators) have at least 3:1 contrast ratio
- [ ] Placeholder text has sufficient contrast (or uses alternative indication)
- [ ] Links are distinguishable from body text by more than just color (underline or bold)

### Motion
- [ ] Animations respect `UIAccessibility.isReduceMotionEnabled` / `@Environment(\.accessibilityReduceMotion)`
- [ ] Essential animations (loading indicators) continue even with Reduce Motion enabled
- [ ] Parallax and spring animations are reduced or removed when Reduce Motion is on
- [ ] Auto-playing video or animation can be paused
- [ ] Screen transitions are simplified with Reduce Motion (cross-dissolve instead of slide)

### Other Accessibility
- [ ] Touch targets are at least 44x44 points
- [ ] All functionality is available without requiring fine motor skills (no tiny targets, no complex gestures as the only input)
- [ ] Text is selectable where useful (addresses, codes, error messages)
- [ ] Audio content provides captions or transcripts
- [ ] `accessibilityIgnoresInvertColors` is set on images and videos
- [ ] Bold Text preference is respected (use semantic font weights)
- [ ] Smart Invert Colors doesn't break the UI (images and media marked correctly)

---

## Privacy

### Permission Prompts
- [ ] Camera permission is requested only when the user initiates a camera action
- [ ] Location permission is requested only when the user needs a location-based feature
- [ ] Notification permission is requested after explaining the value (not on first launch)
- [ ] Photo library permission uses the limited access option (`.readWrite` only when needed)
- [ ] Every permission request has a clear, specific usage description in Info.plist
- [ ] App works gracefully when any permission is denied (doesn't crash or show blank screens)
- [ ] Settings deep-link is provided when a denied permission is needed for a feature

### Data Transparency
- [ ] Privacy policy is accessible from within the app (usually in Settings/Profile)
- [ ] Data collection is clearly disclosed to users
- [ ] Account deletion is available from within the app
- [ ] Data export / portability is available (recommended for GDPR)
- [ ] Third-party data sharing is disclosed and requires consent
- [ ] Analytics and tracking can be opted out of
- [ ] Privacy nutrition labels in App Store Connect accurately reflect actual data collection
- [ ] App Tracking Transparency prompt is shown before any cross-app tracking
- [ ] Privacy manifests (`PrivacyInfo.xcprivacy`) are included and accurate

---

## Performance and Quality

### Launch
- [ ] App launches and is interactive within 2-3 seconds
- [ ] Launch screen transitions smoothly to the first screen
- [ ] No blank/white flash between launch screen and initial content
- [ ] App handles first launch vs returning user appropriately

### Responsiveness
- [ ] Touch interactions respond immediately (within 100ms visual feedback)
- [ ] Animations run at 60fps (120fps on ProMotion devices)
- [ ] Scrolling is smooth with no stuttering or dropped frames
- [ ] Network requests don't block the main thread
- [ ] Background tasks don't degrade UI performance

### Error Handling
- [ ] Network errors show user-friendly messages (not technical error codes)
- [ ] Offline state is handled gracefully (cached content shown, clear offline indicator)
- [ ] Invalid input shows helpful error messages (what went wrong, how to fix it)
- [ ] Unrecoverable errors provide a recovery path (retry, contact support)
- [ ] App never shows raw stack traces, HTTP status codes, or technical errors to users

### State Preservation
- [ ] App preserves state when backgrounded and resumed
- [ ] In-progress forms are not lost when the app is interrupted
- [ ] Scroll position is maintained when returning to a screen
- [ ] Tab state is preserved independently per tab
