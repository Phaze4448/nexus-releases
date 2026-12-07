# NEXUS releases

Installers and build notes for **NEXUS** — a free, personal, non-commercial gaming and watch-party app.

The web app at <https://nexusgg-omega.vercel.app> is the reference build and always the newest version. Everything here is about putting NEXUS on a device.

## What exists right now

| Platform | Build | Version | Notes |
|---|---|---|---|
| Web / PWA | the site itself | always current | Install from the browser; works offline |
| Android 7.0+ | NEXUS Go `.apk` | 1.1.1 | Sideload; unsigned by a store, signed with the NEXUS release key |
| Windows 10/11 x64 | NSIS `.exe` | 1.0.0 | Loads the live site, so features update themselves |
| Linux x86_64 | `.AppImage` | 1.0.0 | Loads the live site |
| Meta Quest | browser `/vr` or the same APK | — | Flat, 180° and 360° projections in the Quest Browser |
| iOS / iPadOS | **none** | — | Home-screen web app only; see below |

## Android

Package `gg.nexus.go`, version code 3, minSdk 24, targetSdk 34.

```
sha256  40065272db632d184ebd71387bdfd4d2e277b1fc2808b27ef90304a827efe3c9  nexus-go-1.1.1.apk
```

Enable *Install unknown apps* for the app opening the file, tap the APK, tap Install. On Quest, enable Developer Mode and sideload with SideQuest or `adb install`.

NEXUS Go does **not** declare an Android Auto car app, so it will not appear on a car display. The car path that works is Bluetooth call mode, described at <https://nexusgg-omega.vercel.app/guide>.

## Desktop

Both builds are unsigned (code-signing certificates cost $200+/yr), so Windows SmartScreen shows a warning the first time: *More info → Run anyway*. On Linux, `chmod +x` the AppImage first.

The desktop shell loads the live site, so a reinstall is only needed when the shell itself changes.

These two files are larger than the 50 MB per-file upload limit on the storage this project uses, so they are shared directly — ask through <https://nexusgg-omega.vercel.app/contact> and you will get the file with its hash.

```
sha256  674cf58fbc15200a…  NEXUS-1.0.0-win-x64.exe      (119 MB)
sha256  93558a12d1391d30…  NEXUS-1.0.0-linux-x86_64.AppImage  (125 MB)
```

## iOS

There is no `.ipa` in this repository and no build that produces one. An iOS app needs macOS with Xcode plus an Apple Developer account (and a paid membership for anything that does not expire after 7 days). Neither exists for this project, so the supported iOS path is the web app:

1. Open <https://nexusgg-omega.vercel.app> in Safari.
2. Share → **Add to Home Screen**.

That runs full-screen in WebKit, stays signed in, works offline, and never expires.

---

Free, personal, non-commercial project. No ads, no payments, no store listings.
