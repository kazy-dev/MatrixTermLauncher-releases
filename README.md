# MatrixTermLauncher

A Matrix-style terminal launcher (home app) for Android.
Built mainly for the Unihertz Titan 2 Elite (physical keyboard, nearly square screen), but it runs on other phones too.

> This repository only hosts the APK files. The source code is not public.

## Download

Get the latest APK from [Releases](../../releases/latest).

- Requires Android 13 or later
- You need to allow "Install unknown apps" for your browser or file manager
- This is an early development build. Things may change or break

## Features

- Four home styles: terminal / dashboard / rain / list, each with detailed settings
- Type on the keyboard to search and launch apps (Japanese app names can be found by romaji too)
- Short commands (like `/h`) and aliases in the terminal style
- Widgets: clock, weather, calendar, notification count, battery
- Every animation can be turned off, and the system "Remove animations" setting is respected
- Lock screen wallpaper in the Matrix style
- English and Japanese

## Permissions and network

| Permission | Why |
|---|---|
| `INTERNET` | Weather only |
| `READ_CALENDAR` | Calendar widget only. Asked only when you turn it on |
| `SET_WALLPAPER` | Only when you choose to set a wallpaper |
| Notification access (optional) | Counts notifications. Their contents are never read |

- The only servers it talks to are Open-Meteo (`api.open-meteo.com`, `geocoding-api.open-meteo.com`) for the weather. HTTPS only
- No location access. You type the city name yourself
- No ads, no analytics, no accounts
- No accessibility service

## Updates

You can follow updates with [Obtainium](https://github.com/ImranR98/Obtainium): add this repository's URL.
Updates are signed with the same key, so you can install them over the old version.

## Verify the APK

Each release lists the SHA-256 of the APK and of the signing certificate.

Signing certificate SHA-256:
`a53de29fbdbc954d5a5b343f51a675300e868140ba880e1a88e01504989d43e4`

## Feedback

Please open an [issue](../../issues).
