# Hotwash Desktop releases (macOS)

Built apps for Hotwash Desktop: **Hotwash** (Offline Edition) and **Hotwash Online**.
This repository holds release files only; there is no source code here.

## Install

1. Open the latest release (right-hand side, **Releases**).
2. Download the DMG for your edition:
   - Offline: `Hotwash-<version>-macOS-arm64-unsigned.dmg`
   - Online: `Hotwash-Online-macOS-arm64.dmg`
3. Open the DMG and drag the app to **Applications**.
4. The first time, macOS blocks it: open it once, then go to
   **System Settings → Privacy & Security → Open Anyway**.

Apple Silicon Macs only. After this first install, the app updates itself:
it asks to restart when a new version is ready.

The `.json` files in each release are the signed update feeds the installed
apps read; the `.zip` files are what they download.
