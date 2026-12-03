## Frequently asked questions

### Does my Motorola phone need root, an unlocked bootloader, or ADB?

No. Smart Connect for Linux talks directly to the stock Motorola Smart Connect app over Wi-Fi and Bluetooth LE without USB debugging, root, or modified Android packages.

### How does this relate to Motorola Ready For?

Motorola renamed **Ready For** to **Smart Connect**. This project implements that companion protocol natively on Linux, which is why mDNS service names (`_readyformdns._tcp`) and HTTP paths (`/readyfor/`) still carry the older name.

### Why do I need Bluetooth on if pairing and mirroring work over Wi-Fi?

Pairing, mirroring, files, and foreground reconnects all run over Wi-Fi. However, when Smart Connect on Android moves into the background, it shuts down its Wi-Fi discovery server and stops advertising mDNS. Just like Motorola's official Windows app, `smartconnectd` uses a low-energy Bluetooth GATT write (`0x5246` / `0x0722`) to wake a backgrounded phone app so it reconnects over Wi-Fi. If your PC has no Bluetooth or Bluetooth is off, opening Smart Connect on the phone triggers a Wi-Fi reconnect manually.

### Can I pair or connect over a USB cable or mobile data?

Not today. Both devices need to share a local Wi-Fi subnet (`mDNS` + direct TCP/UDP). Connecting via the phone's own Wi-Fi hotspot without a shared router (phone as AP, PC as client) is tracked as an open investigation in `TODO.md`.

### Why does GitHub Releases only contain `smartconnect-gui`?

Release `v0.2.0` attaches the stripped `smartconnect-gui` frontend binary (`5.7 MiB`) and its `.sha256` checksum. Because `smartconnect-gui` depends on `smartconnectd` and the six helper binaries (`mirror`, `crosscontrol`, `display`, `webcam`, `files`, `fex`), first-time users should run `./packaging/install.sh --enable` or build a local AppImage or Flatpak. Prebuilt `.AppImage` and `.flatpak` release assets are planned.

### How do I use my phone as a webcam without `v4l2loopback`?

Without `v4l2loopback` loaded, `smartconnect-webcam` automatically registers a PipeWire camera node named `"Phone Camera (Smart Connect)"`. OBS Studio detects it directly; enable `media.webrtc.camera.allow-pipewire` in Firefox `about:config` or `#enable-webrtc-pipewire-camera` in Chromium/Brave `chrome://flags`. For Electron/legacy V4L2 apps (Zoom, Discord, Slack), install and load `v4l2loopback` with `exclusive_caps=1`.

### Can I copy files back and forth or write to my phone's `/sdcard`?

Not yet. Mounting `/sdcard` at `~/Phone` (`smartconnect-files mount`) is currently read-only. Sharing a PC folder to the phone (`smartconnect-files serve`) lets the phone view, download, and Trash files (unless `--read-only`), but the phone cannot create, rename, or upload files to the PC.

## Known limitations

Tracked in `ISSUE.md` and `TODO.md`:

| Area | Current limitation |
|---|---|
| Connected phones | `paired.json` stores multiple phones and lets you disconnect one to connect another, while simultaneous multi-phone connections are not supported yet. |
| Webcam stream | Smart Connect fixes webcam video at `1280x720` and `30 fps`; quality profiles adjust bitrate (`1.5` to `15 Mbit/s`) only. |
| SMS interface | SMS reading, sending, and mark-as-read work only through `smartconnectd.sock` (`sms_threads`, `sms_thread`, `sms_send`, `sms_mark_read`, `sms_state`) covering the last 10 days in memory, with no GTK or Noctalia UI yet. |
| File clipboard and transfer UI | Two-way image clipboard (`<= 10 MB`) is wired in `src/clipboard.rs` (awaiting physical phone verification), whereas multi-file/non-image clips and drag-and-drop file push (`service 24`) remain unimplemented. |
| Chat avatars | Android Smart Connect places the phone owner's own picture in `person_icon`, so chat notifications display the app icon instead of per-sender avatars. |
| Large phone folders | Every `~/Phone` FUSE call performs a synchronous NFSv3-over-TLS round-trip without client directory or read-ahead caching. |
| Desktop quirks | `niri` Extend display needs `vkms` (or a dummy plug), `xwayland-satellite` for mirror keyboard input, and `gst-plugin-va` for DMA-BUF capture; GNOME PC lock needs GDM; KDE Extend needs installed `dev.smartconnect.Display.desktop` so KWin trusts `smartconnect-display`. |
| In-app updater | Replaces only `smartconnect-gui` for `~/.local/bin` and unpacked Sharun installs; Flatpak and `/usr/bin` packages must be updated with Flatpak or your distro package manager. |

## Planned backlog (`TODO.md`)

Active items tracked for future releases include:
- Multi-device switching or concurrent multi-phone sessions.
- Read caching, attribute caching, and NFS write support (`WRITE`/`CREATE`/`MKDIR`/`REMOVE`/`RENAME`) for `smartconnect-files`, plus daemon-managed auto-mount and PC-folder upload (`CREATEPATH`).
- Two-way audio passthrough (Bluetooth A2DP sink first, then `service 21` WebRTC/SRTP audio and volume/route control).
- Connecting over a phone-hosted Wi-Fi hotspot when no router is present.
- Handing off an already-running app from the phone's Recents list into an app-streaming window, plus end-to-end phone verification of implemented `🟡` paths (background actions, touch/audio/rotation on display, Hotspot, SMS).
