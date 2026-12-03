Start with these three commands whenever something stops working:

```sh
systemctl --user status smartconnectd
journalctl --user -u smartconnectd -n 200
smartconnectd status
```

## Daemon startup and systemd environment

| Symptom or message | Cause and fix |
|---|---|
| `Address already in use` | A second `smartconnectd` already holds port `52020`. Stop the user service (`systemctl --user stop smartconnectd`) before running `smartconnectd` by hand, or stop the manual process. |
| `no LAN IPv4 address found; pass --ip` | No private IPv4 address was detected on a physical interface. Connect to Wi-Fi/LAN or pass `--ip <address>`. |
| `mdns: not advertising ...` or `starting avahi-browse` | `avahi` is missing or `avahi-daemon` is stopped. Run `sudo systemctl enable --now avahi-daemon`. |
| `notifications: no desktop notification server` | No FreeDesktop notification daemon owns `org.freedesktop.Notifications` on your session bus. Start mako, dunst, swaync, or your desktop shell's notification service. |
| `clipboard: no Wayland session` | `WAYLAND_DISPLAY` is missing from the systemd user manager environment. Import both variables and restart. |
| `helpers: no graphical session` | Neither `WAYLAND_DISPLAY` nor `DISPLAY` is set in the service environment, so the stream host, Cross Control, and phone display will not start. |
| Service never starts at login | Your compositor does not reach `graphical-session.target` (`systemctl --user is-active graphical-session.target`). Launch `smartconnectd` from your compositor's autostart config. |

Import graphical variables into systemd and restart:

```sh
systemctl --user import-environment WAYLAND_DISPLAY DISPLAY
systemctl --user restart smartconnectd
```

## QR pairing and initial device status

| Symptom | Cause and fix |
|---|---|
| QR code expired (`no valid invite token and not a known device; dropping`) | Invite tokens expire after `--token-ttl` seconds (`180 s` CLI default, `600 s` in systemd). Generate a new code (`smartconnectd pair`, **Pair new phone...**, or the Noctalia QR button). |
| Phone shows *"Unable to pair. Please check that Bluetooth is turned on for both devices"* | The phone app's catch-all message when it cannot reach TCP port `52020`. Pairing does not use Bluetooth. Verify both devices share the same Wi-Fi subnet, check `firewall-cmd --get-active-zones` so rules target your Wi-Fi interface's zone, and reload `--permanent` rules. |
| Wrong IP address in QR | When VPNs, VMs, or extra NICs confuse auto-detection, pass `smartconnectd --ip 192.168.1.20`. |
| New PC shows "offline" right after pairing | Normal phone-app database ordering on a first pair. Wait 5 seconds for `smartconnectd`'s Wi-Fi refresh, or tap **Connect** once on the phone. |
| PC never appears in Smart Connect's list | Check `journalctl --user -u smartconnectd` for `key exchange: sending our key`. If an older build left a broken record on the phone, [reset your PC identity](#resetting-state-and-pairings). |

## Connection drops and Bluetooth LE wake

| Symptom | Explanation and fix |
|---|---|
| Wi-Fi reconnect fails | Verify `avahi-daemon` is running and UDP port `5353` (mDNS) is open inbound in your Wi-Fi firewall zone. |
| `connect: Wi-Fi dial failed (Connection refused (os error 111)); trying Bluetooth` | Normal whenever Smart Connect sits in the background on Android and closes `/readyfor/mdns`. The daemon immediately switches to Bluetooth LE wake. |
| Disconnect after 70 seconds | `smartconnectd` pings the phone every 20 seconds and drops the session after 70 seconds of silence (for example when the phone leaves Wi-Fi or the PC suspends) so auto-reconnect can run. |
| PC IP changed on a new network or Hotspot | `smartconnectd` updates its advertised LAN addresses every 5 seconds unless pinned with `--ip`. |

| `smartconnectd connect` message | Fix |
|---|---|
| `Bluetooth is off on this computer` | `smartconnectd` never powers Bluetooth on automatically. Run `bluetoothctl power on`. |
| `opening BlueZ session (is bluetoothd running?)` | Run `sudo systemctl enable --now bluetooth`. |
| `no Bluetooth adapter` | No BLE adapter is visible to BlueZ. Open Smart Connect on the phone to reconnect over Wi-Fi. |
| `phone not found over Bluetooth` | Ensure Bluetooth is on on the phone and keep it near the PC; the phone's background BLE beacon is low power (around `-7 dBm`). If Smart Connect was force-stopped on Android, open it once. |
| `couldn't connect to the phone over Bluetooth` | The phone's rotating LE address went stale or timed out across two scan rounds. Toggle Bluetooth on the phone if it persists. |
| `Bluetooth wake is off (--no-ble-wake)` | Restart `smartconnectd` without `--no-ble-wake`, or open Smart Connect on the phone. |

## Feature tiles missing or unresponsive

- If tiles are missing, update `smartconnectd` and reconnect so the phone receives the latest `serviceVersions` and service 25 `cap` map.
- If **App streaming** or **Cross Control** does nothing, verify `WAYLAND_DISPLAY` or `DISPLAY` is set in `smartconnectd`, `SMARTCONNECT_HELPERS` is not `0`, and check `$XDG_RUNTIME_DIR/smartconnectd/smartconnect-mirror.log` or `smartconnect-crosscontrol.log`.
- If **Webcam** displays *"install the PC camera driver"* on the phone, `smartconnectd` could not find or launch `smartconnect-webcam`. Install all binaries in the same directory and check `$XDG_RUNTIME_DIR/smartconnectd/smartconnect-webcam.log`.
- If starting the PC screen from the phone returns immediately without connecting, inspect `$XDG_RUNTIME_DIR/smartconnectd/smartconnect-display.log`.

## Clipboard and notifications

| Symptom | Cause and fix |
|---|---|
| Clipboard does not sync | Confirm `WAYLAND_DISPLAY` is in systemd (`systemctl --user show-environment \| grep WAYLAND`). On `niri`, `KDE`, `Hyprland`, and `sway`, `wl-paste --watch echo changed` should print `changed` when copying. On GNOME (no data-control protocol), verify `DISPLAY` is set and Xwayland is active (`following the clipboard through Xwayland` appears in the journal). Sensitive password-manager copies and non-image files are skipped by design. |
| Reply window does not open | Install Quickshell (`qs` on `PATH`), or reply from the GTK **Notifications** tab or Noctalia panel. |
| Notification action buttons do nothing | Verify `smartconnect-mirror --sessions` responds and inspect `$XDG_RUNTIME_DIR/smartconnectd/smartconnect-mirror.log` for `notification click for <package>`. If action buttons open a visible window instead of running headlessly, either `SMARTCONNECT_BACKGROUND_ACTIONS=0` is set or the phone's invite arrived more than 6 seconds after clicking. |

## Mirroring and app streaming

| Symptom | Cause and fix |
|---|---|
| Window never appears and nothing logs for ~15 s | The phone could not reach the offered WebRTC IP address (`pcAddress` in `smartconnectd status`). Set `SMARTCONNECT_ICE_ADDRESSES` in the daemon environment on systems with VPNs or multiple NICs and restart `smartconnectd`. |
| `could not attach the decoder` or black video | Verify `gst-inspect-1.0 --exists vah264dec` and `avdec_h264`. Bypass a broken VA-API driver with `MIRROR_DECODER=avdec_h264`. |
| Mouse works, keyboard does not | The video window opened on native Wayland GL rather than XWayland. Ensure `DISPLAY` is set (install `xwayland-satellite` on `niri`) and unset `MIRROR_GL_WAYLAND`. |
| Window closes with `ICE down > 5 s` | Network dropped or Wi-Fi roamed. Start mirroring again. |
| App window flickers or restarts when resized | Unset `SMARTCONNECT_MIRROR_RESIZE` (or drop `--resize`). |
| Apps tab shows initials instead of icons | Inspect `journalctl --user -u smartconnectd` for `app icons:` errors, or run `smartconnect-fex fetch-app-icons`. Secondary Android user profiles omit the service 17 app list. |

## Cross Control

| Symptom | Fix |
|---|---|
| `compositor lacks wlr-layer-shell` | Do not force `--backend layer-shell` on GNOME; use `--backend auto`. |
| `no InputCapture portal` | Check `busctl --user get-property org.freedesktop.portal.Desktop /org/freedesktop/portal/desktop org.freedesktop.portal.InputCapture version`. Needs GNOME 45+ or KDE Plasma 6.1+. |
| `InputCapture.CreateSession` or `disabled input capture` | Re-run Cross Control and allow the desktop's input-capture prompt. |
| `the desktop accepted no pointer barrier on the ... edge` | That edge sits between two monitors on GNOME. Pick an outer edge with `--edge`. |
| `another smartconnect-crosscontrol is running` | Stop the stuck client with `pkill -INT -f smartconnect-crosscontrol`. |
| Pointer stuck on phone | Press `Ctrl+Alt+Esc`, or kill the client (`Ctrl+C` / `pkill`). |

## Phone files (`~/Phone`) and PC folder sharing (`serve`)

| Symptom | Cause and fix |
|---|---|
| `Transport endpoint is not connected` on `~/Phone` | Stale FUSE mount left by a killed helper. Clear with `fusermount3 -uz ~/Phone` (the helper, GTK app, and Noctalia panel also probe with `statfs` and clean stale mounts automatically). |
| `Input/output error` on `~/Phone` | Temporary while the phone is off Wi-Fi or `smartconnectd` restarts. `smartconnect-files mount` recovers automatically once reconnected (up to 10 minutes offline). |
| `Device or resource busy` on unmount | A terminal or file manager still has `~/Phone` open. Run `fusermount3 -uz ~/Phone` for a lazy unmount. |
| PC share (`serve`) never connects on the phone | Open TCP `2049` (or your `--port`) in the active Wi-Fi firewall zone (`sudo firewall-cmd --permanent --zone=home --add-port=2049/tcp && sudo firewall-cmd --reload`). Confirm listener with `ss -ltn 'sport = :2049'`. |
| Missing hidden files, missing video thumbnails, or delete does nothing in `serve` | Enable *Include hidden files* (`--include-hidden`) if needed, install `ffmpeg` for video thumbnails, and make sure `gio` is installed and `--read-only` is off for Trash deletes. |

## PC lock, Hotspot, display, and webcam

| Symptom | Cause and fix |
|---|---|
| PC lock shows *"Couldn't lock this PC"* | On GNOME, log in through **GDM** (GNOME Shell has no lock screen under SDDM or LightDM). On other compositors, configure `swayidle` or `hypridle` to handle logind's lock signal, or pass `smartconnectd --lock-command 'swaylock -f'`. Noctalia and `--lock-command` lockers do not toggle logind `LockedHint`, so the phone tile stays "locked" until reconnect. |
| Phone as display stuck on *"Connecting to device..."* | Check `$XDG_RUNTIME_DIR/smartconnect-display.log` (or `smartconnectd/smartconnect-display.log`) and set `SMARTCONNECT_ICE_ADDRESSES`. |
| Leftover virtual monitor after crash | Clean up manually: `niri msg output Virtual-1 off`, `hyprctl output remove SMARTCONNECT-1`, or `swaymsg output HEADLESS-N unplug`. |
| `no more input formats` / `not-negotiated` on niri display | Install `gst-plugin-va` (`vapostproc`) and a VA-API driver for DMA-BUF ScreenCast frames. |
| KDE *"KWin did not offer zkde_screencast_unstable_v1"* | Install `dev.smartconnect.Display.desktop` via `install.sh` (runs `kbuildsycoca6`), log out and back in, and run the installed binary path. |
| Phone display portal picker keeps reappearing | Delete `~/.local/share/smartconnect-linux/screencast-token` and pick the screen once. |
| Webcam missing in apps | Start `smartconnect-webcam` before launching Zoom, Meet, or browsers (`exclusive_caps=1` hides idle devices). On Fedora with Secure Boot (`mokutil --sb-state`), enroll the akmods MOK key (`sudo kmodgenca -a && sudo mokutil --import /etc/pki/akmods/certs/public_key.der`, reboot, enroll) before loading `v4l2loopback`. |
| Noctalia stuck on `smartconnectd is not running` or Quickshell Qt mismatch | Restart Noctalia Shell after plugin updates; rebuild `quickshell` / `noctalia-qs` after major Qt upgrades. |

If `smartconnectd` crashes while tethered to a phone hotspot, remove the leftover `SmartConnect-XXXX` NetworkManager profile and reconnect to your normal network:

```sh
nmcli connection show | grep SmartConnect-
nmcli connection delete id SmartConnect-XXXX
nmcli connection up id "<your usual network>"
```

## Where logs live and phone debugging

| Component | Log location |
|---|---|
| `smartconnectd` | `journalctl --user -u smartconnectd -f` (set `RUST_LOG=debug` for verbose logs) |
| Daemon-started helpers | `$XDG_RUNTIME_DIR/smartconnectd/smartconnect-{mirror,crosscontrol,display,webcam}.log` |
| GUI-started helpers | `~/.cache/smartconnect/mirror-host.log`, `$XDG_RUNTIME_DIR/smartconnect-{display,webcam,files,files-share}.log` |
| Display WebRTC SDP debug | `$XDG_RUNTIME_DIR/smartconnect-display.offer.sdp` and `smartconnect-display.answer.sdp` |
| Protocol frame log (`--session-log`) | `~/.local/share/smartconnect-linux/sessions/<unix-ms>-<phone-ip>.jsonl` (mode `0600`) |

Inspect session JSONL logs with `jq`:

```sh
f=$(ls -t ~/.local/share/smartconnect-linux/sessions/*.jsonl | head -1)
jq -c 'select(.frame | type == "object") | [.ts_ms, .dir, .frame.serviceId, (.frame.data.cmd // .frame.data.msgId)]' "$f" | head -50
```

To inspect phone-side Smart Connect decisions over USB debugging:

```sh
adb shell setprop log.tag.MotoDesktopLog DEBUG
adb shell am force-stop com.motorola.mobiledesktop
adb logcat -c
adb logcat -v time > phone.log
```

Always redact IP/MAC addresses, IDs, tokens, contact names, and message text before pasting logs into issues.

## Resetting state and pairings

To start with a completely fresh identity without losing preferences:

```sh
systemctl --user stop smartconnectd
cd ~/.local/share/smartconnect-linux
mkdir old-identity-$(date +%Y%m%d-%H%M%S)
mv identity.json cert.pem key.pem paired.json old-identity-*/
systemctl --user start smartconnectd
```

Remove the old PC entry in Smart Connect on your phone, then pair again. To remove everything, run `./packaging/uninstall.sh --purge`.
