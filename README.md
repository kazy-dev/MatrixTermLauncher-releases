# MatrixTermLauncher

English | [日本語](README.ja.md)

A Matrix-style terminal launcher (home app) for Android.

It was made for the **Unihertz Titan 2 Elite**, which has a physical QWERTY keyboard and a nearly square screen. It runs on other Android phones too, and everything also works with touch alone.

> This repository only hosts the APK files. The source code is not public.
> This is an early development build. Things may change or break.

---

## Contents

- [Download and install](#download-and-install)
- [Set it as your home app](#set-it-as-your-home-app)
- [The four home styles](#the-four-home-styles)
- [Searching and launching apps](#searching-and-launching-apps)
- [Keyboard controls](#keyboard-controls)
- [Terminal commands](#terminal-commands)
- [Aliases](#aliases)
- [Favorites](#favorites)
- [Widgets](#widgets)
- [Wallpapers](#wallpapers)
- [Settings](#settings)
- [Animations](#animations)
- [Language](#language)
- [Permissions, network and privacy](#permissions-network-and-privacy)
- [Updates](#updates)
- [Verify the APK](#verify-the-apk)
- [Uninstall](#uninstall)
- [Not done yet](#not-done-yet)
- [Feedback](#feedback)

---

## Download and install

1. Open [Releases](../../releases/latest) on your phone and download the `.apk` file under **Assets**
2. Open the downloaded file
3. If Android asks, allow **Install unknown apps** for your browser or file manager, then go back and install

Requirements: **Android 13 or later**

## Set it as your home app

- Press the Home button. If Android asks which home app to use, choose **MatrixTermLauncher** and **Always**
- Or open Android **Settings → Apps → Default apps → Home app** and choose **MatrixTermLauncher**

The first time it becomes your home app, it asks once whether to make the home wallpaper black (see [Wallpapers](#wallpapers)). You can say no.

---

## The four home styles

Choose a style ("base") in the settings, or with `/m <style>` in the terminal style. Settings such as background and layout are remembered separately for each style.

| Style | What it looks like |
|---|---|
| **terminal** (default) | A command line. Type to search apps, or type commands like `/w` (weather). Widgets show up as command output |
| **dashboard** | Small dim labels and big bright numbers (time, temperature, battery), with app tiles below |
| **rain** | A big glowing clock and a few favorites, with Matrix code rain falling in the background |
| **list** | A vertical app list with an index bar on the side, with widgets at the top |

In dashboard, rain and list:

- **↑ All apps (N)** at the bottom opens the full app list (list already shows all apps on screen)
- **[Settings]** at the bottom opens the settings
- Tap the weather row to open the weather screen

Background (none / code rain / grid / dots) can be chosen in every style.

---

## Searching and launching apps

Just start typing on the home screen. The list narrows down as you type, and **Enter** launches the top result (or the one you selected).

You can find an app by:

- Its English name (`camera`)
- Its name on your phone (`カメラ`)
- Its reading in hiragana or katakana (`かめら`)
- **Romaji** (`kame` → カメラ, `sett` → 設定). Both `shi`/`si`, `chi`/`ti`, `tsu`/`tu`, `fu`/`hu` work. The long vowel mark `ー` is optional, and `ん` can be `n` or `nn`

Matches at the start of the name come first, then matches anywhere in the name. Full-width letters and half-width katakana are treated as normal letters, and spaces are ignored.

While a Japanese input method is converting text, Enter and the arrow keys are left to the input method.

If you don't want typing to open the search, turn off **Type on the home screen to search** (settings → **Keyboard**).

---

## Keyboard controls

The launcher only uses **short presses**. **Long presses on letter keys are never taken**, so the Titan 2 Elite's own shortcut keys keep working.

On screens without a text field (settings, and the dashboard / rain / list home screens):

| Key | Action |
|---|---|
| `J` / `K` | Move down / up |
| `Shift` + `J` / `B` / `N` / `M` | Move up / down / left / right (same layout as the Titan's cursor keys) |
| `Enter` / `Space` | Select / open |
| `Backspace` / `Esc` | Close / back |
| `Menu` key | Open the settings (on the home screen) |

In the settings screen:

| Key | Action |
|---|---|
| `L` | Switch language |
| `C` | Switch colors |
| `B` | Switch base (home style) |

On the dashboard / rain / list home screens:

- With **Type on the home screen to search** on (default), pressing a letter key opens the app list with that letter typed in
- With it off, `J` / `K` move between items, and `F` adds or removes the selected app from favorites

In the terminal style, the text field has the focus, so `J` / `K` are typed as letters. Use the up / down keys (`Shift` + `J` / `B` on the Titan) to move through the list.

---

## Terminal commands

In the terminal style, type a command starting with `/` and press Enter. Both the short form and the long form work. `/h` shows the list.

| Short | Long | What it does |
|---|---|---|
| `/h` | `/help` | List of commands |
| `/w` | `/weather` | Weather |
| `/c` | `/cal` | Today's events |
| `/b` | `/battery` | Battery |
| `/n` | `/notif` | Notification count |
| `/f [app]` | `/fav [app]` | Show favorites, or add an app to favorites |
| `/uf <app>` | `/unfav <app>` | Remove an app from favorites |
| `/a [text]` | `/apps [text]` | List apps (filtered by text) |
| `/m <style>` | `/mode <style>` | Switch the home style (`terminal` / `dashboard` / `rain` / `list`) |
| `/l [ja\|en]` | `/lang [ja\|en]` | Switch language (no argument = toggle) |
| `/fx [on\|off]` | — | Turn animations on or off (no argument = toggle) |
| `/al [name target]` | `/alias [name target]` | Show aliases, or add one |
| `/ua <name>` | `/unalias <name>` | Delete an alias |
| `/hi` | `/history` | Input history |
| `/x` | `/clear` | Clear the screen |
| `/s` | `/settings` | Open the launcher settings |

More about `/w`:

| Input | Shows |
|---|---|
| `/w` | City, now and today, every 6 hours, and the next days |
| `/w week` | One week, one day per line |
| `/w today` / `/w tomorrow` / `/w tue` | That day every 3 hours (time, weather, temperature, chance of rain) |
| `/w 1` / `/w 2` | Switch between city 1 and city 2 |

Tips:

- Typing `/` shows the commands as suggestions. **Tab** completes, up / down selects
- Arguments are completed too: `/m dash` + Tab → `/m dashboard`
- If you press Enter on a half-typed command (`/we`), the selected suggestion runs
- `/ua` (delete an alias) only runs exactly what you typed, so you don't delete the wrong alias by mistake. Complete it with Tab first
- With an empty input, up / down moves through favorites and all apps. Up at the top of the list goes back through your history
- **Esc** clears the input
- You can turn the short commands off in the settings. Then `/…` is treated as an app search

---

## Aliases

An alias is a short name that opens an app or runs a command.

```
/al yt youtube     → type "yt" + Enter to open YouTube
/al ww /w          → type "ww" + Enter to show the weather
/ua ww             → delete the alias "ww"
/al                → list aliases
```

- The target can be an app (by any name you can search with) or a command
- Names: 1–12 characters of lowercase letters, digits, `-` and `_`
- Using `/al` with an existing name changes that alias
- Aliases appear in suggestions before apps, marked `[alias]`
- Defaults: `yt` → YouTube, `mp` → Maps
- The settings screen can list and delete aliases

---

## Favorites

Favorites are shared by all styles, in the same order. How many to show (2–8) is chosen per style.

To add or remove:

- Terminal: `/f <app>` / `/uf <app>`
- Touch: **long-press** an app in a list (a long press on the screen, not on a key)
- Keyboard: `F` on the selected app (when **Type on the home screen to search** is off)

To reorder:

- Settings → **Favorites**: the **[↑] [↓] [×]** buttons, or `U` / `D` / `X` on the keyboard
- The long-press menu on the home screen also has **Move up / Move down**

In rain and list, favorites can be shown as a list (1 or 2 columns) or as tiles.

---

## Widgets

Every widget can be turned on or off, separately for each style. By default only the widgets that need no permission are on (clock, date, battery). Weather, events and notification count are off until you turn them on, so nothing goes online or asks for permission before you choose.

| Widget | Options | Needs |
|---|---|---|
| Clock | 24-hour, seconds | Nothing |
| Date | — | Nothing |
| Battery | — | Nothing |
| Weather | City (2 slots), °C / °F, 24-hour temperature graph, chance of rain, daily forecast, update interval | Internet |
| Next events | How many, how far ahead, all-day events, "in N minutes" | Calendar permission |
| Notification count | — | Notification access |
| Wake up... | Text (up to 16 characters), size, blink, position (left / center / right) | Nothing |

### Weather

1. Settings → the widget settings → **city 1** (or **city 2**): type a city name and press **Enter**
2. Choose your city from the results (up to 8)
   - If the name contains Japanese, only places in Japan are searched. Otherwise places worldwide are searched
3. Switch cities with **[switch city]** on the weather screen, **city in use** in the settings,, or `/w 1` / `/w 2`

- If no city is registered, Tokyo is shown
- Data comes from [Open-Meteo](https://open-meteo.com/) (free, no API key)
- Update interval: 15 min / 30 min (default) / 1 hour / 2 hours. It only updates while the weather is shown in the current style
- The weather screen (dashboard / rain / list) shows now, today, one week, and a 0–23h graph and 3-hour table for the day you select

### Next events

When you turn on the events widget (or type `/c`), the app asks for calendar permission. It reads events from the calendars on your phone. Example: `today 15:30–16:00 Dentist (in 2 hours)`.

### Notification count

Counts the notifications you can swipe away. Ongoing notifications and this app's own notifications are not counted, and group summaries are not counted twice. **The contents of notifications are never read.**

To allow it, tap **notifications: tap to allow** on the home screen (or type `/n`), then turn on **MatrixTermLauncher** in Android's **Notification access** screen.

### Wake up...

Shows "Wake up..." next to the clock (dashboard / rain / list), in the same glowing style. If it doesn't fit, it gets smaller instead of wrapping.

---

## Wallpapers

Settings → **wallpaper**. The wallpaper only changes when you press **[set]** on the confirmation screen.

- **make the home wallpaper black**: the launcher paints its own background, but a black wallpaper avoids seeing your old wallpaper during screen transitions. The lock screen is not changed
- **lock screen pattern**: choose a pattern and press **set this on the lock screen**. A preview is shown in the settings
  - Patterns: **code rain** / **glowing grid** / **terminal** ("Wake up, Neo…") / **plain**
  - **use the current colors**: on = your color palette, off = the monkeytype green
  - It is drawn at your screen size inside the app

Your previous wallpaper is not saved. To go back, choose a wallpaper again in Android's **Settings → Wallpaper**.

---

## Settings

Open from **[Settings]** on the home screen, the `Menu` key, or `/s`.

- **base**: terminal / dashboard / rain / list, plus **<base> options** for each style (background, alignment, sizes, which widgets, how many favorites, tile columns, and so on)
- **Colors**: monkeytype (default, green on black) / film / phosphor (cyan) / amber
- **Language**: Japanese / English
- **Keyboard**: type on the home screen to search, short commands
- **widgets (all bases)**: the options listed in [Widgets](#widgets)
- **animation**: see below
- **wallpaper**: see [Wallpapers](#wallpapers)
- **Favorites**: reorder and remove
- **Aliases** (terminal): list and delete
- **List row height**: small / medium / large (terminal and list)

When you change a setting, the screen stays where you were.

---

## Animations

- One switch turns all animations off (your detailed settings are kept)
- **follow the system "remove animations"**: if Android's animations are off, the launcher's are off too
- **Code rain**: speed, density, opacity, characters (kana / alphanumeric / 01 / mixed), glowing head
- Opening the app list
- Wake up... blinking

Animations stop while the screen is off or another app is open. When animations are off, the code rain is drawn once as a still image.

---

## Language

Japanese and English. Until you choose, it follows your phone's language (Japanese phone → Japanese, otherwise English). After you choose (`L` in the settings, or `/l`), it stays on your choice.

---

## Permissions, network and privacy

| Permission | Why | When |
|---|---|---|
| `INTERNET` | Weather and city search | Only when the weather widget is on, or when you search for a city |
| `READ_CALENDAR` | Next events | Asked only when you use the events widget or `/c` |
| `SET_WALLPAPER` | Wallpapers | Only when you press [set] |
| Notification access (not a normal permission) | Notification count | Only if you turn it on in Android's settings |

- **The only servers it talks to are Open-Meteo**: `api.open-meteo.com` (weather) and `geocoding-api.open-meteo.com` (city search). HTTPS only
  - Weather: only the city's latitude / longitude (2 decimals) and the items to receive
  - City search: only the name you typed, when you press Enter
  - The User-Agent is a fixed name. Your phone model and Android version are not sent
  - As with any connection, Open-Meteo can see your IP address
- **No location access.** You type the city yourself
- **No accessibility service**
- **No ads, no analytics, no tracking, no accounts**
- The app list uses only apps that appear in the launcher (no "query all packages" permission)
- Backup is turned off for this app (`allowBackup=false`)
- The contents of notifications and the previous wallpaper are never read

---

## Updates

Follow updates with [Obtainium](https://github.com/ImranR98/Obtainium):

1. In Obtainium, tap **Add app**
2. Paste this repository's URL: `https://github.com/kazy-dev/MatrixTermLauncher-releases`
3. Tap **Add**, then **Install**

Or download the new APK from [Releases](../../releases/latest) and install it over the old one. Every release is signed with the same key, so your settings are kept.

## Verify the APK

Each release lists the SHA-256 of its APK.

Signing certificate SHA-256 (the same for every release):

```
a53de29fbdbc954d5a5b343f51a675300e868140ba880e1a88e01504989d43e4
```

With the Android SDK: `apksigner verify --print-certs <file>.apk`

## Uninstall

1. First switch to another home app: Android **Settings → Apps → Default apps → Home app**
2. Then uninstall MatrixTermLauncher like any other app

If you set a wallpaper, choose a new one in Android's **Settings → Wallpaper**.

---

## Not done yet

These are planned but not in this build:

- Custom colors (only the 4 palettes for now)
- Bundled fonts and text size (the phone's monospace font is used)
- Status bar on / off, CRT scanlines
- Changing the terminal prompt, startup message and history size
- Typing animation, number decoding, screen transition effects, cursor settings
- Optional long-press shortcuts (off by default when they come)

## Feedback

Bugs and ideas: please open an [issue](../../issues). English or Japanese is fine.
Please include your phone model, Android version and the app version (Settings, or the release name).
