# Install and use the desktop app

The World Monitor desktop app is a native Tauri application that packages the full dashboard with a local Node.js sidecar. It runs on Windows, macOS, and Linux.

## Why use the desktop app

| Feature | Desktop app | Web (worldmonitor.app) |
|---|---|---|
| API key storage | OS keyring — never plaintext | Stored in browser / server env |
| Sidecar API server | Runs locally, handles all /api/ calls | Vercel edge functions |
| Offline capability | Partial (sidecar works without internet) | No |
| Performance | Native rendering, local API latency | Network latency to Vercel |
| Automatic updates | Update check every 6 hours, badge notification | Always latest on page load |
| System tray | Yes — minimize to tray, launch on startup | No |

The desktop app is the best choice for users who want to keep API credentials off third-party infrastructure or need the lowest-latency experience.

## Download and install

Download the installer for your platform from [worldmonitor.app](https://worldmonitor.app):

| Platform | File type | Direct download |
|---|---|---|
| Windows x64 | `.exe` installer | [worldmonitor.app/api/download?platform=windows-exe](https://worldmonitor.app/api/download?platform=windows-exe) |
| macOS Apple Silicon (M1/M2/M3) | `.dmg` | [worldmonitor.app/api/download?platform=macos-arm64](https://worldmonitor.app/api/download?platform=macos-arm64) |
| macOS Intel | `.dmg` | [worldmonitor.app/api/download?platform=macos-x64](https://worldmonitor.app/api/download?platform=macos-x64) |
| Linux x64 | `.AppImage` | [worldmonitor.app/api/download?platform=linux-appimage](https://worldmonitor.app/api/download?platform=linux-appimage) |

**Windows:** Run the `.exe` installer and follow the prompts. Windows SmartScreen may show a warning on first run — click "More info" then "Run anyway".

**macOS:** Open the `.dmg`, drag World Monitor to Applications. On first launch, macOS Gatekeeper may block the app. Right-click the app icon in Finder and select "Open" to bypass the warning. You only need to do this once.

**Linux:** Make the AppImage executable and run it:

```bash
chmod +x WorldMonitor-*.AppImage
./WorldMonitor-*.AppImage
```

To integrate with your desktop environment, most AppImage launchers (such as AppImageLauncher) can handle this automatically.

## First launch

When you open World Monitor for the first time:

1. The app starts the Node.js sidecar automatically in the background. The sidecar launches on a dynamic local port and handles all `/api/*` requests locally.
2. During the 5–10 seconds while the sidecar initialises, the status indicator in the toolbar shows "Starting…". Once it reads "Local API", the sidecar is ready.
3. If the sidecar fails to start for any reason, the app falls back transparently to the cloud API at worldmonitor.app. The toolbar indicator shows "Cloud" when this happens.
4. The main dashboard loads with all public data sources active. Add API keys (see below) to unlock additional feeds.

> **Note:** The sidecar token changes on every launch. It prevents other processes running on the same machine from accessing the sidecar. You do not need to manage this token manually.

## Adding API keys

Desktop API keys are stored in the OS credential manager — macOS Keychain, Windows Credential Manager, or the Linux secret service. They are never written to a plaintext file.

**To add or update a key:**

1. Open the Settings window: press **Cmd+,** on macOS or **Ctrl+,** on Windows and Linux, or use the app menu.
2. Click the **API Keys** tab.
3. Find the key you want to add (for example, `GROQ_API_KEY`).
4. Paste your key into the input field and click **Save**.
5. The app validates the key against the upstream API and shows a green checkmark on success.

Changes take effect immediately. The main window hot-reloads API credentials without requiring a restart — you do not need to close and reopen the app.

> **Tip:** All secrets are stored in a single consolidated vault entry in the OS keychain. On macOS, this means you will see exactly one Keychain authorization prompt per app launch, not one prompt per key.

For a list of all available keys and what each one unlocks, see [Configure API keys](./configure-api-keys.md).

## Switching variants

World Monitor ships several variants (for example, World Monitor, Tech Monitor). On the web, variants are determined by the hostname. In the desktop app, you switch variants manually:

1. Open the Settings window (Cmd/Ctrl+,).
2. Navigate to the **General** or **Variant** section.
3. Select the variant from the dropdown.
4. The app reloads with the new variant's layer set and branding.

## The three windows

The desktop app has three distinct windows:

| Window | How to open | Purpose |
|---|---|---|
| Main app | Default window on launch | The map dashboard and all data layers |
| Settings | Cmd/Ctrl+, or app menu | API keys, LLM config, debug logs |
| Live channels | App menu → Live Channels | Streaming intelligence feeds and alerts |

Each window runs in an independent webview with its own JavaScript context. Saving a secret in the Settings window broadcasts it to the main window via a `localStorage` change event — the main window updates its data feeds without requiring a restart.

## Desktop-specific behaviors

### Auto-rotate and idle mode

The map rotates automatically after a configurable idle period. To adjust or disable this, open Settings → General and find the "Auto-rotate after idle" setting.

### System tray

The app minimizes to the system tray when you close the main window. To quit completely, right-click the tray icon and select "Quit". To configure the app to launch at login, right-click the tray icon and enable "Launch on startup".

### macOS menu bar

On macOS, the Edit menu provides standard Cut, Copy, and Paste commands that work in all text fields within the app, including the API Keys inputs and the search bar.

### DevTools

To open the embedded web inspector for debugging, press **Cmd+Alt+I** on macOS or **Ctrl+Alt+I** on Windows and Linux.

### Auto-update notifications

The app checks for new versions every 6 hours. When an update is available, a badge appears in the toolbar with a link to download the new version. You can dismiss the notification per-version. Updates are not applied automatically — you download and install the new version manually.

## Verification

Confirm the sidecar is running correctly:

1. Open the main app window.
2. Look at the status indicator in the top toolbar. It should read **"Local API"**.
3. Open any event detail panel by clicking a marker on the map. If AI summaries are loading, the sidecar is handling requests correctly.

To check which API (local vs cloud) a specific request used, open Settings → Debug & Logs. The traffic log shows each request with its source ("local" or "cloud"), status code, and latency.

## Troubleshooting

| Issue | Fix |
|---|---|
| "Sidecar not ready" message on launch | Wait 5–10 seconds. If the message persists after 30 seconds, quit and relaunch the app. |
| Toolbar shows "Cloud" instead of "Local API" | The sidecar failed to start. Check Settings → Debug & Logs for startup errors. Relaunching usually fixes this. |
| Slow API responses | If the toolbar shows "Cloud", you are hitting the remote Vercel API. Check the sidecar status as above. |
| macOS: "App can't be opened because it is from an unidentified developer" | Right-click the app in Finder and select Open. Click Open again in the dialog. This only needs to be done once. |
| macOS: Keychain prompt appears on every launch | This is expected — one prompt authorises the app to read the consolidated secrets vault. Click "Allow". |
| Linux: AppImage won't launch | Run `chmod +x WorldMonitor-*.AppImage` first. If it still fails, check that FUSE is installed: `sudo apt install fuse libfuse2` (Ubuntu/Debian). |
| Linux: No secrets saved after restart | Ensure a secret service is running. Install and start `gnome-keyring` or `kwallet`. |
| API key shows red validation indicator | The key value is incorrect or the upstream API is unreachable. Verify the key at its provider's dashboard, then re-enter it. |
| App shows outdated data | The sidecar caches some responses. Force a refresh by restarting the app, or wait for the next cache TTL cycle (typically 5–30 minutes depending on the data source). |
