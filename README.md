<div align="center">
  <br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cove-wordmark-darkmode.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/cove-wordmark-lightmode.svg" />
    <img alt="Cove" src="./assets/cove-wordmark-darkmode.svg" width="220" />
  </picture>

  <h3>Kinetic Live Liquid Glass &amp; Obsidian Dynamic Island for Windows 10 / 11</h3>

  <p>
    Ultra-lightweight native Windows utility engineered in pure C# &amp; WPF (.NET 10) —
    <br />
    zero Electron, zero WebView2 bloat, fluid spring physics, and real-time optical refraction.
  </p>

  <p>
    <a href="https://github.com/Sekiyyyyy/Cove/releases/latest">
      <img src="https://img.shields.io/github/v/release/Sekiyyyyy/Cove?display_name=tag&style=for-the-badge&color=F97316&labelColor=111114" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-111114?style=for-the-badge&logo=windows11&logoColor=FAFAFA" alt="Windows 10/11 x64" />
    <img src="https://img.shields.io/badge/Runtime-Native%20.NET%2010%20WPF-111114?style=for-the-badge" alt="Native .NET 10 WPF" />
    <a href="./LICENSE">
      <img src="https://img.shields.io/badge/License-Proprietary-111114?style=for-the-badge" alt="Proprietary License" />
    </a>
  </p>

  <p>
    <a href="https://github.com/Sekiyyyyy/Cove/releases/latest"><strong>Download Latest Release</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="./CHANGELOG.md">Changelog</a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/Sekiyyyyy/Cove/issues/new?template=bug_report.yml">Report Bug</a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/Sekiyyyyy/Cove/issues/new?template=feature_request.yml">Request Feature</a>
  </p>
  <br />
</div>

---

## Why Cove?

Most Dynamic Island apps for Windows run inside Electron or embedded browser engines (WebView2), consuming 150–400 MB of RAM and cluttering the top of your screen. **Cove** is built natively for Windows with a Swiss-minimalist `520 × 208 px` expanded hub (`32 px` collapsed) that stays unobtrusive, responsive, and light on resources.

### Core Highlights

| Feature | Description |
| :--- | :--- |
| **Live Liquid Glass & Solid Obsidian** | Switch in one click between **real-time optical Liquid Glass** (live backdrop frosted center, curved lens rim refraction, subtle RGB chromatic dispersion, and luminance-adaptive contrast) and matte **Solid Obsidian** (`#09090B`, ~0% idle CPU). |
| **Docked Notch & Floating Pill** | Choose between a top-edge **Hardware Notch** with smooth concave ear fillets or a detached **Floating Pill** capsule. |
| **Kinetic Spring Motion** | Elastic overshoot morphing, hover anticipation breath, spring sliding tab indicator, 30 fps 5-bar reactive equalizer (pauses automatically when idle), breathing album art, and kinetic slide-up synced lyrics. |
| **Media + Live Synced Lyrics** | Native Windows SMTC integration (Spotify, Wavly, YouTube Music, Apple Music, VLC, browsers), seek slider, **1-click Audio Output Switcher** (Headphones ↔ Speakers), and synced LRCLIB lyrics both expanded and inside the collapsed notch. |
| **Inline Spotlight (`Alt + Space`)** | Instant calculator (`24*15`), installed app launcher, quick Windows settings commands, and web search directly inside the notch. |
| **File Drop Shelf & Clipboard** | Drag files into the notch to stage them and drag out anywhere later; includes password-manager-safe clipboard history and 1-click formatting cleaner. |
| **Built-in Micro Utilities** | Focus / Pomodoro Timer (`5m / 15m / 25m`), Area Screenshot, Windows OCR Text Capture, Eyedropper Color Picker (`HEX/RGB`), QR Code Scanner, Scratchpad Note, and Per-App Volume Mixer. |
| **System Control Center** | On-demand CPU, Memory & Battery telemetry (polled only when open), Master Volume & Laptop Display Brightness sliders, Wi-Fi, Bluetooth, Mic Mute, Focus Mode, Clean Desktop, Lock, plus live Volume & Charger HUD toasts. |
| **Privacy & Focus First** | Live Mic/Camera indicator dots with active app tooltips, automatic hide in fullscreen games/videos, and bilingual **English (`EN`) / Bahasa Indonesia (`ID`)** UI. |

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Alt + O` | Expand / collapse Cove notch |
| `Alt + Space` | Open inline Spotlight search & calculator |
| `Ctrl + Alt + I` | Hide / show Cove |
| `Ctrl + Alt + S` | Capture area screenshot (copied & saved) |
| `Ctrl + Alt + X` | Screen OCR text capture |

---

## Installation

> **Note:** Cove is a **closed-source (proprietary)** desktop application distributed exclusively via official binary releases in this repository.

1. Download the latest `Cove-vX.Y.Z-win-x64.zip` from [**GitHub Releases**](https://github.com/Sekiyyyyy/Cove/releases/latest).
2. Extract the archive to any folder (e.g. `C:\Apps\Cove\`).
3. Ensure the [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) is installed.
4. Run **`Cove.exe`** (or `Run-Cove.bat`).

### System Requirements
- **OS:** Windows 10 (19041+) or Windows 11 (64-bit)
- **Runtime:** [.NET 10 Desktop Runtime (win-x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
- **Footprint:** ~15–20 MB idle RAM in Solid mode · ~40 MB in Live Liquid Glass mode · ~0% idle CPU

---

## Privacy & Security

Cove runs **100% locally** on your machine — no account required, no telemetry, no analytics, and no ads. Network requests are made **only** when fetching synced lyrics for the currently playing track via LRCLIB. See [PRIVACY.md](./PRIVACY.md) and [SECURITY.md](./SECURITY.md) for full details.

---

## License & Attributions

- **Cove** is proprietary software. Copyright &copy; 2026 **Ky (Sekiyyyyy) / Cove**. All rights reserved. See [LICENSE](./LICENSE).
- Cove incorporates permissively licensed open-source components (MIT, Apache-2.0, SIL OFL 1.1). Full license notices are documented in [THIRD-PARTY-NOTICES.txt](./THIRD-PARTY-NOTICES.txt).
