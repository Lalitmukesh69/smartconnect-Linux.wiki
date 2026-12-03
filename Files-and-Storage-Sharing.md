`smartconnect-files` implements Motorola's File Station protocol (`service 168`, `cmd=1001`) over fingerprint-pinned mutual TLS and NFSv3 (`SOCKET_SSL`), requiring neither root nor ADB.

## Mounting phone storage on Linux (`~/Phone`)

With `smartconnectd` running, a connected phone, and `fuse3` (`fusermount3`) installed, you can mount `/sdcard` as a read-only local directory.

### Using the desktop UI or CLI

In the GTK app, open the **Files** tab (`Ctrl+4`) and click **Mount**. Once mounted, click **Open in Files**, jump straight to *Camera*, *Screenshots*, *Downloads*, or *Documents* with **Quick folders**, or click **Unmount**. You can change the mount location (default `~/Phone`) and turn on *Mount automatically when connected* under Storage. Closing the window to the tray keeps the mount active; **Quit** (`Ctrl+Q`) unmounts it cleanly.

In the Noctalia panel, tap **Phone files** to mount `~/Phone`, click the **Open** chip to launch your file manager, or tap **Unmount**. Opening the panel adopts any live mount and clears stale mounts automatically, though closing the panel leaves mounts active.

From a terminal, use `smartconnect-files`:

```sh
smartconnect-files list --path /sdcard
smartconnect-files mount --mountpoint ~/Phone
# Ctrl+C, SIGTERM, SIGHUP, or `fusermount3 -u ~/Phone` unmounts cleanly
```

### Resilience and stale mount recovery

Because the phone opens ephemeral NFS ports on every File Station session, older builds broke mounts whenever Wi-Fi dropped or `smartconnectd` restarted. `smartconnect-files mount` now stays mounted across drops:
- While disconnected, file operations return `EIO` immediately instead of hanging your file manager.
- As soon as `smartconnectd` reports the phone reconnected, the helper re-runs the `cmd=1001` handshake, obtains the new ports, and re-resolves cached inode paths across sessions.
- If the phone remains offline for 10 minutes or is unpaired, the helper unmounts cleanly.
- Both the helper and the front-ends probe live mounts with `statfs` (not `stat`, which Linux caches) and automatically clear stale `"Transport endpoint is not connected"` FUSE mounts with `fusermount3 -uz` before remounting.

Phone storage mounts are **read-only** (`WRITE`, `CREATE`, `MKDIR`, `REMOVE`, and `RENAME` on the phone's storage are not implemented yet). Because every directory read crosses NFS over TLS, very large folders feel slower than local disks.

## Sharing a PC folder to the phone (`serve`)

You can share a PC directory so your Motorola phone browses it directly inside Smart Connect's **Files** tab and Android's system file picker without copying files ahead of time.

### Requirements

Open inbound **TCP port `2049`** (or your custom `--port`) in your firewall zone on the Wi-Fi interface:

```sh
# firewalld example (check zone with: firewall-cmd --get-active-zones)
sudo firewall-cmd --permanent --zone=home --add-port=2049/tcp
sudo firewall-cmd --reload
```

If another `nfs-server` service already binds port `2049`, run `smartconnect-files serve --port 20490` from the CLI; the phone learns the port dynamically during the `cmd=1001` handshake.

### Using the GTK app or CLI

In the GTK **Files** tab under **Share with the phone**, turn on **Share a folder with the phone** and adjust three options: the *Shared folder* path (default `$HOME`), *Include hidden files* (off by default so `~/.ssh`, `~/.config`, and dotfiles stay invisible, unreadable, and undeletable), and *Let the phone delete files* (on by default, sending deletions to your desktop **Trash** via `gio trash` rather than removing permanently; switching it off makes the share read-only).

From the command line, start a share directly:

```sh
smartconnect-files serve
smartconnect-files serve --sharedir ~/Public --read-only --label /Public --port 20490
```

### How it appears on your phone

1. Open **Smart Connect -> Files tab -> Files -> `<PC name>`**.
   - **All files** lists directories and files.
   - **Recents**, **Images**, **Videos**, **Documents**, **Audio**, and **Downloads** scan your shared folder via Lenovo's custom `READCATEGORYDIR` procedure (up to 200,000 entries or 16 directory levels; *Recents* shows files modified in the last 30 days).
   - Image thumbnails are generated in Rust (`image`); video thumbnails require `ffmpeg` on `PATH`.
2. Open **Android's Files / attachment picker** in any app and pick **`<PC name> <PC IP>`** from the side drawer.

Only the connected paired phone (authenticated by its SHA-256 client certificate fingerprint stored in `~/.local/share/smartconnect-linux/files-identity/phone-fps`, last 4 remembered) can connect over mutual TLS. The phone can read files and move permitted files to Trash, but cannot create, upload, rename, or modify files on your PC.

## `smartconnect-fex` file-transfer tool

`smartconnect-fex` implements the phone's LAN `fex` HTTPS + WebSocket + zip pull protocol (`service 2`):

```sh
smartconnect-fex fetch-app-icons                    # Refresh ~/.cache/smartconnect-linux/app-icons/
smartconnect-fex fetch-app-icons --out /tmp/icons   # Write to custom directory
smartconnect-fex pull --host 192.168.1.20 --port 50000 --fingerprint <hex> --out ./out
```

`smartconnectd` links `smartconnect-fex` as a library to fetch app icons automatically whenever the phone sends its service 17 app list (`$XDG_RUNTIME_DIR/smartconnectd/app-icons.lock` prevents concurrent downloads between the daemon and CLI).
