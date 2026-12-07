# Library

The **Library** workspace is where you find a filament profile and the source tag to copy.

![Library workspace](https://raw.githubusercontent.com/NeoMod/BBRFIDManager/main/images/01-library.png)

## How the Library arrives

- **Nothing to set up.** The Library comes from a signed online catalog. There is no Git, cloning or
  folder to pick.
- **Verified before use.** Every catalog and tag dump is checked against signatures and hashes built
  into the app. Tampered or rolled-back data is refused.
- **Fast and offline-friendly.** At startup the app shows the last verified Library at once and
  refreshes it in the background. An unchanged catalog is not downloaded again, and without network
  the saved Library stays available.

The panel at the top shows whether the Library is verified and when it was last updated. Use
**Refresh Library** to check for new data now.

## Find a profile

1. Pick a **Category** and a **Material**.
2. Pick a **color tile**. Each tile shows the real filament color and how many source UIDs match your
   filters.
3. Pick a **Source UID tile**. Each one shows the spool weight and production date read from the tag
   data. The newest usable source is selected for you.

### Search and filters

Type in the **search** box to find any material, color, UID or note across the whole Library, then
pick a result to jump straight to it. The filters next to it narrow the tiles by compatibility
result, whether you have written the source before, and spool weight.

![Library search](https://raw.githubusercontent.com/NeoMod/BBRFIDManager/main/images/06-search.png)

### Favourites

Use the **☆** next to Material, or **Add to favourites** next to Color, to star what you use most.
Starred materials and colors are marked ★ and listed first.

**Copy label** puts the material, color and UID on the clipboard, ready for a label on the spool.

## Tile badges

Some Source UID tiles show a badge instead of a compatibility status. Neither of these can be
written to a tag:

| Badge | Meaning |
|---|---|
| **INVALID** | The source is incomplete: its dump or key file is missing. |
| **BLOCKED** | The Library withheld this source. It is quarantined or retired, or its files failed the Library's checks: for example several conflicting dump files in one folder, or a folder name that does not match the dump. It is also shown when a downloaded copy fails the app's own verification. |

These tiles stay in the list on purpose: the Library mirrors the upstream collection as it is, so you
can see that a UID exists and why it cannot be used. Select the tile to see the exact reason under
**Source integrity**. A blocked source becomes usable again once the upstream data is corrected and
the Library is updated. Choosing a color never selects one of these tiles automatically.

A tile with an **ⓘ** mark has a folder name that differs from the UID inside its dump (for example
`930AC109 - 250g`). The tile shows the UID a written tag will carry, with the folder name below it.

A warning that the **same tag data is filed under another color** means the identical dump appears
under more than one label upstream. Check which label is right before writing it.

## Related

- [Compatibility history](Compatibility-History): what Working, Untested and the other statuses mean.
- [Writing tags](Writing-Tags)
