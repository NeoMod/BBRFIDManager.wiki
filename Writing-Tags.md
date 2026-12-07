# Writing tags

> **FUID programming can be irreversible for some tag types.** Confirm hardware-specific procedures
> independently before programming.

![Write workspace](https://raw.githubusercontent.com/NeoMod/BBRFIDManager/main/images/03-write.png)

## Before you start

- Set up the reader as described in [Proxmark3 setup and reading](Proxmark3-Setup).
- In the [Library](Library), select a complete source marked **Working** or **Untested**. INVALID,
  BLOCKED, Not Working and Needs Retest sources cannot be written.

## Write and verify

1. Open the **Write** workspace and review the selected source and reader readiness. It also shows
   how often this computer has written that source before.
2. Use **Write Selected TAG**. A confirmation names the source UID and repeats the irreversibility
   warning; nothing happens until you confirm.
3. The app runs one fixed restore, then reads all 64 blocks back and compares them byte for byte with
   the source dump.
4. The result is **Verified** only for a full exact match. Missing, malformed or different readback
   data is reported as a failure.

Every write, verified or failed, is recorded on this computer (see
[Compatibility history](Compatibility-History#written-tags)). After a verified write, **Copy label**
puts material, color and UID on the clipboard for the spool.

A verified write proves the tag matches the source bytes. It does **not** prove your AMS will accept
it: test it in the printer, then mark the result.

## Prefer your own Proxmark3 client?

The **Commands** workspace gives you the exact restore command to run yourself; the app does not run
it.

```text
hf mf restore --force -f "<dump path>" -k "<key path>"
```

![Commands workspace](https://raw.githubusercontent.com/NeoMod/BBRFIDManager/main/images/05-commands.png)

## What the app will never do

- Run arbitrary Proxmark3 commands. It runs only its own fixed actions.
- Run `pm3.bat`, flash firmware or attempt Gen4 recovery.
- Modify source dumps.
- Mark a profile Working on its own.
