`smartconnect-mirror` receives low-latency H.264 video over WebRTC directly from your phone and opens one native Linux window per stream. All signalling (`service 1`, `service 15`, `service 16`, `service 17`) travels through `smartconnectd.sock`.

## Full-screen phone mirroring

To start full-screen mirroring, click **Mirror screen** on the GTK **Phone** tab (or press `Ctrl+K` and choose *Mirror phone screen*), tap **Mirror screen** in the Noctalia panel, or run `smartconnect-mirror` with no arguments (which delegates to the background stream host if running and exits right away).

The phone opens the mirror in a window titled `"Phone — Smart Connect"`. Closing the window ends the stream, and the stream also closes automatically if ICE connectivity is lost for more than 5 seconds.

## Individual app streaming

Each streamed Android app opens on its own virtual display on the phone (up to 5 concurrent displays on the phone; launching a 6th merges onto the most recent display) and appears as its own window titled `"<App Name> — Phone"`.

In the GTK app, open the **Apps** tab (`Ctrl+2`), click **Load Apps** if needed, search (`Ctrl+F`), and click any app or recent chip (or launch directly from `Ctrl+K`). On the phone, tap the **App streaming** tile on Smart Connect's PC page and pick an app; `smartconnectd` keeps `smartconnect-mirror --host` running once connected so phone-initiated invites answer right away.

From the command line, you can inspect and control streamed apps directly:

```sh
smartconnect-mirror --list-apps            # prints tab-separated pkg, userId, name, cmp
smartconnect-mirror --list-apps --json     # JSON array including iconName and work profile flag
smartconnect-mirror --app com.example.calculator
smartconnect-mirror --sessions             # list active stream host sessions as JSON
smartconnect-mirror --close <sessionId>    # close one session
```

App lists are cached in `~/.cache/smartconnect/apps.json`. On every connection, `smartconnectd` also downloads your phone's launcher icons over `fex` into `~/.cache/smartconnect-linux/app-icons/` (disable with `SMARTCONNECT_APP_ICONS=0`, or trigger manually with `smartconnect-fex fetch-app-icons`). Completing this download prompts the phone to send its recent-apps list.

## Screen share and Mobile desktop tiles

By default, `smartconnectd` advertises `service 1` in its capability map, adding **Screen share** and **Mobile desktop** tiles to your phone's Smart Connect device page.

- Picking **Mirror** or **Virtual phone** under Screen share, or **Mobile desktop** (Ready For desktop mode), sends a `service 1 cmd 0` invite that `smartconnect-mirror --host` answers automatically, opening a window titled `"Phone — Smart Connect"`, `"Virtual phone — Smart Connect"`, or `"Mobile desktop — Smart Connect"`.
- From Linux, you can request Mobile desktop directly with `smartconnect-mirror --desktop`.

## Input and keyboard shortcuts

Inside any mirror or streamed app window:

| PC input | Phone action |
|---|---|
| Mouse move, left/right/middle click | Pointer move and click at video coordinates |
| Mouse wheel | Vertical scroll |
| Mouse "Back" side button | Android Back |
| `Esc` | Android Back (`Shift+Esc` sends Escape) |
| `Ctrl+Alt+B` | Android Back |
| `Ctrl+Alt+H` | Android Home |
| `Ctrl+Alt+R` | Android Recents / app switcher |
| Standard keys (`Ctrl+C/V/A`, arrows, F-keys) | PC/AT set-1 scancodes (US keyboard layout) |

**XWayland requirement for keyboard input**: GStreamer's native Wayland GL sink (`glimagesink` on Wayland) does not deliver keyboard events to the helper. To work around this, `smartconnect-mirror` forces `GST_GL_WINDOW=x11` automatically whenever `DISPLAY` is set (on `niri`, make sure `xwayland-satellite` is installed and `DISPLAY` is imported into systemd). Setting `MIRROR_GL_WAYLAND=1` keeps native Wayland GL without keyboard input.

## Experimental app window resize

By default, tiling Wayland compositors immediately resize newly opened windows, which would trigger an immediate phone virtual-display resize on every app launch. To opt into dynamic window resizing, set `SMARTCONNECT_MIRROR_RESIZE=1` in the daemon's environment or launch the host with `smartconnect-mirror --host --resize`. When enabled, the host polls window geometry every 250 ms and sends a `service 15 cmd 17` resize request once the new size settles. Whole-screen mirror windows never resize.

## Video decoding and WebRTC ICE selection

Motorola's phone app lists H.265 before H.264 in its WebRTC offer, so `smartconnect-mirror` strips non-H.264 payload types before answering and uses `vah264dec` when available, falling back to `avdec_h264`. Override these defaults with `MIRROR_DECODER=avdec_h264` and `MIRROR_SINK=autovideosink`.

Because the phone dials every ICE candidate it receives and wastes its connection timeout on unreachable Docker bridges, libvirt interfaces, or VPNs, `smartconnect-mirror` offers UDP host candidates only for `pcAddress` (the local IP the phone used to reach `smartconnectd`), falling back to non-virtual private IPv4 interfaces when needed. Set `SMARTCONNECT_ICE_ADDRESSES=<ip-or-cidr-list|all>` if you need to override that filter.

Finally, the phone tears down active app streams if a new `cmd 1` arrives with a different `instanceId`. To prevent collisions across commands, all `smartconnect-mirror` processes share `$XDG_RUNTIME_DIR/smartconnect-mirror.instance` per login session.
