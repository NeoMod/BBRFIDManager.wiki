# Proxmark3 setup and reading

Reading and writing tags need a **Proxmark3 RDV4**. Everything else in the app works without one.

![Read workspace](https://raw.githubusercontent.com/NeoMod/BBRFIDManager/main/images/02-read.png)

## What you need

- A **512 KB Proxmark3 RDV4** flashed with current Iceman/RRG firmware. Flash it yourself; the app
  never flashes firmware.
- The matching **extracted RDV4 client build**, downloaded manually, for example from
  [proxmarkbuilds.org](https://www.proxmarkbuilds.org/latest/rdv4.php).
- Confirm the device works through that build's own `pm3.bat` **before** using the app.

Keep the extracted build folder intact. The app runs that build's `client/proxmark3.exe` with the
libraries that come with it.

## Connect the reader

1. Open the **Read** workspace.
2. **Choose Extracted RDV4 Build** and select the folder you extracted.
3. Plug in the RDV4, wait for Windows to detect it, then use **Refresh COM Ports**.
4. Select the right `COM<number>` and **Confirm Port**.

The sidebar shows the reader as ready only when the confirmed port was found by the latest port
refresh. A listed port is not proof the device answers: if something looks wrong, check the cable and
the build.

## Read a tag (read-only)

| Action | What it does |
|---|---|
| **Read TAG Info** | Shows the reader's raw tag information, for troubleshooting. |
| **Check TAG UID** | Shows the physical tag's UID and whether it matches the selected profile. |
| **Read TAG Dump** | Reads the tag using the selected profile's key. Nothing is saved to a file. |

These actions never change the tag.

## Tag-state badges

After **Read TAG Info**, a badge reports what the reader observed:

| Badge | Meaning |
|---|---|
| **Rewrite-capable (Gen4 GDM/USCUID)** | The tag reports itself as a rewritable magic tag. |
| **Magic: unexpected family** | A magic tag of a type the app does not expect. |
| **Not writable: NTAG/Ultralight** | The wrong tag type for these profiles. |
| **Not magic reported** | The tag did not report magic features. |
| **Unchecked** | No information read yet. |

Badges describe reader output only. They do not guarantee that an AMS will accept the tag.

Next: [Writing tags](Writing-Tags).
