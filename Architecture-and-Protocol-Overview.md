Smart Connect for Linux separates network protocol handling from media pipelines and desktop UIs. One lightweight Tokio daemon (`smartconnectd`) owns the phone TLS WebSocket and local UNIX control socket, while isolated helper binaries implement WebRTC, Wayland input/display, FUSE storage, and GTK4 rendering.

## Process architecture and helper supervision

```mermaid
flowchart LR
  P["Phone (Smart Connect)"] <-->|"TLS WebSocket TCP 52020"| D["smartconnectd"]
  D --- S[("smartconnectd.sock")]
  D -.->|"supervises / spawns on request"| H["smartconnect-mirror --host\nsmartconnect-crosscontrol\nsmartconnect-display\nsmartconnect-webcam"]
  H --> S
  P <-.->|"WebRTC UDP (video/audio/data)"| H
  F["smartconnect-gui\nNoctalia Plugin\nCLI / Scripts"] --> S
  F --> MS[("smartconnect-mirror.sock")]
  H --- MS
  FS["smartconnect-files"] <-->|"Mutual TLS NFSv3"| P
  FS --> S
```

Keeping media and Wayland clients in separate helper processes ensures a GStreamer pipeline crash or compositor disconnect never drops the phone connection, and keeps `smartconnectd` free of GTK, GStreamer, and Wayland library dependencies.

Helper supervision (`src/helpers.rs`):
- `smartconnect-mirror --host` starts automatically after the first verified phone session and restarts with exponential backoff (`2 s` up to `60 s`) if it exits.
- `smartconnect-crosscontrol --accept`, `smartconnect-display --mode <shareType>`, and `smartconnect-webcam --answer` spawn on demand when the phone taps their tile or sends a start command, provided no instance already holds `$XDG_RUNTIME_DIR/smartconnect-{crosscontrol,display,webcam}.lock` via `flock`.
- Helpers receive `PR_SET_PDEATHSIG=SIGTERM` so they exit cleanly if `smartconnectd` terminates, and get 2 seconds on normal shutdown to notify the phone.
- Setting `SMARTCONNECT_HELPERS=0` disables automatic supervision. Graphical helpers also skip starting when neither `WAYLAND_DISPLAY` nor `DISPLAY` is set (`smartconnect-webcam` starts regardless).

## Internal daemon relay model

Inside `smartconnectd` (`src/server.rs`), `Daemon` holds shared identity, pairing state, `StatusHub`, and four broadcast channels (`from_phone` capacity 256, `to_phone` capacity 32, `StatusHub` updates capacity 32, and `LocalClipboard` changes capacity 16).

Every incoming WebSocket text frame is:
1. Written to the optional redacted JSONL session log (`--session-log`).
2. Broadcast as `(service_id, data)` on `from_phone` so any `watch` client receives it.
3. Folded into `StatusHub` (battery, signal, wallpaper, unread count, recent notifications).
4. Handled inline if it belongs to service `0` (manager/handshake/disconnect), `5`/`37` (notifications), `9` (clipboard), or `2`/`17` (`fex` clipboard images and app icon fetch).

Any helper or script can implement an entire phone service without modifying `smartconnectd` by opening one `watch` connection and one `send` connection to `$XDG_RUNTIME_DIR/smartconnectd.sock`. `smartconnectd` wraps outgoing `send` payloads in the phone's `WsMsg` envelope (`deviceId`, `serviceId`, `srcServiceId`, incrementing `msgId`) and transmits them over TLS.

## Session and reconnect state machines

```mermaid
stateDiagram-v2
    [*] --> Waiting
    Waiting --> Reconnecting: 8 s after start (if paired)
    Waiting --> Connected: Phone dials in (QR / Connect button)
    Reconnecting --> Connected: Phone connects after invite
    Reconnecting --> Reconnecting: Backoff 2/5/15/30/60 s, then 300 s (60 s cap on LAN)
    Reconnecting --> Reconnecting: Nudge (mDNS advert, TCP probe, wake, IP change, BT on)
    Connected --> Reconnecting: Drop or 70 s silence
    Connected --> UserDisconnected: Disconnect from phone or desktop
    UserDisconnected --> Reconnecting: Desktop Connect failed
    UserDisconnected --> Connected: Phone connects or desktop Connect succeeds
```

Session timeouts in `src/server.rs`: TLS handshake `15 s`, first WebSocket frame `40 s`, WebSocket ping every `20 s`, dead-link silence cutoff `70 s` (`PEER_SILENCE_LIMIT`). Discovery frames sent to `/readyfor/mdns` or BLE GATT characteristic `0x0722` follow the binary layout `[16 B sender nonceId][1 B type=1][12 B IV][AES-256-GCM ciphertext + 16 B tag]` with AAD over the first 17 bytes.

## Control socket API (`$XDG_RUNTIME_DIR/smartconnectd.sock`)

Every request is a single UTF-8 line ending in `\n`, and every reply is a single JSON line (`src/control.rs`). Streaming commands (`subscribe` and `watch`) take over the socket connection; open a second socket connection to send commands concurrently.

### Plain-word commands

- `status`: returns the current status JSON object (`connected`, `paired`, `name`, `model`, `battery`, `charging`, `wifi`, `wifiSignal`, `cellSignal`, `bluetooth`, `unread`, `wallpaper`, `pairingQr`, `pcAddress`, `phoneAddress`, `notifications[]`).
- `subscribe`: returns the current status snapshot, then streams a full status JSON object on every state change.
- `connect`: attempts Wi-Fi `/readyfor/mdns` dial-back, then up to two 30 s BLE scans (`0x5246`/`0x0722`). Allow up to 90 s for the reply (`{"ok":bool,"message":...}`).
- `disconnect`: closes the session and pauses auto-reconnect (`{"ok":bool,"message":...}`).
- `pair`: generates a fresh invite token, writes `pairing-qr.svg`, prints the terminal QR, and returns `{"ok":true,"message":...,"qr":"<path>"}`.

### JSON commands

- `{"cmd":"watch","services":[15,16]}`: returns `{"ok":true,"message":"watching"}` then streams `{"service":N,"data":<payload>}` for matching services (empty list streams all positive phone service IDs; list `-1` explicitly to receive daemon-local events such as `notification_action`). Note that `watch` streams are unredacted.
- `{"cmd":"send","service":N,"data":{...}}`: forwards `data` on service `N`. Special case: `service: 25` containing a `cap` object merges overrides into the daemon's tile map instead of sending partial maps (preventing tiles from disappearing).
- `{"cmd":"reply","key":"<notif-key>","text":"..."}`: sends an inline reply to a replyable notification.
- `{"cmd":"notif_mute"}` or `{"cmd":"notif_mute","pkg":"com.example.app","mute":true|false}`: lists or updates muted app packages in `notif-mute.json`.
- SMS commands (`service 204`): `{"cmd":"sms_state"}`, `{"cmd":"sms_threads"}`, `{"cmd":"sms_thread","thread":"..."}`, `{"cmd":"sms_send","number":"+15555550123","text":"..."}`, `{"cmd":"sms_mark_read","id":1201}`.

Example using `socat` or Python:

```sh
echo status | socat - UNIX-CONNECT:"$XDG_RUNTIME_DIR/smartconnectd.sock"
echo '{"cmd":"watch","services":[25]}' | socat -t 86400 - UNIX-CONNECT:"$XDG_RUNTIME_DIR/smartconnectd.sock"
```

The stream host (`smartconnect-mirror --host`) exposes a second JSON-line socket at `$XDG_RUNTIME_DIR/smartconnect-mirror.sock` supporting `app`, `mirror`, `desktop`, `sessions`, `close`, and `apps` (see [docs/control-socket-api.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/control-socket-api.md#the-stream-host-socket)).

## Wire protocol services

Smart Connect for Linux masquerades as Motorola's Windows companion (`os: 6`, `type: 4`, `scType: 2`, `verCode: 903013000`, `verName: "09.0.3.013.000"`). Full packet tables, field types, and `OBSERVED`/`INFERRED` tags live in the repository under [`docs/protocol/`](https://github.com/Lalitmukesh69/smartconnect-Linux/tree/main/docs/protocol):

| Service ID | Role | Protocol spec in repo |
|---|---|---|
| `0` | Connection manager, hello, verify, `EXCHANGE_KEY`, disconnect (`cmd 6`) | [pairing-and-discovery.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/pairing-and-discovery.md) |
| `1` | Screen share & Mobile desktop session control | [mirroring.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/mirroring.md) |
| `2` | `fex` file exchange (used for app icons and clipboard images) | [file-exchange.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/file-exchange.md) |
| `3` | Phone camera as webcam (WebRTC + camera controls) | [webcam.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/webcam.md) |
| `5`, `37` | Phone notifications (show-list apps and removals) | [notifications.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/notifications.md) |
| `9` | Clipboard sync (`NEGO`, `CONFIRM`, `UPDATE_NOTIFY`, `PULL`) | [clipboard.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/clipboard.md) |
| `13` | Phone hotspot tethering (`nmcli`) | [hotspot.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/hotspot.md) |
| `15` | Mirror & app streaming WebRTC signalling + window resize | [app-streaming.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/app-streaming.md) |
| `16` | Remote pointer, wheel, touch, and scancode input | [mirroring.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/mirroring.md#service-16-input) |
| `17` | Launchable app list & icon transfer advert | [app-streaming.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/app-streaming.md#service-17-app-list) |
| `22` | PC lock state and lock request | [pc-lock.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/pc-lock.md) |
| `25` | Device status telemetry and feature-tile `cap` map | [device-status-and-tiles.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/device-status-and-tiles.md) |
| `26` | Cross Control session negotiation and pointer visibility | [cross-control.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/cross-control.md) |
| `100`, `204` | Messages availability (`cmd 1018`) and SMS/MMS backend | [sms.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/sms.md) |
| `168` | File Station NFSv3 mutual-TLS handshake (`cmd=1001`) | [file-exchange.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/file-exchange.md) |
| `202` | Phone as external display (`R4SS` WebRTC sender + touch data channel) | [phone-as-display.md](https://github.com/Lalitmukesh69/smartconnect-Linux/blob/main/docs/protocol/phone-as-display.md) |
