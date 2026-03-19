# Fastlane Setup and Reference

Fastlane automates building, testing, and releasing iOS (and Android) apps. This reference covers installation, configuration, and all major tools.

---

## Installation and Gemfile Setup

### Install via Bundler (recommended)

Create a `Gemfile` at the project root:

```ruby
source "https://rubygems.org"

gem "fastlane", "~> 2.225"
gem "cocoapods", "~> 1.16"

# Optional plugins
plugins_path = File.join(File.dirname(__FILE__), 'fastlane', 'Pluginfile')
eval_gemfile(plugins_path) if File.exist?(plugins_path)
```

Then install:

```bash
bundle install
```

Always run Fastlane via Bundler to ensure version consistency:

```bash
bundle exec fastlane ios beta
```

### Initialize Fastlane

```bash
bundle exec fastlane init
```

This creates:
- `fastlane/Fastfile` -- Lane definitions.
- `fastlane/Appfile` -- App metadata (app identifier, Apple ID, team).
- `fastlane/Matchfile` -- Code signing configuration (if using match).

### Appfile

```ruby
# fastlane/Appfile
app_identifier("com.example.myapp")     # Bundle ID
apple_id("dev@example.com")             # Apple ID email
team_id("ABCDE12345")                   # Apple Developer Team ID
itc_team_id("123456789")                # App Store Connect Team ID (if multiple)
```

---

## Fastfile Structure

### Basic Structure

```ruby
# fastlane/Fastfile
default_platform(:ios)

platform :ios do

  # ---------- BEFORE ALL ----------
  before_all do
    # Runs before every lane
    ensure_git_status_clean
  end

  # ---------- TEST LANE ----------
  desc "Run all tests"
  lane :test do
    scan(
      scheme: "MyApp",
      devices: ["iPhone 16"],
      code_coverage: true,
      output_types: "junit,html",
      output_directory: "build/reports"
    )
  end

  # ---------- BETA LANE ----------
  desc "Build and push to TestFlight"
  lane :beta do
    # 1. Increment build number
    increment_build_number(
      build_number: ENV["GITHUB_RUN_NUMBER"] || (latest_testflight_build_number + 1)
    )

    # 2. Install code signing
    match(type: "appstore", readonly: is_ci)

    # 3. Build the app
    gym(
      scheme: "MyApp",
      export_method: "app-store",
      output_directory: "build",
      output_name: "MyApp.ipa",
      clean: true,
      xcargs: "-allowProvisioningUpdates"
    )

    # 4. Upload to TestFlight
    pilot(
      skip_waiting_for_build_processing: true,
      changelog: changelog_from_git_commits(
        commits_count: 10,
        merge_commit_filtering: "exclude_merges"
      ),
      groups: ["Internal Testers"]
    )

    # 5. Tag the release
    add_git_tag(tag: "beta/#{get_version_number}/#{get_build_number}")
    push_git_tags
  end

  # ---------- RELEASE LANE ----------
  desc "Deploy to App Store"
  lane :release do
    # 1. Ensure we're on main
    ensure_git_branch(branch: "main")

    # 2. Run tests first
    test

    # 3. Increment version
    increment_version_number(bump_type: "patch")
    increment_build_number(
      build_number: latest_testflight_build_number + 1
    )

    # 4. Build
    match(type: "appstore", readonly: is_ci)
    gym(scheme: "MyApp", export_method: "app-store")

    # 5. Upload to App Store
    deliver(
      force: true,
      submit_for_review: true,
      automatic_release: false,          # Manual release after approval
      submission_information: {
        add_id_info_uses_idfa: false
      },
      phased_release: true
    )

    # 6. Commit version bump
    commit_version_bump(message: "Release #{get_version_number}")
    push_to_git_remote
  end

  # ---------- ERROR HANDLING ----------
  error do |lane, exception|
    # Notify on failure
    slack(
      message: "Fastlane failed: #{exception.message}",
      slack_url: ENV["SLACK_WEBHOOK"],
      success: false,
      default_payloads: [:lane, :git_branch, :git_author]
    )
  end
end
```

### Private Lanes

Lanes prefixed with `private_lane` are not listed in `fastlane lanes` and cannot be called directly:

```ruby
private_lane :setup_signing do |options|
  match(type: options[:type], readonly: is_ci)
end
```

---

## match: Code Signing

`match` implements the codesigning.guide concept: store certificates and profiles in a shared location, encrypted.

### Storage Options

1. **Git repo** (default): A private Git repo stores encrypted `.p12` and `.mobileprovision` files.
2. **S3 bucket**: Store in AWS S3 for teams that prefer cloud storage.
3. **Google Cloud Storage**: Similar to S3 but on GCP.

### Initial Setup

```bash
bundle exec fastlane match init
```

This creates `fastlane/Matchfile`:

```ruby
# fastlane/Matchfile
git_url("https://github.com/myorg/certificates.git")
storage_mode("git")
type("appstore")                        # Default type
app_identifier("com.example.myapp")
username("dev@example.com")
team_id("ABCDE12345")
```

### Creating Certificates and Profiles

```bash
# Development (for local device testing)
bundle exec fastlane match development

# Ad-hoc (for internal distribution)
bundle exec fastlane match adhoc

# App Store (for TestFlight and App Store)
bundle exec fastlane match appstore
```

### Using match in CI

Always use `readonly: true` in CI to prevent creating new certificates:

```ruby
match(
  type: "appstore",
  readonly: true,
  git_basic_authorization: ENV["MATCH_GIT_BASIC_AUTHORIZATION"],
  keychain_name: "fastlane_keychain",
  keychain_password: "temppassword"
)
```

### CI Keychain Setup

Create a temporary keychain in CI before running match:

```ruby
before_all do
  if is_ci
    create_keychain(
      name: "fastlane_keychain",
      password: "temppassword",
      default_keychain: true,
      unlock: true,
      timeout: 3600
    )
  end
end
```

### S3 Storage

```ruby
# Matchfile
storage_mode("s3")
s3_region("us-east-1")
s3_bucket("my-certificates-bucket")
s3_access_key(ENV["AWS_ACCESS_KEY_ID"])
s3_secret_access_key(ENV["AWS_SECRET_ACCESS_KEY"])
```

### Revoking and Regenerating

```bash
# Nuke all certificates and profiles (use with caution!)
bundle exec fastlane match nuke development
bundle exec fastlane match nuke appstore

# Then recreate
bundle exec fastlane match appstore
```

---

## gym: Building

`gym` (alias: `build_app`) wraps `xcodebuild` to produce `.ipa` files.

### Common Options

```ruby
gym(
  # Project / Workspace
  workspace: "ios/MyApp.xcworkspace",   # or project: "MyApp.xcodeproj"
  scheme: "MyApp",

  # Build Configuration
  configuration: "Release",             # "Debug" or "Release"
  clean: true,                          # Clean before building

  # Export
  export_method: "app-store",           # "app-store", "ad-hoc", "development", "enterprise"
  export_options: {                     # Custom export options plist
    compileBitcode: false,
    uploadSymbols: true
  },

  # Output
  output_directory: "build",
  output_name: "MyApp.ipa",

  # Xcode settings
  xcargs: "-allowProvisioningUpdates -parallelizeTargets",
  derived_data_path: "build/DerivedData",

  # Code signing (if not using match)
  codesigning_identity: "Apple Distribution: My Company (ABCDE12345)",
  export_team_id: "ABCDE12345",

  # Performance
  disable_xcpretty: false,              # Set true for raw xcodebuild output
  xcpretty_formatter: "xcpretty-actions-formatter"  # Better CI output
)
```

### Export Methods

| Method | Use Case |
|--------|----------|
| `app-store` | TestFlight and App Store distribution |
| `ad-hoc` | Direct install on registered devices |
| `development` | Debug builds on registered devices |
| `enterprise` | Enterprise (in-house) distribution |

### Build for Simulator

```ruby
gym(
  scheme: "MyApp",
  configuration: "Debug",
  destination: "generic/platform=iOS Simulator",
  skip_archive: true                     # Just build, don't archive
)
```

---

## pilot: TestFlight

`pilot` (alias: `upload_to_testflight`) manages TestFlight builds and testers.

### Upload a Build

```ruby
pilot(
  ipa: "build/MyApp.ipa",               # Path to IPA (default: searches current dir)
  changelog: "Bug fixes and improvements",
  skip_waiting_for_build_processing: true,  # Don't wait for Apple to process
  distribute_external: false,            # Don't send to external testers yet

  # TestFlight groups
  groups: ["Internal Testers", "QA Team"],

  # App Store Connect authentication
  api_key_path: "fastlane/asc_api_key.json",

  # Or via App Store Connect API key inline
  api_key: {
    key_id: ENV["ASC_KEY_ID"],
    issuer_id: ENV["ASC_ISSUER_ID"],
    key: ENV["ASC_API_KEY"],             # .p8 key content
    in_house: false
  }
)
```

### Distribute to External Testers

```ruby
pilot(
  distribute_external: true,
  groups: ["Beta Testers"],
  changelog: "New features: ...",
  demo_account_required: true,
  beta_app_review_info: {
    contact_email: "dev@example.com",
    contact_first_name: "John",
    contact_last_name: "Doe",
    contact_phone: "+1-555-0100"
  }
)
```

### Manage Testers

```bash
# List builds
bundle exec fastlane pilot builds

# Add a tester
bundle exec fastlane pilot add email:tester@example.com group:"Beta Testers"

# Remove a tester
bundle exec fastlane pilot remove email:tester@example.com
```

---

## deliver: App Store Submission

`deliver` uploads the app, metadata, and screenshots to App Store Connect.

### Initialize

```bash
bundle exec fastlane deliver init
```

This creates a `fastlane/metadata/` directory with text files for each locale and a `fastlane/screenshots/` directory.

### Directory Structure

```
fastlane/
  metadata/
    en-US/
      name.txt                # App name
      subtitle.txt            # App subtitle
      description.txt         # Full description
      keywords.txt            # Comma-separated keywords
      release_notes.txt       # What's new
      promotional_text.txt    # Promotional text (can update without review)
      privacy_url.txt
      support_url.txt
      marketing_url.txt
    review_information/
      notes.txt               # Notes for reviewer
      demo_user.txt           # Demo account username
      demo_password.txt       # Demo account password
  screenshots/
    en-US/
      iPhone 16 Pro Max-01.png
      iPhone 16 Pro Max-02.png
      iPad Pro (12.9-inch)-01.png
```

### Usage

```ruby
deliver(
  ipa: "build/MyApp.ipa",
  force: true,                           # Skip HTML preview
  submit_for_review: true,
  automatic_release: false,              # Don't auto-release after approval
  phased_release: true,                  # 7-day phased rollout

  # Skip uploading screenshots (faster if unchanged)
  skip_screenshots: true,

  # Submission information
  submission_information: {
    add_id_info_uses_idfa: false,
    export_compliance_uses_encryption: false,
    export_compliance_encryption_updated: false
  },

  # App Review contact
  app_review_information: {
    notes: "Demo account: test@example.com / password123",
    demo_user: "test@example.com",
    demo_password: "password123"
  },

  # Price tier (0 = free)
  price_tier: 0,

  # App rating
  app_rating_config_path: "fastlane/rating_config.json",

  # Authentication
  api_key_path: "fastlane/asc_api_key.json"
)
```

### Upload Only Metadata (no binary)

```bash
bundle exec fastlane deliver --skip_binary_upload --skip_screenshots
```

---

## scan: Test Execution

`scan` (alias: `run_tests`) runs your test suite and generates reports.

### Usage

```ruby
scan(
  workspace: "ios/MyApp.xcworkspace",
  scheme: "MyApp",
  devices: ["iPhone 16", "iPhone SE (3rd generation)"],
  clean: true,
  code_coverage: true,

  # Output
  output_types: "junit,html",
  output_directory: "build/reports",
  output_files: "tests.junit,tests.html",

  # Behavior
  fail_build: true,                      # Fail the lane if tests fail
  skip_build: false,                     # Set true if already built
  parallel_testing: true,                # Run test classes in parallel

  # Xcode settings
  xcargs: "-maximum-concurrent-test-simulator-destinations 2",
  derived_data_path: "build/DerivedData",

  # Formatting
  formatter: "xcpretty-actions-formatter"
)
```

---

## App Store Connect API Key

The recommended authentication method. Create a key in App Store Connect under Users and Access > Keys.

### Create the JSON file

```json
{
  "key_id": "ABC123DEF4",
  "issuer_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "key": "-----BEGIN EC PRIVATE KEY-----\n...\n-----END EC PRIVATE KEY-----",
  "in_house": false
}
```

### Use in Fastfile

```ruby
lane :beta do
  api_key = app_store_connect_api_key(
    key_id: ENV["ASC_KEY_ID"],
    issuer_id: ENV["ASC_ISSUER_ID"],
    key_content: ENV["ASC_API_KEY"],
    is_key_content_base64: true,
    in_house: false
  )

  pilot(api_key: api_key)
end
```

---

## Common Fastlane Errors and Troubleshooting

### "Could not find a matching code signing identity"
**Cause**: The certificate isn't installed in the keychain.
**Fix**: Run `match` with the correct type. In CI, ensure the keychain is created and unlocked before `match`.

### "No profiles for 'com.example.myapp' were found"
**Cause**: No provisioning profile matches the bundle ID and certificate.
**Fix**: Run `match` to create the profile, or check that the bundle ID in `Appfile` matches the project.

### "Timed out waiting for the build to finish processing"
**Cause**: `pilot` is waiting for Apple to process the build, which can take 15-30 minutes.
**Fix**: Use `skip_waiting_for_build_processing: true` in CI. The build will still appear in TestFlight after processing.

### "The request timed out" during upload
**Cause**: Large IPA or slow network.
**Fix**: Increase timeout with `DELIVER_ITMSTRANSPORTER_ADDITIONAL_UPLOAD_PARAMETERS="-t DAV"` environment variable. Or use `FASTLANE_ITUNES_TRANSPORTER_USE_SHELL_SCRIPT=1`.

### "Your session has expired"
**Cause**: Apple ID session cookies expired (2FA required).
**Fix**: Use App Store Connect API key instead of Apple ID authentication. This eliminates session issues entirely.

### "gym: build failed"
**Fix**: Run with `disable_xcpretty: true` to see the raw xcodebuild output. Common causes: missing provisioning profile, Swift compiler errors, linker errors from missing frameworks.

### "match: Encryption password incorrect"
**Cause**: `MATCH_PASSWORD` environment variable doesn't match the password used to encrypt the repo.
**Fix**: Verify the `MATCH_PASSWORD` secret. If lost, nuke and recreate: `match nuke` followed by `match appstore`.

### Slow builds in CI
**Fixes**:
- Use `clean: false` in `gym` if DerivedData is cached.
- Set `derived_data_path` to a cacheable location.
- Use `skip_build: true` in `scan` if you already built with `gym`.
- Parallelize tests with `parallel_testing: true`.
- Use `xcpretty` (default) to reduce log I/O overhead.
