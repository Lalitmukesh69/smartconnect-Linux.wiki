Smart Connect for Linux is built for a single-user Linux desktop on a home or office LAN connecting to a Motorola phone owned by the same person. Because it communicates with Motorola's unmodified Android app, it conforms to the security primitives the phone enforces.

## Network exposure and transport security

| Surface | Protection |
|---|---|
| Inbound `TCP 52020` (`--port`), all interfaces | TLS 1.2/1.3 (`rustls`) WebSocket for control (`/readyfor/`), discovery (`/readyfor/mdns`), and PC-to-phone `fex` (`/websocket`, `/download`). New connections require either a live pairing token or a known paired `realDeviceId`. |
| mDNS advert (`_readyformdns._tcp`) | Broadcasts salted device `nonceId`, PC `--name`, and hex SHA-256 certificate fingerprint on the LAN so paired phones can find the PC. |
| Wi-Fi reconnect & Bluetooth LE wake | Sealed using AES-256-GCM with the 32-byte per-pair key exchanged during pairing, a random 96-bit IV per frame, and sender `nonceId` + frame type as AAD. |
| App icons & phone-to-PC clipboard images (`fex`) | Outbound TLS 1.3 pinned to the SHA-256 certificate fingerprint from the authenticated session message. Icon writes are size-capped, PNG-validated, and restricted to plain file names inside `~/.cache/smartconnect-linux/app-icons/`. |
| Phone storage mount (`smartconnect-files mount`) | Mutual TLS over TCP to the phone's File Station ports (`cmd=1001`). The phone's X.509 v1 certificate fails `webpki` chain checks, so `files/src/tls.rs` verifies the SHA-256 pin and handshake signature directly against the pinned public key. |
| PC folder share (`smartconnect-files serve`) | Mutual TLS on `TCP 2049` (or `--port`). Only client certificates matching the connected phone's SHA-256 fingerprint (or the last 4 remembered in `files-identity/phone-fps`) pass the TLS handshake. Standard NFS writes are disabled; only Lenovo batch-delete to Trash is permitted (unless `--read-only` is set). |
| Media streams (`mirror`, `display`, `webcam`) | WebRTC DTLS-SRTP over UDP, negotiated inside the TLS control channel. ICE offers only `pcAddress` (or non-virtual private LAN interfaces) unless overridden. |

## Pairing keys and certificates

On first launch, `smartconnectd` creates a self-signed RSA-2048 certificate (`cert.pem` and `key.pem`, valid 2025 to 2045), and the phone pins the SHA-256 fingerprint of its DER bytes from the QR code.

Each pairing QR holds a 32-byte random token, your LAN IPs, port `52020`, and the certificate fingerprint. That token remains valid for `--token-ttl` seconds (`180 s` CLI default, `600 s` systemd unit) because the phone can make more than one connection during setup. Anyone who sees your screen or reads `pairing-qr.svg` and can reach TCP `52020` before expiry can pair; generating a new QR revokes the previous token. Upon pairing, `smartconnectd` generates a random 256-bit key and saves it next to the phone's key in `paired.json` (mode `0600`).

## What a paired phone can do

A paired phone has the same capabilities Motorola's Windows companion grants:
- Read and write your clipboard (excluding sensitive password-manager copies and non-image files).
- Push notifications and receive inline replies.
- Lock your desktop session (cannot unlock it).
- Ask your PC to join a PC-generated Wi-Fi hotspot (`nmcli`).
- Open app-streaming / mirror windows, stream its camera as a webcam, or initiate a Cross Control session (mouse/keyboard only transfer when you move the cursor across the shared edge, at which point keystrokes including passwords go to the phone).
- Browse non-hidden files under your shared directory (default `$HOME`) and Trash them while `smartconnect-files serve` is running. Hidden dotfiles (`~/.ssh`, `~/.config`, etc.) remain blocked unless `--include-hidden` is explicitly enabled.
- Start a `smartconnect-display` session (`service 202 cmd 50`) viewing your desktop and sending virtual touch/key events, unless `SMARTCONNECT_HELPERS=0` is set.

## Local exposure and files on disk

`smartconnectd.sock` and `smartconnect-mirror.sock` sit in `$XDG_RUNTIME_DIR` (user-private mode `0700`) and do not enforce per-client authentication beyond Unix filesystem permissions. Any process running under your Linux user account can query status, read notifications/SMS, send replies or SMS, or start streams.

`smartconnectd` creates `~/.local/share/smartconnect-linux/` with mode `0700` and enforces `0600` on sensitive files:

| File | Mode | Sensitivity |
|---|---|---|
| `key.pem` | `0600` | **Secret**: impersonates your PC identity if leaked with network access. |
| `paired.json` | `0600` | **Secret**: per-pair AES-256-GCM keys and paired phone IDs. |
| `pairing-qr.svg` | `0600` | **Sensitive while token is live**: allows pairing until TTL expires. |
| `identity.json`, `phone-endpoints.json` | `0600` | PC IDs/name and last phone LAN IP/port. |
| `files-identity/key.der`, `phone-fps` | `0600` (dir `0700`) | **Secret**: File Station mTLS private key and trusted phone certificate fingerprints. |
| `sessions/*.jsonl` | `0600` | **Personal**: created only with `--session-log`. Redacts `key`, `token`, `pwd`, `password`, `passwd`, `secret`, `psk`, notification bodies/images, SMS payloads, clipboard content, and wallpapers; still retains `realDeviceId`, hotspot SSID, app list, WebRTC SDPs, and input events. |

Regular `journalctl --user -u smartconnectd` output at `RUST_LOG=info` or `debug` logs frame summaries (service, command, byte size) and clipboard character counts without message text or hotspot passphrases.

## Known security gaps

1. Reconnects accept `realDeviceId` alone. While the phone never broadcasts `realDeviceId` in plaintext (adverts send salted hashes), anyone who learns a paired phone's `realDeviceId` could impersonate it on port `52020`, so keep port `52020` restricted to a trusted LAN zone and delete lost devices from `paired.json`.
2. `smartconnectd` binds `0.0.0.0:52020` (and `smartconnect-files serve` binds `0.0.0.0:2049`), relying on host firewall zones to limit which networks can connect.
3. The local sockets (`smartconnectd.sock` and `smartconnect-mirror.sock`) use `$XDG_RUNTIME_DIR` ownership rather than per-client credentials.
4. Crashing while tethered to a phone hotspot leaves the `SmartConnect-XXXX` NetworkManager profile behind until removed with `nmcli`.
5. Paired phones can launch `smartconnect-display` sessions while the daemon runs unless `SMARTCONNECT_HELPERS=0` is set.

## Hardening checklist

- Restrict inbound `52020/tcp`, `5353/udp`, and `2049/tcp` to your trusted home/office firewall zone and stop `smartconnectd` on untrusted public Wi-Fi.
- Keep `--no-ble` enabled (the systemd default) so the experimental BLE peripheral stays off.
- Leave `--session-log` disabled except while debugging, and delete old session logs afterwards (`find ~/.local/share/smartconnect-linux/sessions -name '*.jsonl' -mtime +7 -delete`).
- Never turn on *Include hidden files* (`--include-hidden`) when sharing your home directory with `smartconnect-files serve`.
- If a phone is lost, remove the PC in Smart Connect if possible, stop `smartconnectd`, delete the device entry from `paired.json`, and restart. If `key.pem` or `paired.json` is leaked, regenerate your PC identity.

## Reporting a vulnerability

Please report security issues privately through GitHub's **Security -> Report a vulnerability** workflow on `Lalitmukesh69/smartconnect-Linux` rather than opening a public issue. Include the version (`smartconnectd --version`), distribution/network details, reproduction steps, and redacted logs.
