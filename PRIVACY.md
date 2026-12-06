# Privacy Policy

**Cove** is built as a strictly local-first Windows desktop utility.

## What Cove Does NOT Collect
- No accounts, sign-ins, or personal identifiers.
- No telemetry, usage analytics, crash uploads, or advertising SDKs.
- No clipboard contents, notifications, or dropped file paths ever leave your device.

## Local Storage
- User preferences and pinned Drop Shelf paths are stored locally at `%APPDATA%\Cove\settings.json`.
- Scratchpad notes are stored locally at `%APPDATA%\Cove\notes.json`.
- Daily prayer schedule cache is stored locally at `%APPDATA%\Cove\prayer_cache.json`.
- Clipboard history is kept strictly in memory for the current session and automatically ignores Windows Password Manager / concealed clipboard entries.
- Incoming App Notifications HUD reads the local Windows Notification database (`%LOCALAPPDATA%\Microsoft\Windows\Notifications\wpndatabase.db`) strictly in read-only mode in memory to display HUD toasts.

## Optional Network Access
- **Synced Lyrics:** When music is playing, Cove queries the public [LRCLIB](https://lrclib.net/) API using only the current track's artist, title, album, and duration to display synchronized lyrics.
- **Prayer Times Reminder:** When enabled, Cove resolves your approximate city/coordinates via `ip-api.com` and fetches that day's prayer timetable from `api.aladhan.com` once per day, caching it locally. Can be turned off anytime in Preferences → Modules & HUDs.
- **Spotlight Web Search:** Triggered strictly on explicit user action (pressing Enter on a web query) by opening your default browser.

## Live Liquid Glass Capture
- When **Liquid Glass** mode is enabled, Cove uses lightweight GDI perimeter backdrop sampling strictly in memory to tint and frost the notch glass. No screen frame is ever saved to disk or transmitted anywhere.
- Switching to **Solid** mode completely disables local backdrop sampling.
