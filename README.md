# Desktop Butterfly — releases

A butterfly that flies on your Windows desktop. Hover it for a menu with the time, CPU, memory and disk info, and your own shortcuts to apps, folders and websites.

**New: [Butterfly for Android](#android)**: the time, your phone's battery, memory and storage, and your shortcuts, behind a butterfly icon you choose.

This repository holds **only the downloads**, not the source code.

<p align="center">
  <img src="images/menu.png" alt="The butterfly standing on its menu: clock, CPU, memory, up time, free disk space, shortcut tiles and the butterfly picker" width="360">
</p>

**[⬇ Download the latest version](https://github.com/shizarman/Butterfly-releases/releases/latest)**

| File | Use it when |
|---|---|
| `DesktopButterfly-Setup-<version>.exe` | You want it installed with a Start menu entry and an uninstaller. **Recommended.** |
| `DesktopButterfly-<version>-portable.zip` | You want a single exe you can run from any folder or a USB stick, with nothing installed. |
| `SHA256SUMS.txt` | You want to check that the download wasn't changed. |

**Requirements:** Windows 10 (1809 or later) or Windows 11, 64-bit. Nothing else to install: .NET is built into the exe.

---

## Install (setup)

1. Download `DesktopButterfly-Setup-<version>.exe` from [the latest release](https://github.com/shizarman/Butterfly-releases/releases/latest).
2. Run it. No administrator rights are needed; it installs for your user only, in `%LocalAppData%\Programs\Desktop Butterfly`.
3. **If Windows SmartScreen says "Windows protected your PC":** the file isn't code-signed. Click **More info → Run anyway**.
4. Choose your options:
   - **Create a desktop shortcut** (off by default)
   - **Start the butterfly when I sign in to Windows** (on by default)
5. Click **Install**, leave **Start the butterfly now** ticked, and click **Finish**.

The butterfly appears near the top of your screen. It has no taskbar button; its icon is in the notification area (tray), next to the clock.

## Portable (no install)

1. Download `DesktopButterfly-<version>-portable.zip`.
2. Right-click it → **Extract All…**, then run `Butterfly.exe`.
3. To have it start with Windows, tick **Start with Windows** in its menu.

The first start takes a few seconds longer while Windows unpacks the exe.

## Upgrade

Tick **Tell me when a new version is out** in the menu (version 1.2.0 and later). Once a day it checks this page; when there's a new version, a tray message tells you and the tray menu shows **Download version …**.

To upgrade, run the new setup. It closes the running butterfly, replaces it and starts it again. Your shortcuts and settings are kept.

## Uninstall

**Settings → Apps → Installed apps → Desktop Butterfly → Uninstall** (or **Start menu → Desktop Butterfly → Uninstall Desktop Butterfly**).

This closes the butterfly and removes the app and its start-up entry. Your settings stay in `%AppData%\DesktopButterfly`. Delete that folder too if you want everything gone.

---

## Six butterflies to choose from

<p align="center">
  <img src="images/butterflies.png" alt="Monarch, Blue Morpho, Tiger Swallowtail, Red Admiral, Cabbage White and Emerald Swallowtail" width="600">
</p>

## Using it

| Do this | What happens |
|---|---|
| **Hover** (or right-click) the butterfly | It stops and the menu opens. |
| **Drag** the butterfly | Move it anywhere, even to another monitor. It remembers the spot. |
| Move the mouse away | The menu closes after about a second. |
| **Win + Shift + B** | Hide or show the butterfly from anywhere. |
| **Click** the tray icon | Show or hide it. Right-click the icon for **Show**, **Hide** and **Exit**. |

In the menu you can:

- **Add shortcuts:** click **+ Add**, then choose a website, an app or file, or a folder. Drag tiles to reorder them. Right-click a tile to change its icon or remove it.
- **Choose a butterfly:** Monarch, Blue Morpho, Tiger Swallowtail, Red Admiral, Cabbage White or Emerald Swallowtail.
- **Choose how it flies:**
  - **Stand:** stays put.
  - **Area:** flies in a strip across the screen (the default).
  - **Free:** flies anywhere on its monitor.
- **Change its size:** Small, Medium or Large.
- **Options:**
  - Start with Windows
  - Hide when an app is full screen
  - Hide from screen sharing and screenshots
  - Get missing website icons from DuckDuckGo (off by default)
  - Tell me when a new version is out (off by default)

## Privacy

- Nothing is sent anywhere except to download a website's own icon when you add a website shortcut.
- If you turn on **Get missing website icons from DuckDuckGo**, the host name of a site whose icon can't be downloaded (for example `stackoverflow.com`) is sent to DuckDuckGo's icon service.
- If you turn on **Tell me when a new version is out**, the app downloads this repo's small `version.json` once a day. Nothing about your PC is sent.
- Settings and icons are stored only on your PC, in `%AppData%\DesktopButterfly`.

## Check a download (optional)

In PowerShell, in the folder you downloaded to:

```powershell
Get-FileHash .\DesktopButterfly-Setup-1.1.1.exe -Algorithm SHA256
```

The hash must match the line for that file in `SHA256SUMS.txt` of the same release.

---

## Android

<p align="center">
  <img src="images/android.png" alt="The Butterfly icon in the app list, and the app: the time, battery, memory, up time, storage, shortcut tiles and the six butterflies to choose the icon from" width="560">
</p>

**[⬇ Download Butterfly for Android 1.1.1](https://github.com/shizarman/Butterfly-releases/releases/tag/android-v1.1.1)** (`Butterfly-Android-1.1.1.apk`, under 100 KB)

**Requirements:** Android 8.0 or later. No special permissions.

### Install

1. On your phone, open the download link above and tap **Butterfly-Android-1.1.1.apk**.
2. Open the downloaded file. If Android asks, allow your browser to **install unknown apps** (it's not from the Play Store), then tap **Install**.
3. If **Play Protect** warns about an unknown app, tap **More details → Install anyway**.
4. Tap the **Butterfly** icon to open it.

### Using it

The app shows the time, battery, memory, up time and free storage, and your shortcuts.

- **Shortcuts:** tap one to open that app or website. Tap **+** to add an app or a website; **Edit** to reorder (▲ ▼) or remove them.
- **Home screen icon:** pick one of the six butterflies (the same as on Windows) and it becomes the app's icon.
  Your launcher may take a few seconds to show it, and some launchers move the icon back to the app list, so you may
  need to put it on the home screen again.
- **Options and About** (tap to open): website icons from DuckDuckGo (off), tell me when a new version is out (off).

Android doesn't let apps read CPU use, so the phone version shows battery instead. Since 1.1 the butterfly no
longer flies over other apps: many phones block that, so the app now runs nothing in the background.

### Upgrade and uninstall

- **Upgrade:** turn on **Tell me when a new version is out**; when you open the app it shows a **Download** button if there is one. Install the new APK over the old one; your shortcuts and settings are kept.
- **Uninstall:** hold the **Butterfly** icon → **Uninstall** (or Settings → Apps → Butterfly → Uninstall). This removes its settings too.

### Privacy

The same as on Windows: nothing is sent anywhere except to download a website's own icon when you add a website
shortcut, and (only if you turn them on) DuckDuckGo icons and a check of this repo's `android.json` when you open
the app, at most once a day. Settings stay on the phone.

To check a download, compare its SHA-256 with `SHA256SUMS.txt` in [the Android release](https://github.com/shizarman/Butterfly-releases/releases/tag/android-v1.1.1).

## Problems?

Open an [issue](https://github.com/shizarman/Butterfly-releases/issues) and say which Windows or Android version you have and what happened.
