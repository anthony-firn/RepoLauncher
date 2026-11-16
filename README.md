[![Build](https://github.com/anthony-firn/RepoLauncher/actions/workflows/build.yml/badge.svg)](https://github.com/anthony-firn/RepoLauncher/actions/workflows/build.yml)

# Repo Launcher

An Android launcher combining a Lawnchair-like home screen with **Obtainium-style GitHub repo APK installation**.

Long-press the home screen → choose **Wallpaper & style**, **Widgets**, or **Settings**.  
Swipe up from anywhere on the home screen to open the app drawer with momentum physics.

## Features

- **Workspace layout** — Add apps to home screen and dock, move between them
- **App drawer** — Scrollable grid of all installed apps with search bar
- **GitHub repo installer** — Add a GitHub repo (e.g. `ImranR98/Obtainium`), browse releases, download and install APKs via Shizuku
- **Lawnchair backup import** — Import `.lawnchairbackup` files to restore home screen layout
- **Lawnchair-style long-press context menu** — Wallpaper & style, Widgets, Settings
- **Full settings** — Customize grid columns/rows, dock icon count, icon size, labels, search bar
- **Swipe gesture** — Momentum-based drawer open/close from anywhere on the home screen

## Status

An early personal project. CI builds the debug APK on every push (download it from the latest
[Build run](https://github.com/anthony-firn/RepoLauncher/actions/workflows/build.yml)); there are no automated
tests yet. Installing APKs from GitHub needs [Shizuku](https://shizuku.rikka.app/) running on the phone.

## Build

```bash
export ANDROID_HOME=/path/to/Android/Sdk
./gradlew assembleDebug
```

**Requirements**: JDK 17 to 21 (Gradle 8.11 does not run on newer JDKs), Android SDK API 35 with Build Tools 35. The Gradle wrapper downloads Gradle itself.

## Install

```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

Or via Shizuku:

```bash
cp app/build/outputs/apk/debug/app-debug.apk /data/local/tmp/ && pm install -r /data/local/tmp/app-debug.apk
```

## Credits

The home screen and icon-pack loading follow [Lawnchair](https://github.com/LawnchairLauncher/lawnchair)
(GPL-3.0), and the GitHub release installer follows [Obtainium](https://github.com/ImranR98/Obtainium).

## License

GPL-3.0-only — see [LICENSE](LICENSE)
