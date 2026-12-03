Smart Connect for Linux connects a Motorola phone running the stock Smart Connect app to a Linux desktop over your local Wi-Fi network and Bluetooth LE.

## Phone requirements

You need a Motorola phone with the stock **Smart Connect** app installed (preinstalled on newer Motorola devices or available from Google Play; formerly called **Ready For**). No root access, custom ROM, unlocked bootloader, USB debugging (ADB), or modified Android APK is needed.

Verified hardware in development: Motorola Edge 50 series and Motorola Edge 60 Stylus running Smart Connect `09.0.3+` (`09.0.3.013.0` was analyzed during protocol work). Other Motorola phones with stock Smart Connect or Ready For should work if they share the local companion protocol.

Your phone and PC must sit on the same Wi-Fi network and local subnet so mDNS discovery and direct UDP WebRTC media can reach between them. Mobile data, guest Wi-Fi networks with client isolation, and split VPN tunnels break discovery and media unless configured manually.

## Linux system requirements

### Supported distributions and build toolchain

Source builds require **Rust 1.88 or newer** (the workspace uses Rust edition 2024 and let-chains; `gui/` uses edition 2021) along with **GTK 4.18+** and **libadwaita 1.7+** for `smartconnect-gui`.

Distributions vary mostly by how current their GTK4, libadwaita, and GStreamer packages are:

| Distribution | Support status and notes |
|---|---|
| Arch Linux | Tested primary development target with up-to-date GTK4, libadwaita, and GStreamer, plus a local `PKGBUILD` in `packaging/arch/`. |
| Fedora | Supported through DNF packages and RPM Fusion (needed for VA-API H.264 drivers and `v4l2loopback`); the live GUI was verified on Fedora. |
| Ubuntu and Debian | Needs a release with GTK 4.18 and libadwaita 1.7 (Ubuntu 25.04+ or Debian 13+); older LTS releases should use the AppImage. |
| Any x86_64 distribution | Supported via the `quick-sharun` AppImage (`packaging/appimage/make-appimage.sh`), which bundles GTK4, libadwaita, GStreamer, `wl-clipboard`, `avahi` tools, and `glibc`. |

### Wayland compositors and desktops

A Wayland session managed by `systemd --user` (`graphical-session.target`) is recommended. X11-only sessions lack Wayland capture, `wlr-layer-shell`, and virtual output protocols used by Cross Control and Phone as a display.

| Desktop / compositor | Screen mirror & apps | Cross Control | Phone as second display (Extend) | Clipboard sync | PC lock tile |
|---|---|---|---|---|---|
| **niri** | Works (`xwayland-satellite` needed for keyboard input) | `wlr-layer-shell` + pointer constraints | `vkms` (`Virtual-*`) or HDMI dummy plug, Mutter ScreenCast + `vapostproc`, wlr virtual input | `wl-paste --watch` (data-control) | Noctalia IPC, `swayidle`, or `--lock-command` |
| **GNOME 45+** | Works | `xdg-desktop-portal` `InputCapture` + `libei` (verified on GNOME 51) | Mutter `RecordVirtual` + `DisplayConfig` + `RemoteDesktop` (no extra modules) | Xwayland `XFixes` fallback (`DISPLAY` required) | `loginctl` (requires GDM; SDDM/LightDM lack lock screen) |
| **KDE Plasma 6+** | Works | `wlr-layer-shell` (or `InputCapture` portal on Plasma 6.1+) | `zkde_screencast` virtual output + fake input (requires installed `dev.smartconnect.Display.desktop`) | `wl-paste --watch` (data-control) | `loginctl lock-session` |
| **Hyprland** | Works | `wlr-layer-shell` | `hyprctl output create headless` + `wlr-screencopy` + wlr virtual input | `wl-paste --watch` | `hypridle` (`lock_cmd`) or `--lock-command` |
| **sway** | Works | `wlr-layer-shell` | `swaymsg create_output` + `wlr-screencopy` + wlr virtual input (untested) | `wl-paste --watch` | `swayidle` (`lock` event) or `--lock-command` |
| **Other Wayland** | Works | `wlr-layer-shell` if supported | Duplicate works; Extend requires naming a connected spare output with `--output` | `wl-paste --watch` if data-control exists | `--lock-command` |

Duplicate (Mirror) display falls back to the `xdg-desktop-portal` ScreenCast picker on any Wayland compositor when direct compositor capture is unavailable.

### Core services and libraries

| Component | Required by | Purpose |
|---|---|---|
| `systemd --user` and D-Bus | Daemon & helpers | User service lifecycle and session bus notifications |
| `avahi` (`avahi-daemon`, `avahi-publish`, `avahi-browse`) | `smartconnectd` | `_readyformdns._tcp` advertisement and Wi-Fi reconnect discovery |
| `bluez` (`bluetooth.service`) + powered BLE adapter | `smartconnectd` | Bluetooth LE wake when the phone app is backgrounded |
| `wl-clipboard` (`wl-copy`, `wl-paste`) | `smartconnectd` | Two-way clipboard sync (`DISPLAY` + Xwayland on GNOME) |
| GStreamer 1.22+ (`webrtcbin`, `libnice`, `gst-plugins-base/good/bad`, `vah264dec` or `avdec_h264`, `x264enc`) | `mirror`, `display`, `webcam` | WebRTC H.264 media transport, decoding, and encoding |
| `fuse3` (`fusermount3`) | `smartconnect-files` | User-space FUSE mount at `~/Phone` (no build-time `libfuse` dependency) |
| `quickshell` (`qs`) | `smartconnectd`, Noctalia plugin | Standalone quick-reply popup (`desktop/reply.qml`) and Noctalia Shell integration |
| `NetworkManager` (`nmcli`) | `smartconnectd` | Joining the phone's Wi-Fi hotspot (Hotspot tile) |
| `gio` (GLib) and optional `ffmpeg` | `smartconnect-files serve` | Move deleted shared files to Trash and generate video thumbnails |

### Network ports

| Port & protocol | Direction | Used by | Notes |
|---|---|---|---|
| `TCP 52020` | Inbound | `smartconnectd` | Control TLS WebSocket (`/readyfor/`), mDNS trigger (`/readyfor/mdns`), and PC-to-phone `fex` (`/websocket`, `/download`). Configurable with `--port`. |
| `UDP 5353` | Inbound / outbound | `avahi-daemon` | mDNS discovery on the local subnet. |
| `TCP 2049` | Inbound | `smartconnect-files serve` | Only open while sharing a PC folder to the phone over NFSv3 mutual TLS. Pass `--port` if `nfs-server` uses 2049. |
| Ephemeral UDP ports | Inbound / outbound | WebRTC helpers | Direct peer-to-peer media for mirror, display, and webcam. Outgoing stateful firewall rules normally allow the return path once ICE starts. |

## Feature status and verification matrix

Status keys follow the repository convention:
- `Verified`: tested end to end on a physical Motorola phone.
- `Implemented`: built and unit/mock tested, awaiting verification on a physical phone.
- `Not supported`: protocol analyzed or partially documented, not yet functional.

### Connection and pairing

| Feature | Status | Notes |
|---|---|---|
| QR code pairing | Verified | Scanned from stock Smart Connect app; no root or ADB. |
| Wi-Fi mDNS & Bluetooth LE reconnect | Verified | Dial-back over `/readyfor/mdns` when foregrounded; BLE wake when backgrounded. |
| Automatic background reconnection | Verified | Exponential backoff (`2/5/15/30/60 s`, then `300 s`), presence probes, and suspend/network/BT nudges. |
| Feature tiles on phone | Verified | Advertises App streaming, Cross Control, PC lock, Hotspot, Webcam, Screen share, and Mobile desktop. |
| PC lock tile | Implemented | Locks via Noctalia IPC, `loginctl` (confirmed via `LockedHint`), or `--lock-command`. |
| Hotspot tile | Implemented | Generates `SmartConnect-XXXX` WPA2 credentials and joins via `nmcli`. |

### Notifications, clipboard, and messages

| Feature | Status | Notes |
|---|---|---|
| Phone notifications & inline quick reply | Verified | Syncs to `org.freedesktop.Notifications`; multi-line chats up to 4 messages; `qs` reply window, GTK, Noctalia. |
| Notification action buttons & "Open on phone" | Implemented | Runs action buttons headlessly via background app stream (`SMARTCONNECT_BACKGROUND_ACTIONS=0` disables headless mode). |
| Per-app notification mute | Implemented | Persisted in `~/.local/share/smartconnect-linux/notif-mute.json`. |
| Two-way text clipboard | Verified | Wayland `wl-paste --watch` or GNOME Xwayland `XFixes`; filters sensitive password-manager copies; 100,000-char limit. |
| Two-way image clipboard | Implemented | Code wired in `src/clipboard.rs` and `src/fex_host.rs` (PNG/JPEG/WebP/GIF/BMP up to 10 MB over `fex`); pending physical phone verification. |
| Non-image file & multi-file clipboard | Not supported | Incoming file/folder clips are logged and ignored. |
| SMS & MMS management | Implemented | `sms_threads`, `sms_thread`, `sms_send`, `sms_mark_read`, `sms_state` over control socket (last 10 days, no GUI yet). |

### Mirroring, Cross Control, display, webcam, and files

| Feature | Status | Notes |
|---|---|---|
| Full-screen phone mirroring & mouse input | Verified | WebRTC H.264 (`vah264dec` or `avdec_h264`), pointer/wheel forwarding. |
| Mirror keyboard input & phone shortcuts | Implemented | `Esc`/side-back, `Ctrl+Alt+H/R/B`, US scancodes over XWayland. |
| Individual app streaming & high-res app icons | Verified | Separate window per app; icons pulled via `smartconnect-fex` on connect. |
| Phone-started app streams & dynamic `--resize` | Implemented | Handled by `smartconnect-mirror --host`; window resize opt-in via `SMARTCONNECT_MIRROR_RESIZE=1`. |
| Screen share & Mobile desktop tiles | Implemented | Service 1 views advertised by default; Mobile desktop started from phone, Screen share less tested. |
| Cross Control (edge cursor & keyboard sharing) | Verified | Verified on `wlr-layer-shell` (niri) and GNOME `InputCapture` portal (GNOME 51); visual position editor in GTK Display tab. |
| Phone as second display (Extend & Duplicate) | Verified | Video, 200% scaling, and keyboard button verified; touch gestures, `--follow-rotation`, `--audio`, and phone-started `cmd 50` implemented (`cmd 50` / touch / rotation / audio awaiting live phone test). |
| Phone camera as webcam + camera flip | Verified | 1280x720 @ 30 fps over `v4l2loopback` or PipeWire node (`"Phone Camera (Smart Connect)"`); quality presets, torch, zoom, and GTK/Noctalia UI implemented. |
| Mount phone storage (`~/Phone`) | Verified | Read-only FUSE over File Station NFSv3 mutual TLS; resilient auto-reconnect on drop. |
| Share PC folder to phone (`serve`) | Verified | Read-only export on TCP 2049 with Lenovo category views, image/`ffmpeg` thumbnails, and `gio trash` delete. |
| Write to phone storage & one-shot file push/pull CLI | Not supported | Phone storage mount is read-only; phone cannot upload/modify PC files in `serve`; `smartconnect-fex pull` works only for raw coordinate offers. |
