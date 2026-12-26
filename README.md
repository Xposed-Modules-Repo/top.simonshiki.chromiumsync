# ChromiumSync

[English](README.md) | [简体中文](README.zh-CN.md)

A modern LSPosed module that restores Google Account sign-in and Chrome Sync for third-party Chromium for Android browsers.

## Capabilities

### What it can do
- **Google Account discovery & sign-in**: Uses the browser's native sign-in flow when the build keeps `SigninManagerImpl.signin()` intact, or falls back to a Settings account picker that persists the primary account and restarts the browser when R8 has stripped `SigninManagerImpl.signin()` (e.g., Thorium).
- **Open-source Chrome Sync data types**: Bookmarks, History, Open Tabs, Settings, and Reading List.
- **Hot reload & dynamic scoping** on `libxposed` API 102 frameworks.

### What it cannot do
- **Passwords (UPM), Passkeys, and TrustedVault E2E encryption**: these depend on closed-source Google Play Services backends absent from open-source Chromium builds. Keep **Passwords** turned **OFF** in Chrome Sync settings.
- **Adding a new Google account from inside the browser**: please add Google accounts in Android System Settings first.
- **Stripped or custom-backend forks**: browsers that remove the Chromium sign-in bridge or replace Google Sync with their own sync service cannot be enabled.

## Compatibility

### Requirements
- Android 9+ (Tested on Android 15 & 16)
- modern Xposed frameworks supporting `libxposed` API 101–102, like LSPosed / Vector
- Play Services
- Chromium-based browser that retains `ProfileOAuth2TokenServiceDelegate`. (Eg: Chromium or Thorium)

### Browser Status
| Browser | Package | Status | Sign-In Mode | Notes |
| --- | --- | --- | --- | --- |
| Chromium Snapshot (M162) | `org.chromium.chrome` | Verified (`162.0.8241.0`) | Native | - |
| Thorium (M159) | `org.chromium.thorium` | Verified (`159.0.8154.74`) | Fallback | - |
| Ultimatum | `org.ultimatum.ultimatum` | Marked as supported (untested) | Auto-selected | - |
| Other M141+ Chromium builds | Various | Experimental | Auto-selected | Enable via Auto-detect or add package name manually |
| Kiwi, Cromite, Vanadium, Brave, Vivaldi, Edge, Opera, Samsung Internet, Yandex | Various | Incompatible (excluded) | — | Sign-in bridge stripped or replaced with a non-Google sync backend |
