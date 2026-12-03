## Phone camera as a Linux webcam (`smartconnect-webcam`)

`smartconnect-webcam` turns your Motorola phone's front or rear camera into a `1280x720` 30 fps Linux camera over WebRTC (`service 3`).

### Output backends: `v4l2loopback` vs PipeWire

By default (`--output auto`), `smartconnect-webcam` checks for a `v4l2loopback` virtual video device first and falls back to a PipeWire camera node named `"Phone Camera (Smart Connect)"` (`mode=provide use-bufferpool=false`). It refuses to write to real hardware cameras.

Choose `v4l2loopback` when you need standard `/dev/video*` compatibility across Zoom, Discord, Slack, or unconfigured browsers. Load it with `exclusive_caps=1` (see [Installation guide](Installation-Guide#v4l2loopback-for-virtual-devvideo-webcam)) and start the webcam stream **before** opening your video call app so it discovers the device at startup.

Choose PipeWire on Wayland desktops like `niri` if you prefer not to load extra kernel modules. PipeWire cameras work out of the box in OBS Studio (PipeWire capture source), Firefox (`about:config` -> `media.webrtc.camera.allow-pipewire` set to `true`), and Chromium or Brave (`chrome://flags` -> `#enable-webrtc-pipewire-camera`).

### Starting, switching cameras, and settings

In the GTK app (`Webcam` tab or `Ctrl+6`, or the Continuity row on **Phone**), you can start or stop streaming, run a 10-second **Test pattern**, click **Flip camera**, toggle **Torch**, or adjust **Zoom** while live. The page runs `smartconnect-webcam --check --json` every 5 seconds and surfaces hints if `v4l2loopback` is missing or blocked by Fedora Secure Boot.

From Noctalia, tap the **Phone webcam** tile (which shows a quality chip when idle and **Flip camera** when active) or use IPC (`webcam toggle|start|stop|switch|torch`). From your phone, tapping the **Webcam** tile makes `smartconnectd` spawn `smartconnect-webcam --answer` automatically.

For scripting or diagnostics from a terminal:

```sh
smartconnect-webcam --check              # Inspect backend, devices, Secure Boot, and GStreamer plugins
smartconnect-webcam --test-pattern 10    # Test output without connecting a phone
smartconnect-webcam --start              # Start streaming (default)
smartconnect-webcam --switch-camera      # Also: --torch, --zoom N, --cameras, --stop
```

Both front-ends and the helper share `~/.config/smartconnect-linux/webcam.json`:

```json
{"quality": "high", "output": "auto", "device": null}
```

`quality` sets the phone encoder's bitrate ceiling (`low` 1.5, `medium` 4, `high` 8, `max` 15 Mbit/s). Resolution (`1280x720`) and frame rate (`30 fps`) are fixed by Smart Connect in webcam mode. Switching cameras mid-session keeps the same WebRTC stream running cleanly.

## Notifications and quick reply

`smartconnectd` bridges Android notifications (`service 5` and `service 37`) to your desktop notification daemon over `org.freedesktop.Notifications`, updating them in place (coalesced to at most once per second per key, with identical re-posts dropped) and closing them when cleared on the phone.

Messaging notifications display up to the last 4 messages (prefixed with the sender name in group chats, capped at 600 characters). Chat notifications use the app icon rather than `person_icon` because Android Smart Connect places the phone owner's own avatar inside `person_icon`. Other notifications resolve icons from `~/.cache/smartconnect-linux/app-icons/` (`<iconName>`, then `<pkg>.png`), falling back to desktop theme icons and finally the phone's monochrome `apk_icon`.

Replyable notifications include a **Reply** action (which is also the default click action). Clicking it opens the Quickshell quick-reply popup (`desktop/reply.qml`, requiring `qs` on `PATH`), or you can type a reply directly in the GTK **Notifications** tab or Noctalia panel. To silence a noisy app, mute it from the GTK **Notifications** tab (`...` menu), the Noctalia panel bell icon, or `notif_mute` over `smartconnectd.sock` (stored in `~/.local/share/smartconnect-linux/notif-mute.json`). Muted apps skip desktop popups while staying visible in the GTK and Noctalia lists.

On a LAN connection, Motorola Smart Connect runs notification action buttons (such as *Mark as read*, *Archive*, or *Pause*) by inviting the PC to stream that app (`service 15 cmd 2`) and firing the intent once the app gains focus (`cmd 13`). To keep action buttons from popping up stray app windows, `smartconnectd` sends a local `notification_action` event (`service -1`) to `smartconnect-mirror --host`, which answers the stream headlessly into `fakesink` and closes it 2.5 seconds after `cmd 13` (at most 30 s). Clicking **Open on phone** keeps the window visible; set `SMARTCONNECT_BACKGROUND_ACTIONS=0` if you want action buttons to open visible windows too.

## Two-way clipboard sync (text and images)

Clipboard sync runs on `service 9` whenever `WAYLAND_DISPLAY` is set in `smartconnectd`'s environment. Turn on clipboard sharing inside Smart Connect on your phone as well, since fresh Android installs leave it disabled by default.

On compositors with `zwlr_data_control` (`niri`, `KDE`, `Hyprland`, `sway`), `smartconnectd` watches text with `wl-paste --type text --watch` and images with `wl-paste --watch` plus `wl-paste --list-types`. Because GNOME does not implement `data-control`, `smartconnectd` falls back there to watching X11/Xwayland `CLIPBOARD` selections through `XFixes` (`x11rb`) with `INCR` support, which requires `DISPLAY` and Xwayland.

Plain text up to `100,000` characters syncs in both directions using `wl-copy` with an echo guard so synced text does not bounce back to the phone. Single images up to `10 MB` (`image/png`, `image/jpeg`, `image/webp`, `image/gif`, `image/bmp`) also sync both ways (`src/clipboard.rs` and `src/fex_host.rs`) via `fex` (`service 2`) hosted on `smartconnectd`'s TLS port (`52020`, routes `/websocket` and `/download`) for PC-to-phone and `smartconnect_fex::client::pull` for phone-to-PC. Non-image file clips and multi-file clips are logged and skipped, and any clipboard entry flagged `sensitive` by `wl-paste` or `x-kde-passwordManagerHint` under X11 is never sent to the phone.

## PC lock, Hotspot, and SMS

### PC lock tile (`service 22`)

Tapping **PC lock** on your phone locks the desktop using `--lock-command` if supplied, Noctalia's lock IPC (`qs ipc --pid <pid> call lockScreen lock`) if Noctalia is running, or `loginctl lock-session` on your graphical session. The daemon polls logind `LockedHint` and reports `"locked"` only when confirmed (or immediately upon success for Noctalia and custom commands), raising a desktop notification if locking fails. On GNOME, locking requires GDM because GNOME Shell does not create a lock screen under SDDM or LightDM.

### Hotspot tile (`service 13`)

Tapping **Hotspot** on your phone triggers `smartconnectd` to generate a random `SmartConnect-XXXX` SSID and 16-character WPA2 passphrase (never written to logs), tell the phone to start its SoftAP, and join it via `nmcli` (up to 5 tries). Turning the hotspot off deletes the temporary NetworkManager profile so regular Wi-Fi reconnects. Because switching to the hotspot changes your PC's LAN IP, `smartconnectd` refreshes its advertised invite addresses every 5 seconds unless you pinned them with `--ip`.

### SMS backend (`service 204` and `service 100`)

SMS reading, sending, and mark-as-read are implemented as a control-socket backend (`sms_state`, `sms_threads`, `sms_thread`, `sms_send`, `sms_mark_read`) holding the last 10 days of messages in memory (there is no GTK or Noctalia UI yet). Your phone needs SMS permission granted and Messages for the PC enabled; calling `sms_threads` sends `cmd 18` PC-ready on the first run to ask the phone to enable it.
