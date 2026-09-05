# SB-8000 — Android downloads

An eight-preset soundboard styled as a 90s car head unit: amber dot-matrix display, plastic
buttons, LOUD button. Record clips up to 8 seconds, name them, tap to play.

This repo holds installable builds only. The source lives in a separate private repo.

## Download

**[⬇ Latest release](../../releases/latest)** — or grab
[`sb-8000-1.0-debug.apk`](sb-8000-1.0-debug.apk) directly from this repo.

| Version | Size | SHA-256 |
|---|---|---|
| 1.0 | 11.3 MB | `e8138d0bec171f47d634eae682a1afd3a161167101276b0e00f780e85f8b7323` |

Android **8.0 (API 26) or newer**. There is no iPhone build here.

## Installing

Sideloading — this app is not on the Play Store, so Android asks for permission once.

1. Open the link above **on the phone** and download the `.apk`.
2. Tap the downloaded file. Android warns that the source is untrusted.
3. Tap **Settings** in that prompt, turn on **Allow from this source** for whichever app is
   opening it (usually Chrome or Files), then go back and tap the file again.
4. **Install**, then **Open**. Allow the microphone permission the first time you record.

Play Protect may add a note about an unrecognized developer. That is what it always says
about an app installed outside the Play Store; it is not the result of a scan finding
anything.

To remove it later: long-press the icon, **App info**, **Uninstall**.

## What it does with your data

Nothing leaves the phone. No account, no sign-in, no network calls, no analytics. Recordings
live in the app's own private storage and are deleted when the app is uninstalled.

## A note on updates

These are debug-signed builds. They do not expire, and they survive reboots. But the signing
key belongs to the machine that built them, so a future APK built anywhere else will refuse
to install over this one — Android treats a changed signature as a different app. If that
happens, uninstall first, which does erase saved clips.

The display font is [VT323](https://fonts.google.com/specimen/VT323), SIL Open Font License.
