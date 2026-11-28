# AEmulator Next Plus

A fork of [AEmulator](https://github.com/uxazu/AEmulator) that adds a ROM catalog, boot logs, chat, model spoofing, kernel selection, and screen controls.

> **Status: early testing.** This fork is still being tested. **There are no releases yet, and the source code is not released yet.** This repository is for testing and development only. Expect bugs.

## License

AEmulator Next Plus is free software licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE).
You may run, study, change, and share it under the same license. Modified versions must also be GPL-3.0 and keep the copyright notices.
Android, trademarks, and firmware files belong to their respective owners and are not covered by this license.

## What's in this repository

| Folder | What it is |
|---|---|
| `app/` | The Android app (Kotlin, Jetpack Compose). Build it with Android Studio. |
| `native/` | Native code for the emulator engine. |
| `website/` | A static ROM catalog page (`index.html` + `roms.json`). Works on any web host. |
| `server/` | Optional Node.js server: chat, publishing to the catalog, catalog API. |
| `discord-catalog/` | Optional Python server that stores the catalog in Discord channels and also serves chat and the catalog page. |
| `docs/` | Build notes, license audit, and the upstream README. |

You do **not** need the servers to use the app. The app works on its own, and the catalog can be read from any public `roms.json` file.

## Quick start

### 1. Build the app

1. Install **Android Studio** and **JDK 17**.
2. Open this folder in Android Studio and let it sync.
3. Run **Build → Build APK(s)**, or run `./gradlew assembleRelease` (`gradlew.bat` on Windows).
4. Install the APK on a 64-bit ARM phone with Android 8.0 or newer.

### 2. Set up the catalog (choose one)

**A. Website only (easiest, no server).**
1. Upload `website/index.html` and `website/roms.json` to any static host (GitHub Pages, Cloudflare Pages, or your own site).
2. Add ROM entries to `roms.json`. The format is in `website/README.txt`.
3. Optional: set `formEndpoint` in `index.html` to a free [Formspree](https://formspree.io) form so people can suggest ROMs.
4. In the app: **ROM catalog → gear icon → Server address** → enter the full address of your `roms.json`, for example `https://yourdomain.com/roms.json`.

**B. App with a server (publishing from the app and chat).**
Run `discord-catalog/` (see its README) or `server/` (see its README) on a machine that stays on. Put it behind HTTPS, then enter its address in the app's ROM catalog settings.

## Rules for contributors and users

- Only share ROM and firmware links you are allowed to share.
- Never commit secrets: bot tokens, webhook URLs, `config.json`, or the `data/` folders. These are ignored by `.gitignore`.

## Credits

- [uxazu/AEmulator](https://github.com/uxazu/AEmulator): the original project this fork is based on.
- [SENSES emulator](https://github.com/Istratii-tech/SENSES), the original engine, by [t.me/istratiit_ech](https://t.me/istratiit_ech).
- [drel4/AEmulator-Sunset](https://github.com/drel4/AEmulator-Sunset) and [AEmulator Plus](https://github.com/somerandomusernam2/AEmulator-Plus) are separate forks of AEmulator. This project is not based on them.
