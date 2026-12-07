# Compatibility history

Your own record of which tags your AMS accepted. It stays on this computer and is never changed
automatically or sent anywhere.

![Compatibility workspace](https://raw.githubusercontent.com/NeoMod/BBRFIDManager/main/images/04-compatibility.png)

## Statuses

| Status | Meaning |
|---|---|
| **Working** | You confirmed that this exact source UID and dump were accepted by an AMS. |
| **Untested** | No local result exists for this exact source dump. |
| **Not Working** | You marked this source dump as failed or not accepted. |
| **Needs Retest** | The UID has history, but its dump has changed since. |

Use **Mark Working** or **Mark Not Working**, and **Save Notes** for anything worth remembering.
Results are tied to the exact dump: if the Library's dump for a UID changes, the old result shows as
**Needs Retest** instead of carrying over silently.

## Written tags

Every tag write from this computer, verified or failed, is listed here. Source tiles in the Library
show how often each source was written, and the **Written** filter finds them.

## Back up or move to another computer

- **Export Compatibility History** and **Import Compatibility History** save and restore your results
  and notes.
- **Export Write Ledger** and **Import Write Ledger** do the same for the written-tags list.

Imports merge with what you already have; they never delete existing entries.

> Exports can contain your private notes. Check them before sharing.
