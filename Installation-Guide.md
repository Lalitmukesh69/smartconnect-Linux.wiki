Pick the installation path that matches your distribution and how you want upgrades managed:

| Method | Best for | What it installs |
|---|---|---|
| Source installer (`packaging/install.sh`) | Arch, Fedora, Ubuntu 25.04+, Debian 13+ | Compiles all eight binaries into `~/.local/bin`, installs `smartconnectd.service`, desktop launchers, icons, and the Noctalia plugin. |
| Portable AppImage | Older distros lacking GTK 4.18+ or libadwaita 1.7+ | Self-contained x86_64 bundle with a first-run GUI installer that sets up binaries, systemd unit, and launchers under `~/.local`. |
| Arch Linux `PKGBUILD` | System-wide Arch installs | Builds and installs into `/usr/bin` from your local checkout via `makepkg -si`. |
| Local Flatpak bundle | Sandboxed GNOME 47 desktop runs | Packages `smartconnect-gui` and bundled helpers in Flatpak, with sandbox limits on arbitrary home-directory sharing and host CLI tools. |
| GitHub Release `smartconnect-gui` binary | Updating the GTK UI alone | Release `v0.2.0` attaches `smartconnect-gui` and `smartconnect-gui.sha256` only, so `smartconnectd` and helpers must already be installed from source or an AppImage. |

## Install prerequisites by distribution

### Arch Linux

```sh
# Build tools
sudo pacman -S --needed git base-devel pkgconf rust    # or rustup

# Daemon dependencies
sudo pacman -S --needed avahi bluez dbus wl-clipboard

# Mirroring, app streaming, and webcam decoding
sudo pacman -S --needed gstreamer gst-plugins-base gst-plugins-good gst-plugins-bad \
  libnice gst-libav gst-plugin-va
# Add a VA-API driver for hardware H.264 decode/encode:
#   AMD: mesa  |  Intel: intel-media-driver  |  NVIDIA: libva-nvidia-driver
# Verify with `vainfo` (from libva-utils).

# Phone storage FUSE mount
sudo pacman -S --needed fuse3

# GTK4 desktop app
sudo pacman -S --needed gtk4 libadwaita

# Quick-reply popup (skip if you use Noctalia Shell, which ships Quickshell)
sudo pacman -S --needed quickshell

# Optional feature dependencies
sudo pacman -S --needed networkmanager                                   # Hotspot tile
sudo pacman -S --needed pipewire gst-plugin-pipewire gst-plugins-ugly    # Phone display & PipeWire webcam
yay -S wvkbd                                                             # On-screen keyboard on phone display (AUR)
sudo pacman -S --needed v4l2loopback-dkms linux-headers                  # Virtual /dev/video* webcam
```

`libnice` must be installed explicitly on Arch because `gst-plugins-bad` provides `webrtcbin` without pulling in `nicesrc` and `nicesink`.

### Fedora

```sh
sudo dnf install -y \
  git gcc pkgconf-pkg-config rust cargo dbus-devel wayland-devel \
  avahi avahi-tools bluez wl-clipboard NetworkManager fuse3 \
  gstreamer1-devel gstreamer1-plugins-base-devel gstreamer1-plugins-bad-free-devel \
  gstreamer1-plugins-good gstreamer1-plugins-bad-free libnice-gstreamer1 \
  gstreamer1-plugin-libav gstreamer1-plugin-pipewire \
  gtk4-devel libadwaita-devel
```

Fedora's main repositories omit patented H.264 VA-API codecs (`vah264dec` / `vah264enc`). Software decoding (`avdec_h264` from `gstreamer1-plugin-libav`) works out of the box for mirroring and webcam. For hardware acceleration, enable RPM Fusion Free and Nonfree and install `mesa-va-drivers-freeworld` (AMD) or `intel-media-driver` and `gstreamer1-vaapi`.

For `v4l2loopback` on Fedora (via RPM Fusion Free):

```sh
sudo dnf install -y akmod-v4l2loopback v4l2loopback kernel-devel
```

If Secure Boot is enabled (`mokutil --sb-state`), sign the akmod module with an enrolled MOK key (`sudo kmodgenca -a && sudo mokutil --import /etc/pki/akmods/certs/public_key.der`, then enroll on reboot) before running `modprobe v4l2loopback`.

### Ubuntu and Debian

Requires Ubuntu 25.04+, Debian 13+, or another release shipping GTK 4.18+ and libadwaita 1.7+. If your distro's `rustc` is older than 1.88, install Rust via [rustup](https://rustup.rs).

```sh
sudo apt update && sudo apt install -y \
  git build-essential pkg-config libdbus-1-dev libwayland-dev \
  avahi-daemon avahi-utils bluez wl-clipboard network-manager fuse3 \
  libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-bad1.0-dev \
  gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad \
  gstreamer1.0-gl gstreamer1.0-nice gstreamer1.0-libav gstreamer1.0-pipewire \
  libgtk-4-dev libadwaita-1-dev
```

### Verify GStreamer elements

You can verify that every required GStreamer element is registered before building:

```sh
for e in webrtcbin nicesrc rtph264depay h264parse vah264dec avdec_h264 videoconvert glimagesink taginject \
         vapostproc vah264enc x264enc pipewiresrc \
         v4l2sink pipewiresink; do
  gst-inspect-1.0 --exists "$e" && echo "ok       $e" || echo "MISSING  $e"
done
```

At least one of `vah264dec` or `avdec_h264` is needed for mirroring and webcam. Phone as display requires `pipewiresrc`, `vapostproc` (on niri DMA-BUF), and `vah264enc` or `x264enc`. Webcam needs `v4l2sink` or `pipewiresink`. Note that `gst-plugin-va` only exposes `vah264dec`, `vah264enc`, and `vapostproc` when a working VA-API driver is installed.

## Enable system discovery and Bluetooth services

```sh
sudo systemctl enable --now avahi-daemon bluetooth
```

`smartconnectd` starts without them, but disabling `avahi-daemon` breaks Wi-Fi mDNS reconnection and the phone's Connect button, while disabling `bluetooth` prevents waking a backgrounded phone app from the desktop.

## Method 1: Source installer (`packaging/install.sh`)

Run the installer as your regular user (it refuses to run as root):

```sh
git clone https://github.com/Lalitmukesh69/smartconnect-Linux.git
cd smartconnect-Linux
./packaging/install.sh --enable
```

`install.sh` compiles `cargo build --release --workspace --locked` and installs:

| Artifact | Default destination | Notes |
|---|---|---|
| All 8 workspace binaries | `~/.local/bin/` | `smartconnectd`, `smartconnect-gui`, `smartconnect-mirror`, `smartconnect-crosscontrol`, `smartconnect-display`, `smartconnect-webcam`, `smartconnect-files`, `smartconnect-fex` |
| Systemd user unit | `~/.config/systemd/user/smartconnectd.service` | Uses `$PREFIX/lib/systemd/user/` for non-default `--prefix` |
| Desktop entries & icons | `~/.local/share/applications/` & `icons/hicolor/` | Includes `dev.smartconnect.Linux.desktop` and hidden `dev.smartconnect.Display.desktop` (trusted by KWin) |
| Noctalia plugin | `~/.config/noctalia/plugins/smart-connect` | Preserves existing `settings.json` |
| Packaging guide & license | `~/.local/share/doc/smartconnect-linux/` | Copies `packaging/README.md` and `LICENSE` |

Installer flags:
- `--prefix DIR`: install under `DIR` instead of `~/.local`.
- `--enable`: enable and start (or restart) `smartconnectd.service`. If a manually started `smartconnectd` holds port 52020, it enables the unit and asks you to stop the manual instance.
- `--link`: symlink `~/.config/noctalia/plugins/smart-connect` directly into your checkout for QML development.
- `--no-plugin`: skip installing the Noctalia plugin.
- `--no-build`: skip Cargo compilation and install existing release binaries.
- `--dry-run` (`-n`): print every action without modifying files.

### Manual Cargo build

```sh
cargo build --release --workspace
cargo test --release --workspace
```

Compiled binaries land side by side in `target/release/` (or `CARGO_TARGET_DIR`). Because `smartconnectd` and `smartconnect-gui` look for helper binaries in their own directory before checking `PATH`, you can run them directly from `target/release/` during testing.

## Method 2: Arch Linux package (`PKGBUILD`)

To install system-wide from a local checkout on Arch Linux:

```sh
cd packaging/arch
makepkg -si
systemctl --user enable --now smartconnectd
```

Do not mix `makepkg -si` with `packaging/install.sh`. The `PKGBUILD` disables `makepkg`'s `lto` option (`options=('!lto')`) because GCC LTO bitcode in `ring`'s C assembly causes undefined `ring_core_*` symbols during linking. It copies the Noctalia plugin to `/usr/share/smartconnect-linux/noctalia-plugin/smart-connect` and prints user copy instructions on install.

## Method 3: Portable AppImage (x86_64)

Build the self-contained AppImage locally using Docker or Podman (about 15 minutes on the first run; caches Cargo crates in a Docker volume named `smartconnect-appimage-cache`):

```sh
./packaging/appimage/make-appimage.sh
# Or with Podman:
DOCKER=podman ./packaging/appimage/make-appimage.sh
```

This runs inside `archlinux:latest` using `quick-sharun` and outputs `dist/Smart_Connect-<version>-anylinux-x86_64.AppImage` (plus `.zsync`), bundling all 8 binaries, GTK4, libadwaita, GStreamer plugins, Intel/Mesa VA-API drivers, `wl-copy`/`wl-paste`, `avahi-publish`/`avahi-browse`, `xkbcli`, and `notify-send`.

Make the file executable and launch it:

```sh
chmod +x dist/Smart_Connect-*.AppImage
./dist/Smart_Connect-*.AppImage
```

On first launch, a welcome window offers two choices. Choosing **Set up** runs `--install --enable` with no root password: it unpacks the bundle to `~/.local/opt/smartconnect-linux`, symlinks all 8 binaries into `~/.local/bin`, writes desktop launchers (with absolute `Exec=` paths so KDE KWin trusts `smartconnect-display`), installs `smartconnectd.service`, copies the Noctalia plugin if `~/.config/noctalia` exists, and starts `smartconnectd`. You can delete the `.AppImage` file afterwards. Choosing **Try without installing** runs directly from the AppImage, keeping the daemon up only while the app runs.

You can also invoke any bundled binary directly from the AppImage file (`./Smart_Connect-*.AppImage smartconnectd status`), pass `--install`, or uninstall with `--uninstall`. Still required from the host OS: `avahi-daemon` running, firewall rules, `fusermount3` for FUSE mounts, and optional `v4l2loopback` / `vkms` kernel modules.

## Method 4: Local Flatpak bundle

Prebuilt `.flatpak` files are not attached to GitHub Releases yet, so build one locally from the repository (`org.gnome.Platform//47` + `org.freedesktop.Sdk.Extension.rust-stable//24.08`):

```sh
./packaging/flatpak/make-flatpak.sh
flatpak install dist/Smart_Connect-0.2.0-x86_64.flatpak
flatpak run dev.smartconnect.Linux
```

If `flatpak-builder` is missing on your host, `make-flatpak.sh` falls back to `ghcr.io/flathub-infra/flatpak-builder:latest` via Podman or Docker.

Note the sandbox boundaries in `packaging/flatpak/dev.smartconnect.Linux.json`: the Flatpak exposes PipeWire (`xdg-run/pipewire-0`), `--device=all`, BlueZ, Avahi D-Bus, and `xdg-download`/`xdg-pictures`/`xdg-videos`/`xdg-documents`. Host binaries (`systemctl --user`, `fusermount3`, `wl-copy`/`wl-paste`, `avahi-browse`, `qs`) and arbitrary home folders for `smartconnect-files` are outside the sandbox unless explicitly granted via overrides or run natively on the host.

## Systemd user service and desktop environment variables

The installed `packaging/systemd/smartconnectd.service` unit runs:

```ini
ExecStart=%h/.local/bin/smartconnectd --token-ttl 600 --no-ble --name "Linux PC"
```

Manage it with:

```sh
systemctl --user enable --now smartconnectd
systemctl --user status smartconnectd
journalctl --user -u smartconnectd -f
```

`smartconnectd` needs `WAYLAND_DISPLAY` (and `DISPLAY` for XWayland keyboard input in mirror windows and GNOME clipboard monitoring) inside the systemd user manager environment. `niri` imports these automatically. On other desktops, check and import them from your compositor's startup config:

```sh
systemctl --user show-environment | grep -E '^(WAYLAND_DISPLAY|DISPLAY)='
systemctl --user import-environment WAYLAND_DISPLAY DISPLAY
systemctl --user restart smartconnectd
```

To customize flags or environment variables (such as `RUST_LOG=debug` or `SMARTCONNECT_CROSS_EDGE=left`), create a drop-in override rather than editing the unit file directly:

```sh
systemctl --user edit smartconnectd
```

```ini
[Service]
ExecStart=
ExecStart=%h/.local/bin/smartconnectd --token-ttl 600 --no-ble --name "My Laptop"
Environment=RUST_LOG=debug
```

If your graphical session never activates `graphical-session.target` (`systemctl --user is-active graphical-session.target`), launch `smartconnectd` from your compositor's autostart config instead. Never run a manual terminal copy while the systemd unit is running, as both bind TCP port 52020.

## Firewall configuration

Allow inbound `52020/tcp` and mDNS (`5353/udp`), plus `2049/tcp` if sharing a PC folder with `smartconnect-files serve`.

### firewalld (Fedora / RHEL / openSUSE)

Add rules to the active zone of your Wi-Fi interface and pass `--permanent` so they survive reboots:

```sh
firewall-cmd --get-active-zones
sudo firewall-cmd --permanent --zone=home --add-port=52020/tcp
sudo firewall-cmd --permanent --zone=home --add-service=mdns
sudo firewall-cmd --permanent --zone=home --add-port=2049/tcp    # Optional: PC folder sharing
sudo firewall-cmd --reload
```

Adding rules without `--zone` puts them in the default zone (often `public`), which silently drops traffic if your Wi-Fi interface uses `home` or `FedoraWorkstation`. Note that the GTK pairing dialog checks firewalld automatically and shows a one-click **Allow** button on GNOME and KDE.

### ufw (Ubuntu / Debian)

```sh
sudo ufw allow from 192.168.1.0/24 to any port 52020 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 5353 proto udp
sudo ufw allow from 192.168.1.0/24 to any port 2049 proto tcp    # Optional: PC folder sharing
sudo ufw reload
```

Replace `192.168.1.0/24` with your local subnet (or omit `from ... to any` for a quick test rule).

## Optional front-ends and kernel modules

### Noctalia Shell plugin

`packaging/install.sh` copies `noctalia-plugin/smart-connect` to `~/.config/noctalia/plugins/smart-connect` (pass `--link` to symlink for development). Enable **Smart Connect** under Noctalia **Settings -> Plugins** and add its Bar or Control Center widget. Because the plugin starts `smartconnect-mirror`, `smartconnect-crosscontrol`, `smartconnect-display`, `smartconnect-webcam`, and `smartconnect-files` by command name, make sure `~/.local/bin` is on Noctalia's `PATH` or set full paths (such as `~/.local/bin/smartconnect-display`) in the plugin settings.

### `vkms` for Extend display on niri

GNOME, KDE Plasma, Hyprland, and sway create virtual monitors natively. On `niri`, load the `vkms` kernel module (or plug in an HDMI dummy plug):

```sh
sudo modprobe vkms
echo vkms | sudo tee /etc/modules-load.d/vkms.conf
```

Keep `Virtual-1` disabled in `~/.config/niri/config.kdl` when idle so windows and the cursor do not stray onto an invisible screen (`smartconnect-display` enables it temporarily during sessions):

```kdl
output "Virtual-1" {
    off
}
```

### `v4l2loopback` for virtual `/dev/video*` webcam

Without `v4l2loopback`, `smartconnect-webcam` publishes a PipeWire camera node (`"Phone Camera (Smart Connect)"`) usable in OBS, Firefox (`media.webrtc.camera.allow-pipewire`), and Chromium (`#enable-webrtc-pipewire-camera`). To expose a standard `/dev/video*` device for Zoom, Discord, Slack, and default browsers, load `v4l2loopback` with `exclusive_caps=1`:

```sh
sudo modprobe v4l2loopback devices=1 video_nr=10 card_label="Phone Camera" exclusive_caps=1
echo v4l2loopback | sudo tee /etc/modules-load.d/v4l2loopback.conf
echo 'options v4l2loopback devices=1 video_nr=10 card_label="Phone Camera" exclusive_caps=1' \
  | sudo tee /etc/modprobe.d/v4l2loopback.conf
```

Run `smartconnect-webcam --check` to verify detected devices, Secure Boot status, and GStreamer plugins.

## Updating and uninstalling

To update a source install:

```sh
git pull
./packaging/install.sh --enable
```

To uninstall a source install:

```sh
./packaging/uninstall.sh            # Removes binaries, unit, launchers, and Noctalia plugin; keeps pairings & config
./packaging/uninstall.sh --purge    # Also deletes ~/.local/share/smartconnect-linux, ~/.config/smartconnect-linux, and ~/.cache/smartconnect
```

Pass the same `--prefix` you installed with (add `--dry-run` to preview). Note that the AppImage `--uninstall` command removes `~/.local/opt/smartconnect-linux`, symlinks, desktop launchers, and the systemd unit, while preserving `~/.config/smartconnect-linux`, `~/.local/share/smartconnect-linux`, and `~/.config/noctalia/plugins/smart-connect`.
