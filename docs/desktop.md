# Natter on the desktop

Natter is a UI for NATS™. The `natter` binary serves a web UI on localhost. You can start it from a terminal, or from your app launcher into a browser app window. The desktop app wraps the same server in a native window.

## The desktop app

Releases also include a desktop build: Natter in a window of its own, with a tray icon and an installer.

| OS | Download |
|---|---|
| macOS | `natter-desktop_darwin_universal.dmg`. Drag Natter to Applications |
| Windows | `natter-desktop_windows_amd64-setup.exe`. Installs for your user only, no admin rights needed |
| Linux | The `natter` deb or rpm package, or `natter-desktop_linux_amd64.AppImage` |

On Linux it needs GTK 4 and WebKitGTK 6.0, which the packages pull in. The AppImage expects them on the system.

- **One window.** Starting Natter again shows the window that is already open. Closing the window hides it, and Natter keeps running in the tray. Quit from the tray menu, or with Cmd+Q on macOS.
- **No terminal, no token to copy.** The app starts Natter's normal server on a free loopback port and opens the window signed in. The Launch token is never printed or put on a command line. Like `natter`, the app keeps its Launch token URL in natter's own config folder, so `natter open` can attach to it.
- **Updates.** The macOS app, the Windows install and the AppImage check for updates once a day, and when you choose **Check for Updates…** in the tray. They install only updates signed with Natter's release key. A deb or rpm install updates through your package manager.
- **Right-click** opens a menu only in text fields, with Cut, Copy and Paste. Elsewhere in the window there is no menu.
- **NVIDIA on Linux.** WebKitGTK cannot draw through NVIDIA's DMA-BUF path, so on NVIDIA the app turns that renderer off (`WEBKIT_DISABLE_DMABUF_RENDERER=1`) before the window opens.

Each install method brings its own launcher entry, so you get one Natter in your launcher:

| OS | Install | Launcher entry |
|---|---|---|
| Linux | deb or rpm | `/usr/share/applications/io.github.cirxe0n.natter.desktop` |
| Linux | AppImage | None until you integrate it with a tool such as AppImageLauncher |
| macOS | DMG | `/Applications/Natter.app` |
| Windows | Installer | Start Menu shortcut `Natter`, removed by the uninstaller |

`natter install-desktop` does nothing when the desktop app is installed. The desktop app says so and exits 0. The plain `natter` binary says so when it finds the desktop app where its installer puts it by default. It does not look for an AppImage, or for a Windows install in a folder you chose, so in those cases install-desktop can still add a second entry.

Running servers, `go install` and the commands below use the plain `natter` binary. The desktop build ignores `-bind`, `-port`, `-allowed-host`, `-dev` and `-redirect-file`, and takes `-vault-key`.

## Start it from your app launcher

```sh
natter install-desktop
```

This adds Natter to the app launcher. The entry runs `natter open`, so no terminal is involved:

| OS | What it creates |
|---|---|
| Linux | `$XDG_DATA_HOME/applications/natter.desktop` (usually `~/.local/share/applications`) and its icon in `$XDG_DATA_HOME/natter/` |
| macOS | `~/Applications/Natter.app` |
| Windows | A Start Menu shortcut, `Natter (browser)`, and its icon in `%LOCALAPPDATA%\Natter\` |

The entry points at the binary where it is now. If you move the binary, run `natter install-desktop` again. `natter uninstall-desktop` removes only the entry `install-desktop` made, never the desktop app's own, and the desktop app's uninstaller does the same the other way round.

`natter open` does the same from a shell. If Natter is already running, it opens a new window on that server. Otherwise it starts the server and keeps running until you stop it. The window is signed in, because `natter open` hands it the Launch token URL instead of printing it.

- **The window.** Natter looks for Chrome, Edge, Brave or Chromium in the usual install locations and opens an app window (`--app=`) in it, with your normal browser profile. With none of them installed, it opens your default browser instead.
- **Shared machines.** The Launch token is in the browser's command line, where other users on the same machine can see it (`ps`). `natter open -redirect-file` passes the browser a file that only you can read, which redirects to the Launch token URL. Browsers installed as a Snap or Flatpak may not be allowed to read that file.
- **Server flags.** `natter open` takes the same flags as `natter`, such as `-port` and `-vault-key`. They only apply when it starts the server.
- **Install as an app.** Chromium-based browsers also offer to install Natter as an app, from its manifest. That app starts without the Launch token, so it only works while the natter that signed the browser in is still running. `natter open` is the reliable way in.

## Unsigned-binary warnings

Release binaries are not signed by Apple or Microsoft yet, so both systems warn the first time you run a downloaded copy. Check the download against `checksums.txt` first (see [Verify a download](releasing.md#verify-a-download)). A binary you built yourself with `go install` was never downloaded, so it gets no warning.

### macOS (Gatekeeper)

macOS refuses to open a downloaded `Natter.app` (from the DMG or zip) or `natter` and says Apple could not verify it is free of malware. `Natter.app` is signed ad hoc only, which Apple silicon needs to run it at all but which Gatekeeper does not trust. Either:

- try to open it once, then open **System Settings → Privacy & Security**, find the message about Natter and choose **Open Anyway**,
- or remove the quarantine flag the browser added, then open it again:

  ```sh
  xattr -dr com.apple.quarantine /Applications/Natter.app   # desktop app
  xattr -d com.apple.quarantine ./natter                    # command-line binary
  ```

Since macOS 15 (Sequoia), Control-click → **Open** no longer gets past the warning; use one of the two ways above.

`Natter.app` from `natter install-desktop` is created on your Mac, not downloaded, so it carries no quarantine flag.

### Windows (SmartScreen)

Starting a downloaded `natter-desktop_windows_amd64-setup.exe`, `natter-desktop_windows_amd64.exe` or `natter.exe` from Explorer shows **Windows protected your PC**. Choose **More info**, then **Run anyway**. To clear the downloaded-file mark before the first run instead, in PowerShell:

```powershell
Unblock-File .\natter-desktop_windows_amd64-setup.exe
```

With the installer, only the installer warns: the Natter it installs was not downloaded, so it starts without a prompt.

Smart App Control (Windows 11) can block unsigned programs without offering **Run anyway**. Natter then only runs with Smart App Control turned off, in **Windows Security → App & browser control**.
