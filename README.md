# NodeAuth App Builder

CI/CD build and release automation workflows for [NodeAuth](https://nodeauth.io/) — a privacy-first, cross-platform 2FA/TOTP authenticator across iOS, Android, browser extensions, and self-hosted BYOS servers.

- **Official Website**: https://nodeauth.io/
- **NodeAuth Wiki**: https://wiki.nodeauth.io/
- **Downloads**: [iOS App Store](https://apps.apple.com/app/id6820337516) · [Google Play](https://play.google.com/store/apps/details?id=com.nextmatrix.nodeauth) · [Direct Android APK](https://release.nextmatrix.app/nodeauth/android/latest/NodeAuth.apk)

## Overview

This repository hosts the GitHub Actions pipelines used to compile, sign, test, and package NodeAuth client builds across mobile and Apple platforms. It does not contain application source code directly.

## Workflows

### Android
- **`build-android-aab.yml`** — Builds signed Android App Bundles (`.aab`) for Google Play releases.
- **`build-android-apk.yml`** — Builds standalone signed `.apk` packages for direct installation.
- **`build-android-dev-client.yml`** — Builds internal Android development client APKs.

### iOS / Apple
- **`build-apple-testflight.yml`** — Builds and uploads signed iOS releases to TestFlight / App Store Connect.
- **`build-apple-dev-client.yml`** — Builds internal iOS development client IPAs.
- **`build-trollstore-ipa.yml`** / **`build-trollstore-dev-client.yml`** — Packages unsigned/TrollStore-compatible IPA builds.

### Safari Extension (macOS)
- **`safari-generate-xcode-project.yml`** — Generates the Safari Web Extension Xcode project.
- **`safari-build-appstore.yml`** — Builds the Safari extension package for the Mac App Store.
- **`safari-build-dmg.yml`** — Builds a notarized `.dmg` for direct distribution.

### Testing
- **`run-maestro-e2e.yml`** — Runs automated Maestro end-to-end UI tests on the iOS Simulator.
