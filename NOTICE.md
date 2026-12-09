# Notice

## License

AEmulator Next Plus is licensed under the **GNU General Public License, version 3** (GPL-3.0).
The full license text is in [LICENSE](LICENSE). This software comes with no warranty, as stated in that license.

Under GPL-3.0, anyone who distributes this software, modified or not, must:
- provide the complete corresponding source code, or a written offer to provide it, under GPL-3.0;
- keep the copyright and license notices intact;
- mark the changes they made and say when they were made.

## Upstream projects

- **AEmulator** by uxazu, https://github.com/uxazu/AEmulator. This fork is based on it.
- **SENSES emulator**, https://github.com/Istratii-tech/SENSES, the original engine, by t.me/istratiit_ech.

AEmulator-Sunset (drel4) and AEmulator Plus (somerandomusernam2) are other forks of AEmulator. This project does not use them.

## Changes in this fork

Compared with the upstream AEmulator, this fork adds or changes:

- **App:** renamed to AEmulator Next Plus (application id `app.aemu.nextplus`), a new icon, a single build variant, JDK 17 and Gradle 8.14.2.
- **ROM catalog:** a catalog on the main menu, with a built-in catalog server, a custom server address option, and publishing from the app.
- **Chat:** real-time chat client, with optional servers in `server/` (Node.js) and `discord-catalog/` (Python).
- **Boot logs:** every boot records the host log and the guest logcat. Failed boots can be downloaded. Crashes of the app are saved there too.
- **Machine settings:** kernel version selection (experimental when it differs from the firmware's API), model spoofing (phone name, model, brand, manufacturer, codename), storage type (default, eMMC, UFS), guest RAM up to 8 GB, screen orientation and a landscape guest display.
- **Switch mode:** switch the running machine to another machine in the library.
- **Partition manager:** lists folder partitions and the installed recovery of a machine, and browses, deletes or replaces them.
- **Dump ROM:** saves a machine as `dumpedrom.zip` in Downloads, and imports such a dump back as a machine.
- **No Android partition check:** an image without Android system files asks for confirmation before it is imported.
- **Start-up popup:** a community invitation shown when the app starts.
- **16 KB page size:** build flags for 16 KB aligned native libraries (see `docs/16kb-page-size.md`).
- **Website and Cloudflare Worker:** the static catalog page (`website/`) and the Worker code for the catalog and chat (`worker.js`).

## Source code status

**The source code of this fork is not released yet.** Do not distribute compiled builds of this fork until the source code is published under GPL-3.0 with the matching version.
The project is in early testing, and there are no releases yet.

## Third-party files

- `app/src/main/assets/engines/`, `app/src/main/jniLibs/` and parts of `native/` include prebuilt and third-party components from the upstream project. Their origin and license status are not fully verified. They are covered by their own licenses, which must be checked before any distribution.
- Android, trademarks and firmware files belong to their owners and are not covered by this license.
- The community server name, Discord invitation and catalog addresses are the project's own and are not licensed by this notice.

## Copyright

Copyright (C) 2026 pegioos, for the changes listed above. Upstream copyright notices remain with their authors.
