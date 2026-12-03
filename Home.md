# Smart Connect for Linux

Smart Connect for Linux is an unofficial open-source Linux companion for Motorola's stock **Smart Connect** Android app (formerly **Ready For**). It speaks Motorola's local Wi-Fi and Bluetooth LE protocol directly, so your phone sees your Linux desktop the same way it sees Motorola's official Windows app. Nothing needs to be installed on the phone, and you do not need root access, an unlocked bootloader, or USB debugging (ADB).

The project is written in Rust (`0.2.0`, GPL-3.0-or-later) as an eight-binary workspace with a GTK4/libadwaita desktop app, a background daemon (`smartconnectd`), specialized media/input helpers, and an optional Noctalia Shell plugin.

## What you can do with it

- Mirror your entire phone screen or stream individual Android apps into standalone Linux desktop windows over WebRTC H.264, with mouse and keyboard input.
- Extend or duplicate your Linux desktop onto your phone or tablet on GNOME, KDE Plasma, Hyprland, sway, or niri, with touch input and an on-screen keyboard.
- Push your PC cursor past a screen edge with Cross Control to move the pointer and type directly on your phone.
- Expose your phone's front or rear camera (1280x720 at 30 fps) as a Linux webcam via `v4l2loopback` (`/dev/video*`) or a native PipeWire camera node, with live camera switching, torch toggle, and zoom.
- Mount `/sdcard` read-only into your Linux file manager at `~/Phone` over FUSE (`smartconnect-files`), and share a local PC directory back to your phone's Files tab.
- Receive phone notifications on your desktop with quick replies, action buttons, and per-app mute, and sync clipboard text and images (up to 10 MB) in both directions while skipping password-manager entries.
- Lock your PC or connect to a phone-hosted hotspot from the Smart Connect device tiles on your phone, or inspect and send SMS over the local control socket.

## Quick start

1. Check [System requirements and compatibility](System-Requirements-and-Compatibility) to confirm your distribution, Wayland compositor, and optional kernel modules.
2. Follow the [Installation guide](Installation-Guide) to install dependencies, enable `avahi-daemon` and `bluetooth`, run `./packaging/install.sh --enable`, and open firewall ports `52020/tcp` and `5353/udp` (mDNS).
3. Launch **Smart Connect** (`smartconnect-gui`), click **Pair new phone...**, and scan the QR code from the stock Smart Connect app on your Motorola phone (`+` then **Scan QR code**). See [Getting started and pairing](Getting-Started-and-Pairing) if the scan times out or shows a Bluetooth prompt.

## How the pieces fit together

```mermaid
flowchart LR
  Phone["Motorola Phone\n(Stock Smart Connect)"] <-->|"TLS WebSocket (TCP 52020)\n& fex /websocket,/download"| Daemon["smartconnectd"]
  Daemon --- Sock[("$XDG_RUNTIME_DIR/smartconnectd.sock")]
  Daemon -.->|"Supervises & spawns"| Helpers["smartconnect-mirror\nsmartconnect-crosscontrol\nsmartconnect-display\nsmartconnect-webcam"]
  Helpers --> Sock
  UI["smartconnect-gui (GTK4)\nNoctalia Plugin & CLI"] --> Sock
  Files["smartconnect-files\n(FUSE mount & NFSv3 server)"] <-->|"Mutual TLS NFSv3"| Phone
  Files --> Sock
```

## Documentation directory

| Section | Guide | What it covers |
|---|---|---|
| Setup | [System requirements & compatibility](System-Requirements-and-Compatibility) | Phone app versions, Linux distros, Wayland compositors, ports, and hardware verification status |
| Setup | [Installation guide](Installation-Guide) | Distro packages, `install.sh`, Arch `PKGBUILD`, Flatpak, AppImage, systemd unit, firewall, and kernel modules |
| Setup | [Getting started & pairing](Getting-Started-and-Pairing) | QR pairing, Wi-Fi and BLE auto-reconnect, tray lifecycle, autostart, and unpairing |
| Daily use | [Desktop app & Noctalia guide](User-Guide-Desktop-App-and-Noctalia) | All six GTK tabs, `Ctrl+K` Command Palette, shortcuts, and Noctalia Shell controls |
| Daily use | [Screen mirroring & app streaming](Screen-Mirroring-and-App-Streaming) | Mirroring, individual app windows, app icons, keyboard mapping, and ICE settings |
| Daily use | [Cross Control & second display](Cross-Control-and-Second-Display) | Shared edge cursor (`layer-shell` and GNOME portal), Extend/Duplicate display, touch, and OSK |
| Daily use | [Webcam, notifications, clipboard & utilities](Webcam-Notifications-Clipboard-and-Utilities) | Virtual camera, quick reply, background actions, clipboard text/images, PC lock, hotspot, SMS |
| Daily use | [Files & storage sharing](Files-and-Storage-Sharing) | Mounting `~/Phone` over FUSE, sharing a PC folder to your phone, and `smartconnect-fex` |
| Reference | [Configuration, CLI & updates](Configuration-CLI-and-Updates) | CLI flags for all eight binaries, JSON config files, env vars, paths, and the in-app updater |
| Reference | [Troubleshooting & diagnostics](Troubleshooting-and-Diagnostics) | Fixes for pairing, BLE wake, WebRTC, stale mounts, virtual outputs, logs, and resetting state |
| Reference | [Security & privacy](Security-and-Privacy) | Threat model, TLS pinning, file permissions, log redaction, known gaps, and hardening |
| Developers | [Architecture & protocol overview](Architecture-and-Protocol-Overview) | Daemon relay model, helper locks, session state machines, Control Socket API, and service IDs |
| Developers | [Developer & contributor guide](Developer-and-Contributor-Guide) | Building, tests, adding services, protocol pitfalls, privacy scans, and PR rules |
| Reference | [FAQ & limitations](FAQ-and-Limitations) | Common questions, known constraints, packaging trade-offs, and planned backlog |

## Project links

- Source repository: [github.com/Lalitmukesh69/smartconnect-Linux](https://github.com/Lalitmukesh69/smartconnect-Linux)
- Interactive installation website: [lalitmukesh69.github.io/smartconnect-Linux](https://lalitmukesh69.github.io/smartconnect-Linux/)
- Releases: [github.com/Lalitmukesh69/smartconnect-Linux/releases](https://github.com/Lalitmukesh69/smartconnect-Linux/releases)
- Issues and compatibility reports: [github.com/Lalitmukesh69/smartconnect-Linux/issues](https://github.com/Lalitmukesh69/smartconnect-Linux/issues)
- License: GNU General Public License v3.0 or later (`GPL-3.0-or-later`)
