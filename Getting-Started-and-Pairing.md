Once `smartconnectd` is running and port `52020/tcp` plus mDNS (`5353/udp`) are allowed in your firewall, you can pair your Motorola phone using a QR code.

## First-time QR pairing

1. Generate a pairing QR code using whichever interface you prefer:
   - In the GTK app (`smartconnect-gui`), open **Smart Connect** from your application menu and click **Pair new phone...** in the sidebar device switcher, header `...` menu, or Phone overview (or press `Ctrl+Shift+P`, or open `Ctrl+K` and run *Pair a new phone...*). Click **New code** if the current QR expires.
   - In Noctalia Shell, click the QR icon at the top of the Smart Connect panel.
   - From the command line, run `smartconnectd pair` and view the SVG (`xdg-open ~/.local/share/smartconnect-linux/pairing-qr.svg`). If `smartconnectd` is running in a foreground terminal, it prints the QR directly in stdout (`journalctl --user -u smartconnectd -o cat -n 60` prints it under systemd).
2. On your Motorola phone, open **Smart Connect**, tap **+**, choose **Scan QR code**, and scan the code on screen.
3. The phone connects over TLS WebSocket (`wss://<pc-ip>:52020/readyfor/`), verifies the token, exchanges a per-pair AES-256-GCM key (`EXCHANGE_KEY`), and adds your PC under the name set with `--name` (`Linux PC` in the default systemd unit, or your hostname otherwise).

### What to expect during pairing

Invite tokens stay valid for `--token-ttl` seconds (`180 s` CLI default, `600 s` in `smartconnectd.service`). When a token expires, the daemon generates a new QR and overwrites `pairing-qr.svg`.

By default, the QR includes all private IPv4 addresses on your PC while skipping Docker, libvirt, bridge, and VPN interfaces. If the phone tries an unreachable subnet (such as a guest Wi-Fi interface or secondary NIC), start `smartconnectd --ip 192.168.1.20` (repeat `--ip` to advertise multiple addresses).

After a brand-new pair, the phone sometimes displays the new PC entry as offline with a Connect button even though the session is already live. That happens because of the order the phone app writes its local database. About 5 seconds later, `smartconnectd` sends a reconnect invite over Wi-Fi if it has seen the phone's mDNS advert, which flips the tile to connected; otherwise tap **Connect** once on the phone.

If the phone displays *"Unable to pair. Please check that Bluetooth is turned on for both devices"*, the phone actually failed to reach TCP port `52020` over Wi-Fi. QR pairing does not use Bluetooth at all. Check your firewall zone (`--permanent`) and confirm both devices are on the same Wi-Fi subnet.

`paired.json` can store records for multiple phones, and `smartconnectd` can switch between them when one disconnects, though only one phone is connected in a given session.

## Connecting, reconnecting, and Bluetooth LE wake

```mermaid
flowchart LR
  Start["Connect\n(Desktop or auto-reconnect)"] --> Probe{"Phone mDNS endpoint\nknown and reachable?"}
  Probe -- "Yes (app in foreground)" --> Wifi["Push sealed invite over Wi-Fi\n/readyfor/mdns"]
  Probe -- "No / Connection refused" --> Ble["Scan Bluetooth LE (up to 30 s)\nwrite invite to GATT 0x0722"]
  Ble -- Found --> Dial["Phone dials wss://PC:52020/readyfor/"]
  Ble -- Not found --> Err["Keep retrying in background"]
  Wifi --> Dial
```

### How foreground vs background reconnect works

When Smart Connect is open in the foreground on your phone, it advertises `_readyformdns._tcp` and listens on `/readyfor/mdns`. Tapping **Connect** on the phone queries your PC's mDNS advert and asks for an invite; tapping **Connect** on Linux (`smartconnectd connect`, GTK app, or Noctalia) pushes a sealed AES-256-GCM invite straight to the phone over Wi-Fi.

When Smart Connect is closed or in the background on Android, the phone shuts down its Wi-Fi discovery listener and does not reconnect to a Windows-class PC by itself. Just like Motorola's Windows app, `smartconnectd` wakes a backgrounded phone over Bluetooth LE:
1. It first attempts Wi-Fi (`/readyfor/mdns`). Seeing `Connection refused (os error 111)` in the journal is normal and means the phone is on Wi-Fi with the app backgrounded.
2. Unless `--no-ble-wake` was passed, `smartconnectd` uses `bluer` to scan for the phone's `0x5246` service-data beacon (up to 30 s, two rounds if a rotating LE address went stale), connects as a GATT central, and writes the sealed invite to characteristic `0x0722`.
3. The phone wakes up and connects over Wi-Fi in about 5 to 6 seconds.

The daemon never powers your PC's Bluetooth adapter on or off on its own. If Bluetooth is switched off on either device, a backgrounded phone can only reconnect when you open Smart Connect on the phone or toggle Bluetooth on.

### Automatic reconnect and disconnect behavior

- On startup (after an 8-second grace period) and whenever a session drops unexpectedly (including after 70 seconds of silence when the phone leaves Wi-Fi or the PC suspends), `smartconnectd` runs an automatic reconnect loop with backoff (`2`, `5`, `15`, `30`, `60` seconds, then every `300` seconds; capped at `60` seconds for the first 15 attempts while the phone still answers TCP probes on the LAN).
- The loop triggers immediately when the phone's mDNS advert reappears, when a 30-second LAN presence probe sees the phone return to Wi-Fi, when your PC wakes from suspend, when the PC's LAN IP changes, or when you switch Bluetooth on.
- Explicit **Disconnect** (from the phone app, GTK app, Noctalia panel, or `smartconnectd disconnect`) stops automatic reconnects until you tap **Connect** again on either side.

## Daemon lifecycle, tray icon, and autostart

When you launch `smartconnect-gui`:
- If `smartconnectd` is not already answering `$XDG_RUNTIME_DIR/smartconnectd.sock`, the GTK app starts it automatically (preferring `systemctl --user start smartconnectd` if the unit is installed, otherwise spawning `smartconnectd` as a child process).
- Closing the window (`Ctrl+W` or the window close button) minimizes the app to the system tray (`StatusNotifierItem`) by default so connections, clipboard sync, notifications, and mounted phone files keep running. Disable *Keep running in background* in **Preferences** if you want closing the window to quit.
- **Quit** (`Ctrl+Q`, the header `...` menu, or **Quit Smart Connect** in the tray menu) unmounts any FUSE file mount, stops PC folder sharing, and stops the daemon if the GTK app or `systemctl --user` started it. A daemon you launched manually in a terminal is left running.
- Turning on **Start at login** under **Preferences -> General** writes `~/.config/autostart/dev.smartconnect.Linux.desktop` running `smartconnect-gui --background`, starting the app hidden to the tray on login. Running `smartconnect-gui` again later brings the window up.

## Re-pairing or resetting identity

To re-pair after deleting the PC on your phone, generate a fresh QR code and scan it. Because `smartconnectd` sends `EXCHANGE_KEY` automatically after 2 seconds if the phone skips it, the PC entry reappears in Smart Connect.

To forget a single phone on Linux, remove the PC in Smart Connect on your phone, stop `smartconnectd`, and remove that phone's entry from `~/.local/share/smartconnect-linux/paired.json`.

For a full identity reset, stop `smartconnectd`, delete (or move) `identity.json`, `cert.pem`, `key.pem`, and `paired.json` under `~/.local/share/smartconnect-linux/`, restart the daemon, remove the old PC entry on your phone, and pair again. Deleting `cert.pem` and `key.pem` changes your TLS fingerprint and invalidates all existing pairings.
