You can drive Smart Connect for Linux from the GTK4 desktop app (`smartconnect-gui`), the Noctalia Shell panel plugin, the CLI, or directly from the Smart Connect app tiles on your Motorola phone. Every front-end connects to `$XDG_RUNTIME_DIR/smartconnectd.sock`, so they stay in sync when used side by side.

## GTK4 desktop app (`smartconnect-gui`)

Launch **Smart Connect** from your application menu or run `smartconnect-gui` (`smartconnect-gui --background` starts it hidden to the system tray).

### Shell layout and navigation

The `240 px` sidebar collapses automatically below `1000 px` window width or manually via `Ctrl+\` (`F9`). It holds the brand header, an endpoint switcher popover (*Pair new phone...*, *Endpoint Telemetry*, *Preferences*, *Connect/Disconnect*), the six workspace tabs, and a footer connection button. Window geometry, maximized state, active tab, and close behavior are saved in `~/.config/smartconnect-linux/gui.json` (default `1180x760`, minimum `960x600`).

Across the top sits a `56 px` header bar showing `<Device> / <View>` breadcrumbs, a live status dot, the **Command Palette** button (`Ctrl+K`), **About Developer**, **Endpoint Telemetry**, the primary **Connect / Disconnect** action, and a `...` overflow menu (*Pair new phone...*, *Command Palette...*, *Endpoint Telemetry*, *Check for Updates...*, *Preferences*, *Keyboard Shortcuts*, *About Developer*, *About Smart Connect*, *Quit*).

### What each workspace tab does

| Tab | Shortcut | Capabilities |
|---|---|---|
| **Phone** | `Ctrl+1` / `Alt+1` | Device identity card with phone wallpaper or monogram, inline local nickname rename (`deviceAlias` saved in `gui.json`), **Mirror screen**, **Telemetry**, **Connect / Disconnect**, **Pair a new phone**, unread message link, 4-column telemetry tiles (Battery with charging state, Wi-Fi link, Cellular signal, Bluetooth), Cross Control quick-launch card, and Continuity summary cards wired to Apps, Storage Mount, and Folder Share. When disconnected or when `smartconnectd` is stopped, shows cached data from `~/.local/state/smartconnect-linux/last-device.json` plus a **Start service** button. |
| **Apps** | `Ctrl+2` / `Alt+2` | Searchable (`Ctrl+F`) phone app grid and recent chips (`AppsPrefs.recent`, up to 8 apps), populated via `smartconnect-mirror --list-apps --json` and cached in `~/.cache/smartconnect/apps.json`. Uses cached launcher icons from `~/.cache/smartconnect-linux/app-icons/`. Lists active app-streaming sessions with **Close** buttons. |
| **Display** | `Ctrl+3` / `Alt+3` | Cross Control 3-mode selector (*Shared mouse and keyboard*, *Duplicate display*, *Extend display*), interactive drag-and-drop phone-position editor (`crosscontrol.json`), and shared display controls (`display.json`: resolution preset or custom `WxH`, scale 100% to 300%, target output via `--list-outputs`, OSK height, audio toggle, rotation follow, bitrate, frame rate, and **Apply Changes**). Surfaces setup warnings if `vkms` or `wvkbd` is missing. |
| **Files** | `Ctrl+4` / `Alt+4` | Phone storage card (**Mount**, **Open in Files**, **Unmount**, and quick-folder shortcuts for Camera, Screenshots, Downloads, Documents), mount location setting (default `~/Phone`), *Mount automatically when connected* switch, and the *Share with the phone* section (`smartconnect-files serve`, shared directory selector, *Include hidden files*, and *Let the phone delete files*). |
| **Notifications** | `Ctrl+5` / `Alt+5` | Recent phone notifications grouped under *Today* with **Clear all**, inline reply inputs for replyable notifications, per-notification `...` menu (*Open on phone*, *Dismiss*, *Mute app* / *Unmute*), and a *Muted apps* section with **Unmute** buttons. |
| **Webcam** | `Ctrl+6` / `Alt+6` | Start/Stop streaming, 10-second **Test pattern**, live **Flip camera**, **Torch** toggle, **Zoom** controls, quality (`low`/`medium`/`high`/`max`) and backend (`auto`/`v4l2`/`pipewire`) settings saved to `webcam.json`, and live `smartconnect-webcam --check --json` readiness diagnostics (showing `v4l2loopback`, PipeWire, and Secure Boot hints). |

### Command Palette (`Ctrl+K`) and keyboard shortcuts

Press `Ctrl+K` from anywhere in the window to open the Command Palette. You can filter workspace tabs, daemon/mirror/mount/Cross Control/webcam/update actions, or launch any cached phone app directly by typing its name or package ID.

| Shortcut | Action |
|---|---|
| `Ctrl+K` | Open Command Palette |
| `Ctrl+\` or `F9` | Toggle sidebar visibility |
| `Ctrl+1` to `Ctrl+6` (or `Alt+1` to `Alt+6`) | Switch between Phone, Apps, Display, Files, Notifications, and Webcam |
| `Ctrl+F` | Focus search box on Apps tab |
| `Ctrl+Shift+P` | Open QR pairing dialog |
| `Ctrl+,` | Open Preferences |
| `Ctrl+?` | Show Keyboard Shortcuts dialog |
| `Ctrl+W` | Close or hide window to tray |
| `Ctrl+Q` | Quit app, unmount/unshare files, and stop managed daemon |

### System tray icon

When your desktop provides a `StatusNotifierItem` host, `smartconnect-gui` shows a tray icon whose state and hover tooltip track whether `smartconnectd` is offline, starting, disconnected, or connected (including phone battery, charging state, Wi-Fi, cellular, and Bluetooth status). Left-clicking toggles the window; right-clicking opens shortcuts to every workspace tab, **Connect** / **Disconnect**, **Pair New Phone...**, and **Quit Smart Connect**.

## Noctalia Shell plugin

Requires **Noctalia Shell 4.4.0 or newer**. Once installed in `~/.config/noctalia/plugins/smart-connect` and enabled in **Settings -> Plugins**, you can place its widget in the bar or Control Center.

### Panel and bar features

The bar widget displays your phone's battery percentage and can hide automatically when disconnected via plugin settings. Opening the panel shows the phone card at the top with its wallpaper thumbnail, device name, connection status, Wi-Fi/cellular/battery/unread badges, and a top-right QR icon for pairing.

Below the phone card sit six quick-action tiles:
1. **Mirror screen** (`smartconnect-mirror`).
2. **Cross Control** (`smartconnect-crosscontrol`), with an edge-cycling chip (`Right`, `Left`, `Top`, `Bottom`).
3. **Phone as display** (`smartconnect-display`), with an `Extend` / `Duplicate` mode-switching chip.
4. **Connect / Disconnect** over Wi-Fi or Bluetooth LE.
5. **Phone files** (`smartconnect-files mount`), showing *Mounting...*, a clickable **Open** chip once mounted, and **Unmount**. Closing the Noctalia panel leaves a live mount active; reopening the panel adopts live mounts and cleans up stale ones.
6. **Phone webcam** (`smartconnect-webcam`), with a quality-cycling chip (`Low`, `Medium`, `High`, `Max`) when idle and a **Flip camera** chip while streaming.

Under the tiles, the notification feed shows recent phone notifications with inline reply boxes and a per-app mute bell button.

### Plugin settings and IPC keybindings

Under Noctalia plugin settings, you can set `hideWhenDisconnected`, custom command names or paths (with `~` expansion) for `mirrorBinary`, `displayBinary`, `webcamBinary`, and `filesBinary`, the `filesDir` mount path (default `~/Phone`), shared `display.json` and `webcam.json` preferences, and muted notification packages.

The plugin exposes the `plugin:smart-connect` IPC target for compositor keybindings:

```sh
qs -c noctalia-shell ipc call plugin:smart-connect toggle
qs -c noctalia-shell ipc call plugin:smart-connect connect
qs -c noctalia-shell ipc call plugin:smart-connect disconnect
qs -c noctalia-shell ipc call plugin:smart-connect mirror
qs -c noctalia-shell ipc call plugin:smart-connect display toggle
qs -c noctalia-shell ipc call plugin:smart-connect display start     # or stop, extend, duplicate
qs -c noctalia-shell ipc call plugin:smart-connect webcam toggle     # or start, stop, switch, torch
```

Omit `-c noctalia-shell` if Noctalia is your default Quickshell configuration.
