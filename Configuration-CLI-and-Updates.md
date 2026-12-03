## Command-line reference

### `smartconnectd`

```sh
smartconnectd [OPTIONS] [COMMAND]
```

Running without a subcommand starts the daemon; passing a subcommand talks to the running daemon over `$XDG_RUNTIME_DIR/smartconnectd.sock` and prints a JSON reply.

| Option | Default | Effect |
|---|---|---|
| `--port <PORT>` | `52020` | TCP port for TLS WebSocket control channel, `/readyfor/mdns`, and PC `fex` routes. |
| `--ip <IP>` | auto | LAN IPv4 addresses advertised in pairing QRs and invites (repeatable). Default skips virtual/VPN/container interfaces. |
| `--name <NAME>` | hostname | Display name shown on the phone (saved in `identity.json`). Systemd unit passes `"Linux PC"`. |
| `--state-dir <DIR>` | `$XDG_DATA_HOME/smartconnect-linux` | Identity, cert, pairings, QR SVG, and `--session-log` directory. |
| `--token-ttl <SECONDS>` | `180` | Lifetime of pairing invite tokens (`600` in `smartconnectd.service`). |
| `--light-terminal` | off | Invert terminal QR colors for light terminal backgrounds. |
| `--no-ble` | off | Disable the experimental BLE peripheral advertiser/GATT server (recommended; systemd default). Does not disable BLE wake. |
| `--no-ble-wake` | off | Disable Bluetooth LE central wake during reconnects. |
| `--extra-tiles <SVC[=FLAGS],...>` | none | Experimental: advertise extra service IDs in the service 25 `cap` map (e.g. `20`). |
| `--session-log` | off | Record redacted JSONL frame logs to `<state-dir>/sessions/`. |
| `--lock-command <CMD>` | none | Shell command (`sh -c`) used by the PC lock tile instead of Noctalia IPC / `loginctl`. |

Subcommands: `status`, `subscribe`, `connect`, `disconnect`, `pair`.

### `smartconnect-mirror`

```sh
smartconnect-mirror [--host [--resize] | --desktop | --app PKG [CMP] | --list-apps [--json]
                     | --sessions | --close SID]
```

- *(no arguments)*: mirror the full phone screen (delegates to `--host` if running).
- `--host [--resize]`: run the stream host serving `smartconnect-mirror.sock`, answering phone-initiated streams and headless notification actions (`--resize` enables opt-in window resize).
- `--desktop`: request Motorola's Mobile desktop view.
- `--app PKG [CMP]`: launch a single phone app into its own window.
- `--list-apps [--json]`: fetch and print installed apps (falls back to `~/.cache/smartconnect/apps.json` after 15 s).
- `--sessions` / `--close SID`: inspect or close active streams on the host.

### `smartconnect-crosscontrol`

```sh
smartconnect-crosscontrol [--edge left|right|top|bottom] [--span START:END] [--backend auto|layer-shell|portal]
                          [--output NAME] [--gain 1.6] [--exit-px 12] [--no-in-use-cap] [--accept]
```

Defaults load from `~/.config/smartconnect-linux/crosscontrol.json`. `--output` applies to `layer-shell` only. `--accept` sends `cmd 1 trigger:1` right away (used by `smartconnectd` when started from the phone's tile).

### `smartconnect-display`

```sh
smartconnect-display [--mode mirror|extend] [--side SIDE] [--output NAME|auto]
                     [--size WxH|native|requested] [--display-scale N] [--osk-height PCT]
                     [--audio|--no-audio] [--follow-rotation|--no-follow-rotation]
                     [--test-pattern [--pattern NAME]] [--scale N] [--x264] [--bitrate KBPS] [--fps N]
                     [--config PATH|--no-config] [--replace]
smartconnect-display --list-outputs
```

Defaults load from `~/.config/smartconnect-linux/display.json` (`--no-config` ignores it; `--config PATH` uses a custom file). `--replace` stops any running display session before starting.

### `smartconnect-webcam`

```sh
smartconnect-webcam [--start | --answer | --stop | --check [--json] | --test-pattern [SECONDS]
                     | --switch-camera | --torch | --zoom N | --cameras]
                    [--output auto|v4l2|pipewire|none] [--device /dev/videoN] [--size WxH]
                    [--quality low|medium|high|max]
```

Defaults load from `~/.config/smartconnect-linux/webcam.json`. `--size` defaults to `1280x720`; `--test-pattern` defaults to `10` seconds.

### `smartconnect-files`

```sh
smartconnect-files fingerprint [--state-dir DIR]
smartconnect-files list [--path /sdcard] [--state-dir DIR]
smartconnect-files mount --mountpoint DIR [--path /sdcard] [--state-dir DIR]
smartconnect-files serve [--sharedir DIR] [--include-hidden] [--read-only] [--label /NAME] [--port 2049] [--ip ADDR] [--state-dir DIR]
```

`list` and `mount` also accept offline test flags `--ip`, `--mount-port`, `--nfs-port`, and `--fp` to bypass the `cmd=1001` daemon handshake.

### `smartconnect-fex` and `smartconnect-gui`

- `smartconnect-fex fetch-app-icons [--out DIR] [--phone IP] [--timeout 30]`
- `smartconnect-fex pull --host IP --port N --fingerprint HEX [--token T] --out DIR`
- `smartconnect-gui [--background]`

## Configuration files and binary discovery

### JSON configuration files (`$XDG_CONFIG_HOME/smartconnect-linux/`)

- `gui.json`: GTK window geometry, active tab, `hideOnClose`, `deviceAlias`, recent apps, file mount/share preferences, update preferences, and per-mode display resolution choices.
- `display.json`: shared between GTK Display tab, Noctalia plugin, and `smartconnect-display` (`mode`, `size`, `displayScale`, `oskHeight`, `output`, `audio`, `followRotation`, `bitrate`, `fps`).
- `webcam.json`: shared between GTK Webcam tab, Noctalia plugin, and `smartconnect-webcam` (`quality`, `output`, `device`).
- `crosscontrol.json`: shared between GTK Display position editor and `smartconnect-crosscontrol` (`edge`, `start`, `end`).

### How programs locate each other

`smartconnectd` and `smartconnect-gui` locate binaries in this strict order:
1. Override environment variable (`SMARTCONNECT_<NAME>_BIN`, such as `SMARTCONNECT_MIRROR_BIN`, `SMARTCONNECT_CROSSCONTROL_BIN`, `SMARTCONNECT_DISPLAY_BIN`, `SMARTCONNECT_WEBCAM_BIN`, `SMARTCONNECT_FILES_BIN`, `SMARTCONNECT_SMARTCONNECTD_BIN`).
2. The directory containing the running executable (this keeps workspace `target/release/` builds and installs self-contained).
3. System `PATH`.

The Noctalia plugin reads its binary settings (`mirrorBinary`, `displayBinary`, `webcamBinary`, `filesBinary`) and otherwise looks up binary names on Noctalia's `PATH`.

## Environment variables

| Variable | Applies to | Purpose |
|---|---|---|
| `RUST_LOG` | `smartconnectd`, `files`, `fex` | Log verbosity filter (`info` default; `debug` or `smartconnect_files=debug`). |
| `WAYLAND_DISPLAY` / `DISPLAY` | `smartconnectd`, `mirror` | Required in daemon env for clipboard sync, helper auto-start, and XWayland keyboard input. |
| `SMARTCONNECT_HELPERS=0` | `smartconnectd` | Disable automatic supervision of `mirror --host`, `crosscontrol`, `display`, and `webcam`. |
| `SMARTCONNECT_APP_ICONS=0` | `smartconnectd` | Disable automatic app-icon fetch on connection. |
| `SMARTCONNECT_CROSS_EDGE` | `smartconnectd` | Override `crosscontrol.json` edge when phone starts Cross Control. |
| `SMARTCONNECT_BACKGROUND_ACTIONS=0` | `smartconnect-mirror` | Open visible windows for notification action buttons instead of running headlessly. |
| `SMARTCONNECT_MIRROR_RESIZE=1` | `smartconnect-mirror` | Enable experimental dynamic window resizing for app streams. |
| `SMARTCONNECT_ICE_ADDRESSES` | `mirror`, `display` | Comma-separated IPs/CIDRs or `all` offered as WebRTC ICE candidates. |
| `MIRROR_DECODER`, `MIRROR_SINK` | `smartconnect-mirror` | Override GStreamer H.264 decoder or video sink. |
| `MIRROR_GL_WAYLAND=1`, `GST_GL_WINDOW` | `smartconnect-mirror` | Control GL window backend (`x11` is forced when `DISPLAY` exists unless `MIRROR_GL_WAYLAND` or `GST_GL_WINDOW` is set). |
| `SMARTCONNECT_DESKTOP` | `smartconnect-display` | Force desktop backend (`gnome`, `kde`, `hyprland`, `sway`, `niri`). |
| `SMARTCONNECT_OSK` | `smartconnect-display` | Custom on-screen keyboard command line (replaces `wvkbd`). |
| `SMARTCONNECT_DISPLAY_PORTRAIT_MAX` | `smartconnect-display` | Max portrait height with `--follow-rotation` (`1920` default, `0` unlimited). |
| `SMARTCONNECT_DISPLAY_AUDIO_SRC` | `smartconnect-display` | Custom GStreamer audio capture pipeline for `--audio`. |
| `SMARTCONNECT_WEBCAM_OUTPUT`, `SMARTCONNECT_WEBCAM_DEVICE` | `smartconnect-webcam` | Defaults for `--output` and `--device`. |
| `SMARTCONNECT_WEBCAM_DECODER`, `SMARTCONNECT_WEBCAM_FORMAT` | `smartconnect-webcam` | Override H.264 decoder or raw output format (`YUY2` default). |
| `SMARTCONNECT_FILES_TRACE=1` | `smartconnect-files` | Hex-dump `serve` NFSv3 RPC frames. |

## Disk paths, sockets, and locks

| Path | Owner & contents |
|---|---|
| `~/.local/share/smartconnect-linux/` | Mode `0700` state: `identity.json`, `cert.pem`, `key.pem`, `paired.json`, `pairing-qr.svg`, `phone-endpoints.json`, `notif-mute.json`, `screencast-token`, `files-identity/`, and optional `sessions/*.jsonl`. |
| `~/.local/state/smartconnect-linux/` | GTK cached offline device info (`last-device.json`, `last-wallpaper.*`). |
| `~/.cache/smartconnect/` | Cached app list (`apps.json`) and GUI-started `mirror-host.log`. |
| `~/.cache/smartconnect-linux/` | App icons (`app-icons/`), About Developer GitHub cache, and downloaded release updates (`updates/`). |
| `$XDG_RUNTIME_DIR/smartconnectd.sock` | Daemon JSON-RPC control socket. |
| `$XDG_RUNTIME_DIR/smartconnect-mirror.sock` | Stream host socket (`smartconnect-mirror.instance` alongside it). |
| `$XDG_RUNTIME_DIR/smartconnect-{crosscontrol,display,webcam}.lock` | `flock` PID lock files ensuring single instances. |
| `$XDG_RUNTIME_DIR/smartconnectd/` | Helper logs (`smartconnect-*.log`), `app-icons.lock`, notification icons, wallpaper, and `reply.qml`. |

## Software updates (`gui/src/updater.rs`)

`smartconnect-gui` checks `https://api.github.com/repos/Lalitmukesh69/smartconnect-Linux/releases/latest` (falling back to the releases list) automatically on startup when enabled in **Preferences -> General**, or on demand via `... -> Check for Updates...`, **Preferences -> Check Now**, or `Ctrl+K`.

How updates are applied depends on how `smartconnect-gui` is installed:

| Installation path | Update action |
|---|---|
| AppImage (`$APPIMAGE`) | Downloads any `.AppImage` release asset into `~/.cache/smartconnect-linux/updates/`, marks it `0o755`, and atomically replaces the running `.AppImage` via POSIX `rename()`. |
| User binary (`~/.local/bin/smartconnect-gui`) or unpacked Sharun bundle (`~/.local/opt/smartconnect-linux/shared/bin/smartconnect-gui`) | Downloads the `smartconnect-gui` release asset and atomically replaces `smartconnect-gui` only. Since Release `v0.2.0` attaches `smartconnect-gui` and `smartconnect-gui.sha256`, update `smartconnectd` and the seven helper binaries by re-running `./packaging/install.sh --enable` or replacing the AppImage/package. |
| Flatpak | Shows instructions to run `flatpak update dev.smartconnect.Linux`. |
| System package (`/usr/bin/smartconnect-gui`) | Shows instructions to update through your distro package manager (such as `makepkg -si` or AUR). |
