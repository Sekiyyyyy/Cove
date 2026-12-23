# Changelog

All notable releases of **Cove** are documented here.

## [2.2.0] — 2026-12-23

### Redesigned UI, Plus Jakarta Sans & Bug Fixes
- **New look for every page:** One set of buttons, segmented controls, switches, and spacing across all notch tabs and Preferences. Text is larger and set in the embedded **Plus Jakarta Sans** again, and sliders, dividers, and upcoming lyric lines are now clearly visible.
- **Tidier Preferences:** Every row shares the same height and alignment, with shorter labels in **EN / ID** and the leftover untranslated or cut-off text fixed.
- **Floating Pill** sits closer to the top edge by default (`6 px`).
- **Spotlight** now finds installed Start Menu apps.
- **File Shelf & Clipboard:** Lists scroll, and shelf files can be dragged back out. Clipboard entries marked private by password managers are skipped.
- **Lyrics:** Titles such as `Song (Official Video)` or `Song - Remastered` now find their lyrics, the closest-duration match is used, and a failed lookup is retried instead of being remembered.

### Fixed
- Quick Notes were lost when the panel closed while typing.
- The panel could stay stuck open, and `Esc` or clicking outside did not always close it.
- **Switch Source** did nothing; the playback position and lyrics could lag behind the player.
- Toasts no longer close an open panel; they appear in its header.
- The notch now follows display scale and resolution changes, and the tray icon returns after Explorer restarts.
- Fixed a memory leak that grew while music was playing, and reduced redraw work while music plays or the pointer moves over the panel.

### Footprint
- `Cove.exe` is now `1.00 MB` (was `0.73 MB`), mostly from the embedded font.

## [2.1.0] — 2026-12-08

### Auto-Startup, Apple-Style UI/UX & Full Lyric + Bug Audit
- **Windows Auto-Startup (`HKCU\...\Run`):** Added native per-user Windows Startup registration (no administrator rights needed) directly in **Preferences → General** and the **System Tray** right-click menu.
- **Zero-Truncation Dynamic & Wrapped Lyrics:**
  - **Compact (Minimized) Pill:** Measures exact rendered DirectWrite width (`IDWriteTextLayout`) and smoothly springs the compact pill width up to `724 px` to fit long lyric lines without cutting them to `...`.
  - **Expanded Lyrics Stage:** Full downward multi-line word wrapping without ellipsis truncation, dynamic per-line height stacking (zero overlaps), live `Active Lyric Font Size` slider support, and working `Carousel / Spring / Fade` transitions.
- **Apple macOS-Inspired Preferences & Notch Polish:**
  - Redesigned native Direct2D Preferences window (`740 × 528` DPI-scaled & centered) with Apple colorful sidebar icon tiles, inset grouped cards with row hairlines, macOS pill toggles, recessed segmented controls, hover states, and full **EN / ID** localization.
  - Upgraded notch tab bar with a recessed Apple segmented rail, hover thumb scaling on Seek & Volume sliders, wrapped multi-line Quick Note with `Enter` newline support, and 1-click 5-time Prayer Schedule toast preview.
- **Bug Audit Fixes:**
  - Fixed **Screen Eyedropper (`Color Pick`)** into a live interactive click-anywhere picker with real-time `#RRGGBB` toast preview (`Esc` to cancel) instead of sampling the notch button itself.
  - Wired **Clean Desktop** to genuinely hide/restore Windows desktop icons (`SHELLDLL_DefView`) and safely restore on exit.
  - Wired live **Microphone & Camera Privacy Dots** via Windows `CapabilityAccessManager` registry checks.
  - Fixed `WM_PREFS_CHANGED` so Liquid Glass, tab disabling, prayer sync, and `Clear Cached Lyrics` (disk + memory) apply immediately.

## [2.0.0] — 2026-12-06

### Migrated to Pure Native Rust (`Win32 + Direct2D + DirectWrite`)
- **Full Native Rust Rewrite:** Rebuilt Cove from C# / .NET 10 WPF to pure native Rust over Win32, Direct2D (`UpdateLayeredWindowIndirect` dirty-rect compositing), DirectWrite, WIC, WASAPI, WinRT SMTC, and `DwmFlush()` VSync pacing.
  - Standalone binary reduced from **78.9 MB** to **`0.70 MB`**, with **zero `.NET` runtime** required.
  - Memory footprint reduced to **~15–16 MB Private RAM** and near-zero idle CPU.
- **Ultra-Lightweight Live Liquid Glass:** Replaced Windows Magnification API (`AMDXN64`/D3D11 overhead) with `GdiStripSampler` perimeter capture + harmonic frosted synthesis + Direct2D `ID2D1BitmapBrush` geometry fill (`~85%` lower RAM with Liquid Glass enabled).
- **Embedded Compressed Cove Logo:** Added compressed icon/tray assets and crisp vector Direct2D **Cove C-Harbor** signature badge in the UI and Preferences sidebar.
- **Location-Synced Prayer Times Reminder:** Auto-detects city/country and caches daily schedules (`prayer_cache.json`, Kemenag RI method 20 for Indonesia, MWL otherwise), shows live next-prayer countdown in **Tools**, and fires notch toasts 10 minutes before and at prayer time.
- **Live App Notifications HUD:** Watches local Windows notification database (`wpndatabase.db` read-only via built-in `winsqlite3.dll`) to surface incoming WhatsApp, Telegram, Discord, and system/app notifications inside the notch.

## [1.1.0] — 2026-12-04

### Preferences, Kinetic UX & Polish
- **Dedicated Preferences Window (`GPU-Accelerated`):** Full 5-category customization modal (`General & Auto-Hide`, `Appearance & Glass`, `Music & Lyrics`, `Modules & HUDs`, `Shortcuts & System`) with Windows 11 DWM rounded corners, accent palette swatches + `Auto Album`, glass tint/blur & hover-zone tuning, plus live Working Set monitor.
- **Liquid Glass Contrast & Legibility:** Adaptive highlight soft-clamping and smoked translucent cards keep all text, sliders, and navigation pills crisp even over bright white windows or split-contrast backgrounds.
- **Zero-Flicker Volume HUD:** Updating volume continuously smoothly animates the progress bar without re-triggering the toast reveal fade/slide animation.
- **Cleaner Synced Lyrics UX:**
  - Compact notch **Lyrics** mode displays a clean `♪` interlude symbol during instrumental pauses instead of flashing the song title between lyric lines.
  - Added lyric **Timing Sync (`-0.2s` / `+0.2s`)**, **Copy Lyric**, **Reload Lyrics**, and selectable **Kinetic Roll / Spring Bloom / Crossfade** transitions plus **Rounded Card / Spinning Vinyl** album art.
- **Expanded Micro Utilities & Controls:**
  - Switched Tools timer into **Timer / Pomodoro / Stopwatch** modes with phase tracking and completion toasts.
  - Added **Keep Awake (Caffeine)** toggle, live **Wi-Fi SSID** readout, proportional **Compact / Balanced / Spacious** notch presets, middle-click Play/Pause, `Esc` collapse, and left-mouse file-drag auto-reveal directly to the **File Drop Shelf**.
  - Added idle power throttling for Liquid Glass capture when user input is inactive.

## [1.0.0] — 2026-12-04

### Initial Public Release
- **Dual Material Engine:** 1-click toggle between real-time **Live Liquid Glass** (live desktop backdrop refraction, frosted crystal interior, curved lens rim dispersion, luminance-adaptive contrast) and matte **Solid Obsidian** (`#09090B`).
- **Dual Geometry:** Switch between **Docked Top Hardware Notch** (flush `Top = 0` with concave ear fillets) and **Floating Pill** capsule.
- **Kinetic Motion & Typography:** Embedded **Plus Jakarta Sans** + `Cascadia Mono`, elastic spring morphing, hover anticipation breath, sliding tab indicator, 30 fps 5-bar reactive equalizer, breathing album art, and kinetic slide-up synced lyrics.
- **Media & Audio:** Native Windows SMTC integration, synced LRCLIB lyrics (expanded + collapsed karaoke strip), seek bar, source switcher, and 1-click Audio Output Device switcher.
- **Spotlight (`Alt + Space`):** Inline math calculator, app launcher, system commands, and web search.
- **Productivity & Control Center:** File Drop Shelf, Clipboard History + Clean Text, Focus Timer, Area Screenshot, Windows OCR, Color Picker, QR Scanner, Scratchpad Note, Per-App Audio Mixer, CPU/RAM/Battery telemetry, Volume & Laptop Brightness sliders, Wi-Fi, Bluetooth, Mic Mute, Focus Mode, Clean Desktop, and Lock.
- **Bilingual UI:** English (`EN`) and Bahasa Indonesia (`ID`).
