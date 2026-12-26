<div align="center">

# Notchiko

**Transform your MacBook notch into a sleek, interactive Dynamic island.**

A fast, lightweight, native macOS utility built with **Swift & SwiftUI** 

<br />

[![Platform](https://img.shields.io/badge/macOS-14.0%2B-000000?style=for-the-badge&logo=apple&logoColor=white)](https://www.apple.com/macos/)
[![Swift](https://img.shields.io/badge/Swift-5.9%2B-F05138?style=for-the-badge&logo=swift&logoColor=white)](https://swift.org/)
[![SwiftUI](https://img.shields.io/badge/SwiftUI-Native-0071E3?style=for-the-badge&logo=swift&logoColor=white)](https://developer.apple.com/xcode/swiftui/)
[![Architecture](https://img.shields.io/badge/Apple_Silicon-arm64-111111?style=for-the-badge&logo=apple&logoColor=white)](https://www.apple.com/mac/)
[![Release](https://img.shields.io/badge/Release-v0.1.0-34C759?style=for-the-badge&logo=github&logoColor=white)](../../releases)
[![Zero API Keys](https://img.shields.io/badge/API_Keys-None_Required-AF52DE?style=for-the-badge)](https://github.com)

<br />

[Download v0.1.0](../../releases/latest) · [Features](#-features) · [Installation](#-installation) · [Build from Source](#-build-from-source) · [Permissions](#-permissions)

</div>

---

## ✨ Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎵 Media & 3D Liquid Glass Card</h3>
      <ul>
        <li>Works with <strong>Apple Music</strong>, <strong>Spotify</strong>, and <strong>YouTube / YouTube Music</strong></li>
        <li>Dynamic <strong>60 FPS audio visualizer</strong> colored from album artwork</li>
        <li>Click album art to flip into a <strong>3D Liquid Glass card</strong> with subtle cursor tilt</li>
        <li><strong>Shuffle / Repeat</strong> controls &amp; silky 60 FPS interactive scrub bar</li>
        <li><strong>Word-by-word synced lyrics</strong> via LRCLIB with automatic <strong>RTL support</strong> (Persian / Arabic / Hebrew)</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🪟 Seamless Notch &amp; Floating Pill</h3>
      <ul>
        <li>Hugs physical MacBook notches with pure <strong><code>#000000</code></strong> wings</li>
        <li>Automatic <strong>floating pill mode</strong> on external / non-notched displays</li>
        <li>Smooth unified morph animation with normalized corner curves</li>
        <li>Live sliders for wing width, height, gap, corner radius &amp; opacity</li>
        <li><strong>Pure Black Mode</strong>, <strong>Click-to-Open Mode</strong> &amp; <strong>Heavy Haptic Feedback</strong></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📥 File Shelf &amp; AirDrop</h3>
      <ul>
        <li>Drag &amp; drop files directly onto the notch to stage them</li>
        <li>Unified borderless drop zone matching the notch surface</li>
        <li>Click to open, right-click to reveal in Finder, or drag back out</li>
        <li>One-click <strong>AirDrop All</strong> sharing</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🌤️ Weather, Focus &amp; System</h3>
      <ul>
        <li>Minimal <strong>Weather</strong> tab powered by Open-Meteo (no API key required) with subtle ambient rain, snow, cloud, sun &amp; star backdrops</li>
        <li>Built-in <strong>Pomodoro timer</strong> with inline <code>−</code> / <code>+</code> duration controls</li>
        <li><strong>EventKit Calendar</strong> with Gregorian date &amp; optional <strong>Iranian (Shamsi)</strong> date</li>
        <li>Sleek glass <strong>Volume &amp; Brightness</strong> sliders + custom animated battery glyph</li>
        <li>Instant IOKit <strong>Charging / On Battery</strong> alerts (independent from Vol/Bright HUDs)</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🛠️ Tech Stack

<div align="center">

![Swift](https://img.shields.io/badge/Swift-FA7343?style=flat-square&logo=swift&logoColor=white)
![AppKit](https://img.shields.io/badge/AppKit-111111?style=flat-square&logo=apple&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0071E3?style=flat-square&logo=apple&logoColor=white)
![CoreAudio](https://img.shields.io/badge/CoreAudio-34C759?style=flat-square)
![EventKit](https://img.shields.io/badge/EventKit-FF3B30?style=flat-square)
![IOKit](https://img.shields.io/badge/IOKit-FF9500?style=flat-square)
![Open-Meteo](https://img.shields.io/badge/Open--Meteo-0A84FF?style=flat-square)
![LRCLIB](https://img.shields.io/badge/LRCLIB-BF5AF2?style=flat-square)

</div>

---

## 📦 Installation

### Option 1 — Download DMG (Recommended)

1. Download **`Notchiko-0.1.0.dmg`** from the [Releases](../../releases/latest) page.
2. Open the `.dmg` and drag **Notchiko.app** into **Applications**.
3. Launch **Notchiko**.
   > **Note:** Since the release is ad-hoc signed, if macOS displays an unidentified developer dialog on first launch, **right-click `Notchiko.app` → Open → Open**.

### Option 2 — Build from Source

```bash
git clone https://github.com/HIRBOWD/notchiko.git
cd notchiko

# Build Notchiko.app
chmod +x scripts/build-app.sh scripts/build-dmg.sh
./scripts/build-app.sh

# Launch immediately
open dist/Notchiko.app

# (Optional) Package a release DMG
./scripts/build-dmg.sh
```

---

## 🔐 Permissions

| Feature | Permission | Notes |
| :--- | :--- | :--- |
| **Apple Music / Spotify** | Automation (Apple Events) | One-click macOS **Allow** prompt |
| **YouTube / YouTube Music** | Automation (Apple Events) | Title, thumbnail & lyrics work automatically; Play/Pause/Next/Prev use native media keys. Enable `Allow JavaScript from Apple Events` in your browser for exact timestamp seeking |
| **Calendar Events** | Calendars | Only requested when you click **Grant Calendar Access** in the Focus tab |
| **Weather & Lyrics** | Network | Uses free **Open-Meteo** & **LRCLIB** APIs — zero API keys required |

---

## ⚙️ Quick Tips

- **Quit from Terminal:**
  ```bash
  osascript -e 'quit app "Notchiko"'
  ```
- **Hide Menu Bar Icon:** Toggle **Hide Menu Bar Icon** in *Settings → Display & Behavior*.
- **Default HUD Behavior:** Volume & Brightness popups are **OFF** by default; Battery & Charging alerts are **ON** by default. Toggle each independently in *Settings* or the *System* tab.
- **Persian (Shamsi) Calendar:** Off by default — enable **Show Iranian (Shamsi) Calendar Date** in *Settings → Appearance & HUDs*.

---

<div align="center">

Created with ❤️ by **Hirbod**

If you enjoy **Notchiko**, consider giving it a ⭐ on GitHub!

</div>
