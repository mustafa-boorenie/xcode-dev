# GitHub Actions Workflow Templates for iOS

Ready-to-use workflow templates for building, testing, and deploying iOS and React Native apps.

---

## 1. Basic iOS Build + Test

Builds the Xcode project and runs unit tests on every push and PR.

```yaml
name: iOS Build & Test

on:
  push:
    branches: [main, development]
  pull_request:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build-and-test:
    runs-on: macos-14                    # Apple Silicon runner (M1)
    timeout-minutes: 30

    steps:
      # 1. Check out the repository
      - name: Checkout
        uses: actions/checkout@v4

      # 2. Select the correct Xcode version
      - name: Select Xcode
        uses: maxim-lobanov/setup-xcode@v1
        with:
          xcode-version: '16.2'

      # 3. Cache CocoaPods
      - name: Cache Pods
        uses: actions/cache@v4
        with:
          path: ios/Pods
          key: pods-${{ runner.os }}-${{ hashFiles('ios/Podfile.lock') }}
          restore-keys: |
            pods-${{ runner.os }}-

      # 4. Install CocoaPods dependencies
      - name: Install Pods
        working-directory: ios
        run: pod install --repo-update

      # 5. Build the project (no code signing for CI test builds)
      - name: Build
        run: |
          xcodebuild build-for-testing \
            -workspace ios/MyApp.xcworkspace \
            -scheme MyApp \
            -destination 'platform=iOS Simulator,name=iPhone 16,OS=18.2' \
            -configuration Debug \
            CODE_SIGN_IDENTITY="" \
            CODE_SIGNING_REQUIRED=NO \
            | xcpretty

      # 6. Run tests
      - name: Test
        run: |
          xcodebuild test-without-building \
            -workspace ios/MyApp.xcworkspace \
            -scheme MyApp \
            -destination 'platform=iOS Simulator,name=iPhone 16,OS=18.2' \
            -resultBundlePath TestResults.xcresult \
            | xcpretty

      # 7. Upload test results as artifact
      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: TestResults.xcresult
```

---

## 2. Build + Deploy to TestFlight via Fastlane

Full pipeline that builds, signs, and uploads to TestFlight on pushes to `main`.

```yaml
name: Deploy to TestFlight

on:
  push:
    branches: [main]
  workflow_dispatch:                      # Allow manual trigger

concurrency:
  group: deploy-testflight
  cancel-in-progress: false              # Don't cancel in-progress deployments

jobs:
  deploy:
    runs-on: macos-14
    timeout-minutes: 45

    env:
      # Fastlane match credentials
      MATCH_GIT_BASIC_AUTHORIZATION: ${{ secrets.MATCH_GIT_BASIC_AUTHORIZATION }}
      MATCH_PASSWORD: ${{ secrets.MATCH_PASSWORD }}
      # App Store Connect API key
      APP_STORE_CONNECT_API_KEY_KEY_ID: ${{ secrets.ASC_KEY_ID }}
      APP_STORE_CONNECT_API_KEY_ISSUER_ID: ${{ secrets.ASC_ISSUER_ID }}
      APP_STORE_CONNECT_API_KEY_KEY: ${{ secrets.ASC_API_KEY }}
      # Fastlane
      FASTLANE_XCODEBUILD_SETTINGS_TIMEOUT: 60

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Select Xcode
        uses: maxim-lobanov/setup-xcode@v1
        with:
          xcode-version: '16.2'

      # Cache Ruby gems (for Fastlane)
      - name: Cache Gems
        uses: actions/cache@v4
        with:
          path: vendor/bundle
          key: gems-${{ runner.os }}-${{ hashFiles('Gemfile.lock') }}
          restore-keys: |
            gems-${{ runner.os }}-

      # Install Fastlane and dependencies
      - name: Install Gems
        run: |
          bundle config path vendor/bundle
          bundle install --jobs 4 --retry 3

      # Cache CocoaPods
      - name: Cache Pods
        uses: actions/cache@v4
        with:
          path: ios/Pods
          key: pods-${{ runner.os }}-${{ hashFiles('ios/Podfile.lock') }}
          restore-keys: |
            pods-${{ runner.os }}-

      - name: Install Pods
        working-directory: ios
        run: bundle exec pod install --repo-update

      # Set build number from GitHub run number
      - name: Set Build Number
        run: |
          cd ios
          agvtool new-version -all ${{ github.run_number }}

      # Run Fastlane beta lane
      - name: Build and Upload to TestFlight
        run: bundle exec fastlane ios beta

      # Notify on success
      - name: Notify Slack
        if: success()
        uses: slackapi/slack-github-action@v2
        with:
          webhook: ${{ secrets.SLACK_WEBHOOK }}
          webhook-type: incoming-webhook
          payload: |
            {
              "text": "TestFlight build #${{ github.run_number }} uploaded successfully from ${{ github.ref_name }}"
            }

      # Notify on failure
      - name: Notify Failure
        if: failure()
        uses: slackapi/slack-github-action@v2
        with:
          webhook: ${{ secrets.SLACK_WEBHOOK }}
          webhook-type: incoming-webhook
          payload: |
            {
              "text": "TestFlight build FAILED for ${{ github.ref_name }}. Check: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
            }
```

---

## 3. Build + Deploy via EAS

For Expo/React Native projects using EAS Build and Submit.

```yaml
name: EAS Build & Submit

on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      profile:
        description: 'Build profile'
        required: true
        default: 'production'
        type: choice
        options:
          - development
          - preview
          - production
      platform:
        description: 'Platform'
        required: true
        default: 'ios'
        type: choice
        options:
          - ios
          - android
          - all

jobs:
  build:
    runs-on: ubuntu-latest              # EAS builds happen in the cloud, runner just triggers
    timeout-minutes: 60

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # Set up Node.js
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      # Install dependencies
      - name: Install Dependencies
        run: npm ci

      # Set up EAS CLI
      - name: Setup EAS
        uses: expo/expo-github-action@v8
        with:
          eas-version: latest
          token: ${{ secrets.EXPO_TOKEN }}

      # Determine profile and platform
      - name: Set Build Parameters
        id: params
        run: |
          PROFILE="${{ github.event.inputs.profile || 'production' }}"
          PLATFORM="${{ github.event.inputs.platform || 'ios' }}"
          echo "profile=$PROFILE" >> $GITHUB_OUTPUT
          echo "platform=$PLATFORM" >> $GITHUB_OUTPUT

      # Trigger EAS Build
      - name: Build
        run: |
          eas build \
            --profile ${{ steps.params.outputs.profile }} \
            --platform ${{ steps.params.outputs.platform }} \
            --non-interactive \
            --auto-submit

      # The --auto-submit flag will automatically submit to App Store Connect
      # after a successful build if autoSubmit is configured in eas.json
```

---

## 4. PR Checks (Build + Test + Lint)

Runs on every pull request to catch issues before merge.

```yaml
name: PR Checks

on:
  pull_request:
    branches: [main, development]

concurrency:
  group: pr-${{ github.event.pull_request.number }}
  cancel-in-progress: true              # Cancel previous runs for the same PR

jobs:
  # ---------- Lint & Type Check ----------
  lint:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci

      - name: TypeScript Check
        run: npx tsc --noEmit

      - name: ESLint
        run: npx eslint . --max-warnings 0

      - name: Prettier Check
        run: npx prettier --check .

  # ---------- Unit Tests ----------
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci

      - name: Run Tests
        run: npm test -- --coverage --ci

      - name: Upload Coverage
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/

  # ---------- iOS Build Check ----------
  ios-build:
    runs-on: macos-14
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4

      - uses: maxim-lobanov/setup-xcode@v1
        with:
          xcode-version: '16.2'

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci

      # For Expo projects: prebuild to generate native code
      - name: Prebuild
        run: npx expo prebuild --platform ios --clean

      - name: Cache Pods
        uses: actions/cache@v4
        with:
          path: ios/Pods
          key: pods-${{ runner.os }}-${{ hashFiles('ios/Podfile.lock') }}

      - name: Install Pods
        working-directory: ios
        run: pod install --repo-update

      # Build for simulator (no signing needed)
      - name: Build for Simulator
        run: |
          xcodebuild build \
            -workspace ios/MyApp.xcworkspace \
            -scheme MyApp \
            -destination 'platform=iOS Simulator,name=iPhone 16,OS=18.2' \
            -configuration Debug \
            CODE_SIGN_IDENTITY="" \
            CODE_SIGNING_REQUIRED=NO \
            | xcpretty
```

---

## 5. Nightly / Scheduled Builds

Runs a full build and test suite on a schedule (e.g., every night at 2 AM UTC).

```yaml
name: Nightly Build

on:
  schedule:
    - cron: '0 2 * * *'                 # Every day at 2:00 AM UTC
  workflow_dispatch:                      # Also allow manual trigger

jobs:
  nightly:
    runs-on: macos-14
    timeout-minutes: 60

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          ref: development               # Build from development branch

      - uses: maxim-lobanov/setup-xcode@v1
        with:
          xcode-version: '16.2'

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci

      - name: Prebuild
        run: npx expo prebuild --platform ios --clean

      - name: Install Pods
        working-directory: ios
        run: pod install --repo-update

      # Run full test suite including UI tests
      - name: Run All Tests
        run: |
          xcodebuild test \
            -workspace ios/MyApp.xcworkspace \
            -scheme MyApp \
            -destination 'platform=iOS Simulator,name=iPhone 16,OS=18.2' \
            -destination 'platform=iOS Simulator,name=iPhone SE (3rd generation),OS=18.2' \
            -resultBundlePath NightlyResults.xcresult \
            | xcpretty

      - name: Upload Results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: nightly-test-results-${{ github.run_number }}
          path: NightlyResults.xcresult
          retention-days: 14

      # Build the IPA for smoke testing
      - name: Build IPA
        run: |
          xcodebuild archive \
            -workspace ios/MyApp.xcworkspace \
            -scheme MyApp \
            -destination 'generic/platform=iOS Simulator' \
            -archivePath build/MyApp.xcarchive \
            CODE_SIGN_IDENTITY="" \
            CODE_SIGNING_REQUIRED=NO

      - name: Notify on Failure
        if: failure()
        uses: slackapi/slack-github-action@v2
        with:
          webhook: ${{ secrets.SLACK_WEBHOOK }}
          webhook-type: incoming-webhook
          payload: |
            {
              "text": "Nightly build FAILED. Check: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
            }
```

---

## 6. Matrix Builds (Multiple Xcode Versions)

Test against multiple Xcode versions to ensure compatibility.

```yaml
name: Matrix Build

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-matrix:
    strategy:
      fail-fast: false                   # Don't cancel other jobs if one fails
      matrix:
        include:
          - xcode: '15.4'
            runner: macos-14
            ios-version: '17.5'
            device: 'iPhone 15'
          - xcode: '16.0'
            runner: macos-14
            ios-version: '18.0'
            device: 'iPhone 16'
          - xcode: '16.2'
            runner: macos-15
            ios-version: '18.2'
            device: 'iPhone 16 Pro'

    runs-on: ${{ matrix.runner }}
    timeout-minutes: 30

    name: Xcode ${{ matrix.xcode }} / iOS ${{ matrix.ios-version }}

    steps:
      - uses: actions/checkout@v4

      - name: Select Xcode ${{ matrix.xcode }}
        uses: maxim-lobanov/setup-xcode@v1
        with:
          xcode-version: ${{ matrix.xcode }}

      - name: Print Xcode Version
        run: xcodebuild -version

      - name: Cache Pods
        uses: actions/cache@v4
        with:
          path: ios/Pods
          key: pods-${{ runner.os }}-xcode${{ matrix.xcode }}-${{ hashFiles('ios/Podfile.lock') }}

      - name: Install Pods
        working-directory: ios
        run: pod install --repo-update

      - name: Build & Test
        run: |
          xcodebuild test \
            -workspace ios/MyApp.xcworkspace \
            -scheme MyApp \
            -destination 'platform=iOS Simulator,name=${{ matrix.device }},OS=${{ matrix.ios-version }}' \
            -configuration Debug \
            CODE_SIGN_IDENTITY="" \
            CODE_SIGNING_REQUIRED=NO \
            | xcpretty

      - name: Upload Results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: results-xcode-${{ matrix.xcode }}
          path: build/reports/
```

---

## Tips for All Workflows

### Secrets Required

| Secret | Purpose |
|--------|---------|
| `MATCH_GIT_BASIC_AUTHORIZATION` | Base64 of `username:token` for match Git repo |
| `MATCH_PASSWORD` | Encryption password for match |
| `ASC_KEY_ID` | App Store Connect API Key ID |
| `ASC_ISSUER_ID` | App Store Connect Issuer ID |
| `ASC_API_KEY` | App Store Connect `.p8` key contents (base64) |
| `EXPO_TOKEN` | Expo access token for EAS CLI |
| `SLACK_WEBHOOK` | Slack incoming webhook URL |

### Performance Tips

1. Use `macos-14` or `macos-15` for Apple Silicon runners (2-3x faster than Intel).
2. Cache aggressively: CocoaPods, SPM, node_modules, Ruby gems.
3. Use `concurrency` groups with `cancel-in-progress: true` on PR checks.
4. Use `xcpretty` to reduce log verbosity (pipe xcodebuild output through it).
5. Set `timeout-minutes` to prevent stuck builds from consuming runner minutes.
6. Use `--parallel-testing-enabled YES` for xcodebuild test to run test classes in parallel.
