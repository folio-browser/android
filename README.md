# Folio for Android

[Folio](https://folio-browser.github.io), the browser that takes its colors from your wallpaper, on your phone. Built on Firefox for Android 162.0.1. **Early beta.**

- Download: [Releases](https://github.com/folio-browser/android/releases) (Android 8 and newer, 64-bit ARM)
- What changed: [phone changelog](https://folio-browser.github.io/changelog-phone.html)
- Something broken? [Open an issue](https://github.com/folio-browser/android/issues)

## Good to know
- From 0.2b on, Folio updates itself: it finds the new version, downloads it, and Android asks you to tap Update. From 0.3b on, it looks every time you open it, and an update carries only what changed (about 11 MB). Coming from 0.1b? Install 0.2b over it once by hand; your tabs stay.
- Folio Sync: scan the QR code from Folio on your computer (Settings > Folio Sync) to share spaces, essentials and bookmarks, end-to-end encrypted.

## Source
Everything Folio changes, on top of the official Firefox 162.0.1 source:

| File | What it is |
| --- | --- |
| `folio-android.patch` | changes to Mozilla's Android files |
| `folio-android-new-files.tar.gz` | files Folio adds or replaces there (look, sidebar, spaces, folders, sync, downloads, music, Zen, site colors, uBlock Origin) |
| `folio-engine.patch`, `folio-engine-new-files.tar.gz` | Folio's changes to the Firefox engine, made against 161. The same changes against 162.0.1 are in the [desktop repository](https://github.com/folio-browser/desktop). |
| `mozconfig` | build options (add your own Android SDK and NDK paths) |

Unpack the Firefox source, apply the patches with `patch -p1`, unpack the two archives on top, then `./mach build` and `./mach gradle :fenix:assembleNightly`.

Folio is under the Mozilla Public License 2.0. uBlock Origin (included, unmodified code) is GPLv3: [source](https://github.com/gorhill/uBlock). Dark Reader is MIT. The site styles are from [Catppuccin userstyles](https://github.com/catppuccin/userstyles) (MIT). Firefox is a trademark of the Mozilla Foundation; Folio is not affiliated with Mozilla.
