# StreamFlow

**StreamFlow** is an independent Android fork of [NewPipe](https://github.com/TeamNewPipe/NewPipe), focused on a refined premium interface while preserving the upstream media experience.

> StreamFlow is an independent community project. It is not affiliated with, endorsed by, or sponsored by NewPipe e.V. or the services accessible through the app.

## Project goals

- Preserve the upstream playback, service extraction, subscriptions, playlists, history and download capabilities.
- Introduce a distinctive premium Android interface and StreamFlow visual identity.
- Improve Romanian-language usability.
- Keep the application lightweight and respectful of user privacy.

## Build

The project uses the upstream Gradle/Android toolchain. Open the repository in Android Studio and allow Gradle sync to finish. The application module is `:app`.

For a local debug build:

```bash
./gradlew assembleDebug
```

On Windows:

```powershell
.gradlew.bat assembleDebug
```

The debug APK is normally written to `app/build/outputs/apk/debug/`.

## Upstream and licensing

StreamFlow is derived from [TeamNewPipe/NewPipe](https://github.com/TeamNewPipe/NewPipe). The upstream project and its contributors retain their respective copyrights.

This fork is distributed under **GNU General Public License v3.0 or later (GPL-3.0-or-later)**. See [LICENSE](../LICENSE) and retain all required copyright and license notices when redistributing source or binaries.

NewPipe is a registered trademark of its respective owner. StreamFlow uses its own name and branding and does not claim to be the official NewPipe application.

## Distribution

Do not publish this fork on Google Play. Follow the upstream project's published restrictions and the terms of the distribution platform used.

## Status

StreamFlow is under active development. Features and visual changes are introduced incrementally and must be tested before a release.
