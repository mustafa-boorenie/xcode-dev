# EAS Build Configuration Deep-Dive

## eas.json Full Schema

The `eas.json` file lives at the project root and defines build and submit profiles.

```jsonc
{
  "cli": {
    "version": ">= 13.0.0",          // Minimum EAS CLI version required
    "requireCommit": true              // Require clean git state before building
  },
  "build": {
    // ---------- DEVELOPMENT PROFILE ----------
    "development": {
      "developmentClient": true,       // Build a dev client (not Expo Go)
      "distribution": "internal",      // Ad-hoc distribution (requires UDIDs)
      "channel": "development",        // EAS Update channel for OTA updates
      "ios": {
        "simulator": false,            // Set true for simulator-only builds
        "buildConfiguration": "Debug", // Xcode build configuration
        "credentialsSource": "remote", // "remote" (EAS managed) or "local"
        "image": "macos-sonoma-14.4-xcode-16.0",  // Specific build image
        "resourceClass": "m-medium",   // "m-medium" (default) or "m-large" or "intel-medium"
        "env": {
          "API_URL": "https://dev-api.example.com"
        }
      }
    },

    // ---------- PREVIEW PROFILE ----------
    "preview": {
      "distribution": "internal",      // Ad-hoc for internal testers
      "channel": "preview",
      "autoIncrement": true,           // Auto-increment build number
      "ios": {
        "buildConfiguration": "Release",
        "credentialsSource": "remote"
      },
      "env": {
        "API_URL": "https://staging-api.example.com",
        "SENTRY_DSN": "https://..."
      }
    },

    // ---------- PRODUCTION PROFILE ----------
    "production": {
      "distribution": "store",         // App Store / Google Play
      "channel": "production",
      "autoIncrement": true,
      "ios": {
        "buildConfiguration": "Release",
        "credentialsSource": "remote",
        "autoIncrement": "buildNumber"  // "buildNumber" or "version"
      },
      "env": {
        "API_URL": "https://api.example.com"
      }
    },

    // ---------- SIMULATOR PROFILE ----------
    "simulator": {
      "developmentClient": true,
      "distribution": "internal",
      "ios": {
        "simulator": true              // Produces .app for simulator
      }
    }
  },

  "submit": {
    "production": {
      "ios": {
        "appleId": "dev@example.com",
        "ascAppId": "1234567890",      // App Store Connect app ID
        "appleTeamId": "ABCDE12345"
      }
    }
  }
}
```

## Profile Types

### development
- Builds a development client that connects to a local Metro bundler.
- Set `"developmentClient": true`.
- Distribution is typically `"internal"` (ad-hoc) or simulator.
- Ideal for developers testing native module changes.

### preview
- A release-mode build for internal QA testing.
- Uses `"distribution": "internal"` with ad-hoc signing.
- Testers install via a link (no TestFlight).
- Register device UDIDs with `eas device:create`.

### production
- The build destined for App Store review and release.
- Uses `"distribution": "store"` with App Store signing.
- Pair with `eas submit` for automated TestFlight/App Store upload.

## iOS-Specific Configuration

### autoIncrement

Automatically increments `CFBundleVersion` (build number) on each build:

```json
{
  "build": {
    "production": {
      "ios": {
        "autoIncrement": "buildNumber"
      }
    }
  }
}
```

Options:
- `"buildNumber"` -- increments the integer build number.
- `"version"` -- increments the patch version (e.g., 1.0.0 -> 1.0.1). Rarely used.
- `true` -- same as `"buildNumber"`.

### Simulator Builds

Create a simulator-compatible build (`.app` instead of `.ipa`):

```json
{
  "build": {
    "simulator": {
      "developmentClient": true,
      "distribution": "internal",
      "ios": {
        "simulator": true
      }
    }
  }
}
```

Run with: `eas build --profile simulator --platform ios`
Install with: `eas build:run --platform ios`

### Credentials Source

- `"remote"` (default): EAS manages certificates and provisioning profiles. First build prompts you to create or select credentials.
- `"local"`: You provide credentials via `credentials.json` at the project root. Useful for teams with existing Apple Developer Portal setups.

```json
// credentials.json (for local credentials)
{
  "ios": {
    "provisioningProfilePath": "./certs/profile.mobileprovision",
    "distributionCertificate": {
      "path": "./certs/dist.p12",
      "password": "CERT_PASSWORD"
    }
  }
}
```

### Build Image Selection

Specify a particular macOS/Xcode combination:

```json
{
  "ios": {
    "image": "macos-sonoma-14.4-xcode-16.0"
  }
}
```

List available images with `eas build:list --platform ios --status finished` or check the EAS Build docs.

### Resource Class

Control the build machine size:
- `"m-medium"`: Default Apple Silicon runner (M1, 4 CPU, 12 GB RAM).
- `"m-large"`: Larger Apple Silicon runner (M1, 8 CPU, 24 GB RAM). Faster builds.
- `"intel-medium"`: Intel-based runner. Rarely needed.

## Custom Build Steps

EAS Build supports custom build configs for advanced workflows. Create a YAML file (e.g., `custom-build.yml`):

```yaml
build:
  name: Custom iOS Build
  steps:
    - eas/checkout
    - eas/install_node_modules
    - run:
        name: Install CocoaPods
        command: cd ios && pod install
    - run:
        name: Run tests
        command: npm test
    - eas/configure_eas_update
    - eas/run_expo_doctor
    - eas/prebuild
    - eas/configure_ios_credentials
    - eas/generate_gymfile
    - eas/run_fastlane
    - eas/find_and_upload_build_artifacts
```

Reference it in `eas.json`:

```json
{
  "build": {
    "production": {
      "config": "custom-build.yml"
    }
  }
}
```

## Lifecycle Hooks

### prebuildCommand

Runs before `npx expo prebuild`:

```json
{
  "build": {
    "production": {
      "prebuildCommand": "npm run generate-config"
    }
  }
}
```

Common uses:
- Generate native code or config files.
- Patch native dependencies.
- Run code generation (GraphQL codegen, OpenAPI, etc.).

## Environment Variables and Secrets

### Inline env vars (eas.json)

```json
{
  "build": {
    "production": {
      "env": {
        "API_URL": "https://api.example.com",
        "FEATURE_FLAG_NEW_UI": "true"
      }
    }
  }
}
```

### EAS Secrets (sensitive values)

```bash
# Create a secret (stored encrypted on EAS servers)
eas secret:create --scope project --name SENTRY_AUTH_TOKEN --value "sntrys_..."

# List secrets
eas secret:list

# Delete a secret
eas secret:delete --name SENTRY_AUTH_TOKEN
```

Secrets are injected as environment variables during the build. They are never logged.

### Built-in Environment Variables

EAS provides these automatically during builds:
- `EAS_BUILD`: Always `"true"` during EAS builds.
- `EAS_BUILD_PROFILE`: The profile name (e.g., `"production"`).
- `EAS_BUILD_GIT_COMMIT_HASH`: The git commit SHA.
- `EAS_BUILD_ID`: Unique build identifier.
- `EAS_BUILD_NPM_TOKEN`: If configured for private npm registries.
- `EAS_BUILD_PLATFORM`: `"ios"` or `"android"`.
- `EAS_BUILD_RUNNER`: `"eas-build"` for cloud builds.

## Common EAS Build Errors and Fixes

### Error: "Provisioning profile doesn't match bundle identifier"
**Cause**: The bundle ID in `app.json`/`app.config.js` doesn't match the provisioning profile.
**Fix**: Run `eas credentials` and ensure the bundle ID matches. Or clear credentials with `eas credentials --platform ios` and re-create them.

### Error: "No matching provisioning profiles found"
**Cause**: The Apple Developer account doesn't have a provisioning profile for the bundle ID + distribution type.
**Fix**: Let EAS create one automatically by running the build again. Or create one manually in the Apple Developer Portal and use `credentialsSource: "local"`.

### Error: "Build failed with exit code 65"
**Cause**: `xcodebuild` failed. Usually a native dependency issue.
**Fix**: Check the build logs for the actual Xcode error. Common causes: CocoaPods version mismatch, missing native module linking, incompatible deployment target.

### Error: "The certificate has been revoked"
**Cause**: Someone revoked the distribution certificate in the Apple Developer Portal.
**Fix**: Run `eas credentials --platform ios`, select the affected profile, and create a new certificate.

### Error: "npm install failed"
**Cause**: Node.js version mismatch or private package authentication.
**Fix**: Specify the Node.js version in `eas.json` via `"node"` field, or set `EAS_BUILD_NPM_TOKEN` for private registries.

### Slow builds
**Fixes**:
- Use `"resourceClass": "m-large"` for faster hardware.
- Ensure `node_modules` and `Pods` are properly cached (happens automatically).
- Remove unused native dependencies.
- Use `--clear-cache` if caches are stale: `eas build --clear-cache`.

## eas submit Integration

After a successful build, submit to the App Store or TestFlight:

```bash
# Submit the latest production build
eas submit --platform ios --profile production

# Submit a specific build by ID
eas submit --platform ios --id BUILD_ID

# Auto-submit after build (configured in eas.json)
```

Auto-submit configuration in `eas.json`:

```json
{
  "build": {
    "production": {
      "autoSubmit": true,
      "submissionProfile": "production"
    }
  },
  "submit": {
    "production": {
      "ios": {
        "appleId": "dev@example.com",
        "ascAppId": "1234567890",
        "appleTeamId": "ABCDE12345"
      }
    }
  }
}
```

### App Store Connect API Key (recommended)

Instead of username/password, use an API key for authentication:

```bash
eas secret:create --scope project --name EXPO_APPLE_APP_STORE_CONNECT_API_KEY_KEY_ID --value "ABC123"
eas secret:create --scope project --name EXPO_APPLE_APP_STORE_CONNECT_API_KEY_ISSUER_ID --value "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
eas secret:create --scope project --name EXPO_APPLE_APP_STORE_CONNECT_API_KEY_PATH --value "/path/to/AuthKey.p8"
```

Or in `eas.json`:

```json
{
  "submit": {
    "production": {
      "ios": {
        "ascApiKeyId": "ABC123",
        "ascApiKeyIssuerId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "ascApiKeyPath": "./keys/AuthKey_ABC123.p8"
      }
    }
  }
}
```
