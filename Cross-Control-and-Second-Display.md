Cross Control shares your PC's mouse and keyboard across a chosen screen edge (`smartconnect-crosscontrol`), while Phone as a display turns your phone into a duplicated or extended Linux monitor (`smartconnect-display`). On the GTK app's **Display** tab (`Ctrl+3`), Motorola's three Cross Control modes sit side by side: **Shared mouse and keyboard**, **Duplicate display**, and **Extend display**. Starting any one stops the others.

## Cross Control (shared mouse and keyboard)

When enabled, moving your mouse cursor past the shared edge transfers pointer and keyboard control to your phone. Pushing back past the edge (with no mouse button held) or pressing `Ctrl+Alt+Esc` returns control to your PC.

### Starting Cross Control

| Interface | How to start Cross Control |
|---|---|
| GTK app | Open **Display -> Shared mouse and keyboard** (or the Cross Control card on the **Phone** tab). |
| Noctalia panel | Tap the **Cross Control** tile (click its edge chip to cycle `Right`, `Left`, `Top`, `Bottom`). |
| Phone app | Tap **Cross Control** on your phone; `smartconnectd` runs `smartconnect-crosscontrol --accept` and `smartconnect-gui` jumps to the Display tab so you can switch to Duplicate or Extend. |
| CLI | Run `smartconnect-crosscontrol [--edge left\|right\|top\|bottom] [--span START:END]`. |

### Phone position and active edge span

On the GTK **Display** tab under **Phone position**, drag the phone preview around your monitor diagram. It snaps to `left`, `right`, `top`, or `bottom`, and the highlighted fraction of that edge becomes the active crossover zone mapped onto the phone's full edge. Extend display also places the phone monitor on that chosen side of your primary display.

The placement is stored in `~/.config/smartconnect-linux/crosscontrol.json`:

```json
{"edge": "right", "start": 0.15, "end": 0.85}
```

Both `smartconnect-crosscontrol` and `smartconnect-display` read this file (command-line `--edge`, `--span`, `--side`, and daemon environment variable `SMARTCONNECT_CROSS_EDGE` override it). Dragging the phone while Cross Control runs restarts the client automatically; an active Extend session repositions within a second on GNOME, niri, Hyprland, and sway.

### Input capture backends

`--backend auto` (default) picks the right Wayland mechanism for your compositor:

- **`layer-shell`** (`niri`, `sway`, `Hyprland`, `KDE`): places a 1-pixel `wlr-layer-shell` strip along the active edge span. When the cursor hits it, Cross Control opens a full-screen transparent overlay, requests `zwp_pointer_constraints_v1` lock plus relative motion, and inhibits compositor shortcuts (`keyboard-shortcuts-inhibit`) when supported so shortcuts reach the phone. Use `--output NAME` to pick a specific monitor.
- **`portal`** (`GNOME 45+` and `KDE Plasma 6.1+` when `layer-shell` is absent): uses `xdg-desktop-portal` `InputCapture` to install a pointer barrier on outer monitor edges and delivers events over `libei` (`reis`). First launch prompts once to allow input capture, and remembers your choice. Note that GNOME rejects barriers placed on an edge shared between two monitors; use `--edge` to select an outer edge.

Only one `smartconnect-crosscontrol` instance runs at a time, enforced by `$XDG_RUNTIME_DIR/smartconnect-crosscontrol.lock`. Launching a new instance sends `SIGINT` to the previous holder and takes over cleanly.

## Phone as a second display (`smartconnect-display`)

`smartconnect-display` streams your desktop over WebRTC H.264 (with optional Opus audio) to your phone's full-screen display view and injects phone touch, mouse, and keyboard packets back into Linux over the `touchDataChannel` data channel.

### Modes and compositor backends

In **Duplicate** (`--mode mirror`), the helper clones the currently focused physical monitor (or falls back to the `xdg-desktop-portal` ScreenCast picker, saving your restore token to `~/.local/share/smartconnect-linux/screencast-token`). In **Extend** (`--mode extend`), it creates or enables a dedicated wireless monitor at the phone's resolution and scale, then tears that output down when the session ends.

| Desktop | Extend display implementation | Input injection | Notes |
|---|---|---|---|
| **GNOME** | Mutter `RecordVirtual` + `DisplayConfig.ApplyMonitorsConfig` | Mutter `RemoteDesktop` | No extra packages or consent dialogs; cursor may not render at 200% scale though touches align correctly. |
| **KDE Plasma** | KWin `zkde_screencast_unstable_v1` virtual output | `org_kde_kwin_fake_input` | Requires installed `dev.smartconnect.Display.desktop` with absolute `Exec=`; run `install.sh` and re-login. |
| **Hyprland** | `hyprctl output create headless` + `wlr-screencopy` | Virtual pointer & keyboard | Allow `screencopy` if `ecosystem:enforce_permissions` is enabled. |
| **sway** | `swaymsg create_output` + `wlr-screencopy` | Virtual pointer & keyboard | Untested on hardware. |
| **niri** | Enables spare `Virtual-*` (`vkms`) or `--output` dummy plug + Mutter ScreenCast + `vapostproc` | `zwlr_virtual_pointer_v1` + `zwp_virtual_keyboard_v1` | Requires `vkms` kernel module (or HDMI dummy plug) and `gst-plugin-va` (`vapostproc`) for DMA-BUF frames. |

Override automatic desktop detection with `SMARTCONNECT_DESKTOP=gnome|kde|hyprland|sway|niri`. Inspect what outputs the helper detects with `smartconnect-display --list-outputs`.

### Shared settings (`display.json`)

Both the GTK **Display** tab and Noctalia plugin settings read and write `~/.config/smartconnect-linux/display.json`. `smartconnect-display` loads it as defaults whenever launched from the UI, CLI, or phone (`service 202 cmd 50`):

```json
{
  "mode": "extend",
  "size": "native",
  "displayScale": 2.0,
  "oskHeight": 45,
  "output": null,
  "audio": false,
  "followRotation": false,
  "bitrate": 8000,
  "fps": 60
}
```

- `size`: `"native"` (phone panel in landscape, no letterboxing), `"requested"` (what the phone requests, usually `1920x1080`), or `"WxH"`.
- `displayScale`: virtual monitor scale (`0.5` to `4.0` or `50%` to `400%`; default `2.0` matching Windows).
- `bitrate` (`500` to `50000` kbit/s, default `8000`) and `fps` (`10` to `60`, default `60`): lower values cut latency on congested Wi-Fi.
- `output`: `null`/`"auto"` for automatic virtual output, or a physical connector name such as `"HDMI-A-1"`.

### Touch input, on-screen keyboard, audio, and rotation

Touch gestures are implemented and awaiting wider testing on physical phones: a tap maps to left-click, drag moves while holding left button, long-press sends right-click, and a two-finger drag scrolls.

Tapping the on-screen keyboard icon in the phone's display toolbar launches `wvkbd-deskintl` (or `wvkbd-mobintl`) on the shared output sized to `oskHeight`% (`15` to `80`, default `45%`), or activates GNOME's built-in on-screen keyboard on GNOME. Set `SMARTCONNECT_OSK` to substitute another command line.

Two experimental streaming options can also be enabled from `display.json` or CLI flags:
- Passing `--follow-rotation` rotates the extended output in place when the phone turns portrait (`setOrientation: 2`, capped at `1920 px` tall unless `SMARTCONNECT_DISPLAY_PORTRAIT_MAX` is changed or set to `0`).
- Passing `--audio` captures the default output's monitor (`pulsesrc` -> `opusenc`, 40 ms buffer) and streams PC audio to the phone, controlled by the phone's mute switch (override capture source with `SMARTCONNECT_DISPLAY_AUDIO_SRC`).

Display sessions run detached so closing the GTK window or Noctalia panel keeps your virtual monitor alive. Pass `--replace` when launching a new session to take over cleanly. If a process is killed with `SIGKILL`, clean up leftover virtual monitors with `niri msg output Virtual-1 off`, `hyprctl output remove SMARTCONNECT-1`, or `swaymsg output HEADLESS-N unplug`.
