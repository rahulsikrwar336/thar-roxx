# Thar Roxx updates

This repository holds the update files for the Thar Roxx car dashboard app.

- `latest.json` describes the newest version: its version number, file name and SHA-256 checksum.
- `TharRoxx-<version>.apk` is the app itself.

The app on the stereo reads `latest.json` when you tap **Settings › Check for updates**, and once a day by itself. It downloads the APK, checks the checksum and the signing key, and then opens Android's installer.

The APKs here contain no API keys. The stereo keeps its own key in its settings.
