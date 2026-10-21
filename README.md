# FauxClock — public issues & releases

> **News, help, and the FauxWall beta sign-up are on the [FauxApps Discord](https://discord.gg/ceyPguKNbu).**

This repository is the **public issue tracker and release page** for the FauxClock Android app.

The FauxClock source code itself is closed-source and lives in a private repository. Use this repo to:

- File bug reports and crash reports.
- Request features.
- Download released APKs from the [Releases page](https://github.com/faux123/fauxclock-public/releases) (when available).

## Filing a crash report

If FauxClock crashed on your device, the next time you launch the app you'll see a "FauxClock crashed last session" dialog. Tap **Submit** — the app will open this repository's "New Issue" page with the crash payload already filled in. You can review and edit the body before clicking **Submit new issue** on GitHub.

The crash payload contains only:

- The exception class, message, and stack trace.
- Your FauxClock version and build type.
- Your device model, manufacturer, Android version, and CPU ABI.
- The name of the thread that crashed.

It does **not** contain logcat, your installed-app list, your saved per-app FauxClock presets, your device serial / IMEI / advertising ID / Google account, or paths into other apps' data. The dialog has a "View what will be sent" button so you can audit the payload before submitting.

## Filing other bugs / feature requests

Use the regular [New Issue](https://github.com/faux123/fauxclock-public/issues/new/choose) link.
