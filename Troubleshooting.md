# Troubleshooting

| Problem | What to check |
|---|---|
| **Library does not load on first start** | Check your internet connection, then use **Refresh Library**. A verification error means the downloaded data was refused for safety; retry later and [report it](Getting-Help) if it persists. |
| **A feature from the release notes is missing, or values show as Unknown** | Install the [latest release](https://github.com/NeoMod/BBRFIDManager/releases/latest): an older app ignores Library data it does not know. Already up to date? Use **Refresh Library** later; the Library may still be updating. |
| **A tile shows INVALID or BLOCKED** | That source cannot be written. Select it to see why under **Source integrity**. See [Library: tile badges](Library#tile-badges). |
| **COM port is missing** | Connect the RDV4, wait for Windows to detect it, use **Refresh COM Ports**, then confirm the right `COM<number>`. |
| **PM3 reports a DLL or setup problem** | Keep the extracted RDV4 folder intact and confirm it works through its own `pm3.bat`; the app uses that build's `client/proxmark3.exe`. |
| **Read UID does not match the source** | Recheck the physical tag and the selected Source UID. |
| **Write verified, but the AMS rejects the tag** | Readback proves the bytes match, not AMS acceptance. Mark the source **Not Working** and try another source UID for the same color. |
| **SmartScreen warns about the installer** | Check the file came from the [release page](https://github.com/NeoMod/BBRFIDManager/releases), optionally compare its SHA-256, then continue. |

Still stuck? See [Getting help](Getting-Help).
