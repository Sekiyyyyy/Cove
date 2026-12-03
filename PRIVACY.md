# Privacy Policy

**Cove** is built as a strictly local-first Windows desktop utility.

## What Cove Does NOT Collect
- No accounts, sign-ins, or personal identifiers.
- No telemetry, usage analytics, crash uploads, or advertising SDKs.
- No clipboard or file contents ever leave your device.

## Local Storage
- User preferences and pinned Drop Shelf paths are stored locally at `%APPDATA%\Cove\settings.json`.
- Scratchpad notes are stored locally at `%APPDATA%\Cove\notes.json`.
- Diagnostic error logs (if any occur) are written locally to `%LOCALAPPDATA%\Cove\log.txt`.
- Clipboard history is kept strictly in memory for the current session and automatically ignores Windows Password Manager / concealed clipboard entries.

## Optional Network Access
- **Synced Lyrics:** When music is playing, Cove queries the public [LRCLIB](https://lrclib.net/) API using only the current track's artist, title, album, and duration to display synchronized lyrics.
- **Spotlight Web Search:** Triggered strictly on explicit user action (pressing Enter on a web query) by opening your default browser.

## Live Liquid Glass Capture
- When **Liquid Glass** mode is enabled, Cove uses the local Windows Magnification API strictly in memory to blur and refract the screen region directly behind the notch. No frame is ever saved to disk or transmitted anywhere.
- Switching to **Solid** mode completely disables local backdrop capture.
