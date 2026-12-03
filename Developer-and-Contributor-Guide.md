## Workspace structure

The repository is a single Cargo workspace sharing one `Cargo.lock` and one `target/` directory:

- `src/` (`smartconnect-linux`, binary `smartconnectd` + library `smartconnect`): core daemon, pairing, discovery, notifications, clipboard, SMS, PC lock, Hotspot, and helper supervisor.
- `mirror/`, `crosscontrol/`, `display/`, `webcam/`, `files/`, `fex/`, `gui/`: workspace member crates producing `smartconnect-mirror`, `smartconnect-crosscontrol`, `smartconnect-display`, `smartconnect-webcam`, `smartconnect-files`, `smartconnect-fex`, and `smartconnect-gui`.
- `tests/handshake.rs`: end-to-end protocol integration test acting as a phone against an in-process daemon.
- `noctalia-plugin/smart-connect/`: Quickshell/QML Noctalia Shell plugin.
- `desktop/`: embedded `reply.qml` popup and legacy `mirror_prototype.py`.
- `packaging/`: `install.sh`, `uninstall.sh`, systemd unit, desktop entries, icons, `arch/PKGBUILD`, `flatpak/`, and `appimage/`.
- `.notes/`: per-feature engineering design logs (`what`, `how`, `why`), indexed in `.notes/index.md`.
- `docs/` and `docs/protocol/`: user/developer docs and clean-room wire protocol specs.

Note on Cargo dependencies: `zbus` 5.19+ is required across the workspace because `smartconnectd` uses its `tokio` backend while `smartconnect-display` uses `async-io`; Cargo unifies features across workspace members and `zbus` 5.19 picks the runtime dynamically. Root `Cargo.toml` sets `opt-level = 3` for `rsa` in dev builds so RSA-2048 key generation stays fast, and strips `smartconnect-gui` in release builds.

## Building and running tests

Keep all builds warning-free:

```sh
cargo build --release --workspace
cargo test --release --workspace
cargo clippy --release --workspace
```

While iterating on a single crate, scope with `-p <package>` (for example `cargo test --release -p smartconnect-gui`).

Live compositor smoke tests in `display/` are marked `#[ignore]` because they interact with a live graphical session:

```sh
cargo test --release -p smartconnect-display capture_smoke -- --ignored --nocapture --test-threads=1
```

## Local development workflow

To run the daemon in the foreground with debug logging, stop the user service (`systemctl --user stop smartconnectd`) and start `RUST_LOG=debug cargo run --release --bin smartconnectd -- --no-ble`.

To test QR pairing without altering your primary identity, pass `--state-dir /tmp/sc-test --name "Test PC"` and remove the extra PC entry from your phone afterwards.

To run helper processes manually in their own terminals (for example `cargo run --release -p smartconnect-mirror -- --host`), start `smartconnectd` with `SMARTCONNECT_HELPERS=0`.

For Noctalia QML edits, run `./packaging/install.sh --link` so `~/.config/noctalia/plugins/smart-connect` symlinks directly to your checkout (Git ignores `settings.json` inside it), then reload the plugin in Noctalia.

## Adding a new phone service

Follow this sequence from `docs/development.md`:

1. Document the wire protocol in `docs/protocol/<service>.md` first, tagging every claim `OBSERVED` or `INFERRED` and replacing all personal values with placeholders.
2. Decide where the service lives: media, Wayland, or GStreamer code belongs in a separate helper crate (communicating via `watch` and `send` on `smartconnectd.sock`); small stateless request/response handlers live in `src/` on `from_phone` / `to_phone`.
3. Only advertise the service in `src/proto.rs` (`service_versions()`, `service_caps()`, and `device_status_caps()` if it has a phone dashboard tile) after the PC handler is ready. Note that service `"202"` is intentionally kept out of `device_status_caps()` so the phone's Cross Control tile triggers `service 26 cmd 0` instead of jumping directly to Extend.
4. Add helper auto-spawn supervision to `src/helpers.rs` if the phone can initiate the feature, returning an error response on failure so the phone does not hang until timeout.
5. Add unit tests, update `tests/handshake.rs` if advertised maps change, and verify on a physical phone (or mark `🟡` in docs).

### Critical protocol pitfalls

- Motorola's phone app uses Gson to deserialize frames into typed Java classes. Passing `0` instead of `false`, or strings where objects are expected, throws inside a background executor with no visible error until a 15-second timeout.
- Clipboard `msgId` `101` persistently disables clipboard sync on the phone; `msgId` `13` to `17` or pulling text clips crash or loop the phone's handler; sending a plaintext (`type: 2`) discovery frame causes the phone to unpair.
- The PC's identity `sn` must remain non-empty and stable, because an empty `sn` poisons the phone's SQLite pairing table and breaks future pairs silently.
- Service 15 `sessionId` values can exceed `2^53`, so parse and serialize them as 64-bit integers.

## Contribution, documentation, and privacy rules

Every pull request must follow the rules in `CONTRIBUTING.md` and `CLAUDE.md`. Documentation ships alongside code: update `.notes/<feature>.md`, `.notes/index.md`, affected `docs/` and `docs/protocol/` pages, the `README.md` feature matrix (marking `✅` only after verification on a physical phone, stating the device model and Smart Connect version), and `CHANGELOG.md` under `## [Unreleased]`.

Interoperability work stays strictly clean-room: never copy decompiled or disassembled Motorola/Lenovo code or proprietary binaries/APKs into the repository, and describe protocol behavior in your own words.

Never commit real IP addresses, MAC addresses, pairing keys, tokens, cert fingerprints, device IDs or serials, phone numbers, contact names, notification/SMS text, Wi-Fi SSIDs or passphrases, unredacted `sessions/*.jsonl` logs, or personal screenshots. Run this scan on your diff before pushing:

```sh
git diff origin/main... | grep -nE '([0-9]{1,3}\.){3}[0-9]{1,3}|([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}|[A-Za-z0-9+/]{32,}={0,2}|\+?[0-9][0-9 ()-]{8,}[0-9]'
```

Only placeholder values (such as `192.168.1.20` or `+15555550123`) may match. For bigger changes, open a GitHub Issue first to align on the design.
