# Install and update

## Requirements

- **Windows 10 or later** with the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)
  (already present on current Windows).
- An **internet connection** for the first Library download. After that, the verified Library also
  works offline.
- **Optional: a Proxmark3 RDV4**, only if you want to read or write tags. See
  [Proxmark3 setup and reading](Proxmark3-Setup).

## Install

1. Download an installer from the
   [latest release](https://github.com/NeoMod/BBRFIDManager/releases/latest): the `.msi`
   (recommended) or the `-setup.exe`. Both install the same app.
2. Optional: compare the file's SHA-256 with the value in the release notes. In PowerShell:
   `Get-FileHash <file> -Algorithm SHA256`.
3. Run the installer, then start **BBRFID Manager** from the Start menu.

If SmartScreen warns that the app is not yet widely recognized, check that the file came from the
release page before continuing.

> Keep using the installer type you started with. To switch between `.msi` and `-setup.exe`,
> uninstall first; your settings and compatibility history are kept.

## Update

Install the latest release over your current version. Settings, compatibility history and
written-tag records are kept.

**Coming from v0.4.x?** Install over it as well. The old local library folder is no longer used and
can be deleted once you no longer need it.

### The update notice

About once a day the app asks GitHub for the latest release number. When a newer version exists, a
banner shows it with a link to the download page. The app never downloads or installs anything
itself.

- **Dismiss** hides the banner for that version.
- **Check for new releases** (below the theme selector) turns the check off.
- **Count me as an active user** (below it, from v0.7.3) turns off the anonymous daily count; see
  [Network and privacy](Network-and-Privacy).

![Update notice at the top of the window](https://raw.githubusercontent.com/NeoMod/BBRFIDManager/main/images/01-library.png)

### Why staying up to date matters

The Library is served online and gains new data over time, such as color swatches. An older app keeps
working with a newer Library but ignores data it does not know yet. So if a feature from the release
notes is missing, or a value shows as **Unknown**, install the latest release first. If you already
have it, the Library may still be rolling out the matching data: use **Refresh Library** later.
