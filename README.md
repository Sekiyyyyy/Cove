<div align="center">
  <br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cove-wordmark-darkmode.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/cove-wordmark-lightmode.svg" />
    <img alt="Cove" src="./assets/cove-wordmark-darkmode.svg" width="220" />
  </picture>

  <h3>Kinetic Live Liquid Glass &amp; Obsidian Dynamic Island for Windows 10 / 11</h3>

  <p>
    Ultra-lightweight native Windows utility <strong>rewritten in pure Rust (Win32 + Direct2D + DirectWrite)</strong> —
    <br />
    zero Electron, zero WebView2, zero .NET runtime: <strong>0.73 MB</strong> standalone executable &amp; <strong>~15 MB RAM</strong> even with Liquid Glass enabled.
  </p>

  <p>
    <a href="https://github.com/Sekiyyyyy/Cove/releases/latest">
      <img src="https://img.shields.io/github/v/release/Sekiyyyyy/Cove?display_name=tag&style=for-the-badge&color=F97316&labelColor=111114" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-111114?style=for-the-badge&logo=windows11&logoColor=FAFAFA" alt="Windows 10/11 x64" />
    <img src="https://img.shields.io/badge/Engine-Pure%20Rust%20%C2%B7%20Win32%20%2B%20Direct2D-111114?style=for-the-badge&logo=rust&logoColor=F97316" alt="Pure Rust Win32 Direct2D" />
    <a href="./LICENSE">
      <img src="https://img.shields.io/badge/License-Proprietary-111114?style=for-the-badge" alt="Proprietary License" />
    </a>
  </p>

  <p>
    <a href="https://cove-notch.vercel.app"><strong>Visit Website &amp; Interactive Demo</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/Sekiyyyyy/Cove/releases/latest"><strong>Download Latest Release (v2.1.0)</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="./CHANGELOG.md">Changelog</a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/Sekiyyyyy/Cove/issues/new?template=bug_report.yml">Report Bug</a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/Sekiyyyyy/Cove/issues/new?template=feature_request.yml">Request Feature</a>
  </p>
  <br />
</div>

> **What's New in v2.1.0:** Native **Windows Auto-Startup** (`HKCU\...\Run`, no admin needed), **Apple macOS-inspired Preferences** (`EN / ID`), **zero-truncation dynamic compact & multi-line wrapped lyrics**, live **Screen Eyedropper**, real **Clean Desktop**, live **Mic/Camera Privacy Dots**, and 12 audit bug fixes — still just **`0.73 MB`** and **`~14.6 MB` Private RAM** with Live Liquid Glass enabled.

---

## Why Cove?

Most Dynamic Island apps for Windows run inside Electron, WebView2, or heavy managed runtimes, consuming 100–400 MB of RAM. **Cove v2.1.0** is engineered directly in **native Rust** over Win32 layered surfaces and Direct2D (`Compact` / `Balanced` / `Spacious` presets, starting from `32 px` collapsed) so it stays razor-fast, unobtrusive, and whisper-light on system memory.

### Core Highlights

| Feature | Description |
| :--- | :--- |
| **Pure Native Rust Engine** | Built from the ground up with Win32, Direct2D (`UpdateLayeredWindowIndirect` dirty-rect), DirectWrite, WIC, WASAPI, WinRT SMTC, and `DwmFlush()` VSync pacing — `0.73 MB` single `.exe`, ~14–16 MB Private RAM. |
| **Lightweight Live Liquid Glass & Obsidian** | Switch in one click between **Live Liquid Glass** (zero-Magnifier perimeter backdrop sampling, harmonic frosted synthesis, `ID2D1BitmapBrush` compositing, crystal sheen, and adaptive dark/light contrast) and matte **Solid Obsidian** (`#09090B`, ~0% idle CPU). |
| **Location-Synced Prayer Times Reminder** | Automatically detects your city/country, syncs daily prayer schedules (Kemenag RI method for Indonesia, MWL internationally) cached locally, displays next-prayer countdown in **Tools**, and triggers notch toasts **10 minutes before** and **at prayer time**. |
| **Live App Notifications HUD** | Monitors local Windows notification database (`wpndatabase.db` via built-in `winsqlite3.dll`) and surfaces incoming messages (WhatsApp, Telegram, Discord, Mail, etc.) cleanly inside the notch. |
| **Docked Notch & Floating Pill** | Choose between a top-edge **Hardware Notch** with smooth concave ear fillets or a detached **Floating Pill** capsule, plus **Always Pinned**, **Auto-Hide on Hover**, or **Media Only** visibility. |
| **Apple-Style Preferences & Auto-Startup** | macOS-inspired Direct2D Settings window (full **EN / ID**) with **Start with Windows** (`HKCU\...\Run`), visibility, hover zone width/delay, scroll-wheel action (`Volume` / `Seek`), accent palette (`Cove Orange`, `Blue`, `Emerald`, `Rose`, `Violet`, `Mono`, or `Auto Album`), notch presets, and module toggles. |
| **Media + Dynamic & Wrapped Lyrics** | Native Windows SMTC integration (Spotify, Wavly, YouTube Music, Apple Music, VLC, browsers), seek slider, **1-click Audio Output Switcher**, middle-click Play/Pause, reactive 5-bar equalizer, and synced LRCLIB lyrics that dynamically widen the compact pill (no `...` cutoff) and wrap multi-line downward when expanded. |
| **Inline Spotlight (`Alt + Space`)** | Instant calculator (`24*15`), installed app launcher, quick Windows settings commands, and web search directly inside the notch. |
| **File Drop Shelf & Clipboard** | Drag files into the top notch edge to auto-open Shelf, stage them, and drag out anywhere later; includes password-manager-safe clipboard history and 1-click formatting cleaner. |
| **Built-in Micro Utilities & System Control** | **Timer / Pomodoro / Stopwatch**, Area Screenshot, Scratchpad Note, live CPU/RAM/Battery telemetry, zero-flicker Volume & Charger HUDs, Brightness, Wi-Fi SSID, Keep Awake, Mic/Camera privacy dots, and bilingual **EN / ID** UI. |

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Alt + O` | Expand / collapse Cove notch |
| `Alt + Space` | Open inline Spotlight search & calculator |
| `Ctrl + Alt + I` | Hide / show Cove |
| `Ctrl + Alt + S` | Capture area screenshot (copied & saved) |

---

## Installation

> **Note:** Cove is a **closed-source (proprietary)** desktop application distributed exclusively via official binary releases in this repository.

### Option A — Windows Installer (Recommended, 2.52 MB)
1. Download **`Cove-Setup-v2.1.0-win-x64.exe`** from [**GitHub Releases**](https://github.com/Sekiyyyyy/Cove/releases/latest).
2. Run the modern Windows Setup Wizard (auto Light/Dark mode) to choose your install folder (defaults to `%LocalAppData%\Programs\Cove`, no Admin prompt required), create Start Menu / Desktop shortcuts, enable Windows Auto-Startup, and register clean uninstallation in **Windows Settings → Installed Apps**.

### Option B — Portable Standalone `.exe` / `.zip`
- Download **`Cove-v2.1.0-win-x64.exe`** (`0.73 MB`, double-click to run directly) or **`Cove-v2.1.0-win-x64.zip`** (`0.37 MB`, extract anywhere and run `Cove.exe`).

### System Requirements
- **OS:** Windows 10 (19041+) or Windows 11 (64-bit)
- **Runtime:** None required (pure native Windows binary)
- **Footprint:** ~14–16 MB Private RAM (both Solid Obsidian & Live Liquid Glass) · ~0% idle CPU

---

## Privacy & Security

Cove runs **100% locally** on your machine — no account required, no telemetry, no analytics, and no ads. External requests are made **only** for synced lyrics (`lrclib.net`) and, when Prayer Times Reminder is enabled, daily prayer schedule sync (`ip-api.com` / `api.aladhan.com` cached locally per day). See [PRIVACY.md](./PRIVACY.md) and [SECURITY.md](./SECURITY.md) for full details.

---

## License & Attributions

- **Cove** is proprietary software. Copyright &copy; 2026 **Ky (Sekiyyyyy) / Cove**. All rights reserved. See [LICENSE](./LICENSE).
- Cove incorporates permissively licensed open-source components (MIT, Apache-2.0, SIL OFL 1.1). Full license notices are documented in [THIRD-PARTY-NOTICES.txt](./THIRD-PARTY-NOTICES.txt).
