# Dot Developer Tools

Diagnostics for Android projectors and TV devices. Requires **Android 8.1 (API 27) or newer**. No root or ADB required.

[Latest stable release](https://github.com/Dotdeveloper12/DotDeveloperTools/releases/latest) · [Android APK](https://github.com/Dotdeveloper12/DotDeveloperTools/releases/latest/download/DotDeveloperTools.apk) · [Dot Bridge for Windows](https://github.com/Dotdeveloper12/DotDeveloperTools/releases/latest/download/DotBridge-Windows-0.2.zip) · [All releases and betas](https://github.com/Dotdeveloper12/DotDeveloperTools/releases)

## Features

- Device and firmware information, plus shortcuts to available Android settings.
- App inventory and permission status. Possible bloatware is flagged for review, not identified as malware.
- Direct USB export of system reports and individual base APKs on supported devices. This is not a full system backup.
- Remote-friendly controls and optional beta updates.

## Install and update

Install `DotDeveloperTools.apk` from the official release on your projector. For updates, open **Updates → Check for updates** and confirm the installation in Android. **Include beta updates** is off by default.

## Dot Bridge

On a trusted local network, open Dot Bridge on Windows. Enter the projector’s IP address on the PC, then enter the PC address and the temporary code in the Android app. Package names are included only if you opt in. Transfers use local, unencrypted HTTP. Do not expose the receiver to the internet.

## Device limits

Available settings and USB storage depend on the projector firmware. The app cannot force-remove system apps, enable protected settings, or flash firmware.
