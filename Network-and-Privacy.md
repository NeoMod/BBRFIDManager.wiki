# Network and privacy

The app connects to these addresses only:

| Address | Why |
|---|---|
| `bbrfidservice.neomod.it` | The BBRFID Library service, run by the app's maintainer. It sends the signed Library catalog, so you need no Git, cloning or folders. The app checks every catalog against signatures built into it before use. You never need to enter or change this address. |
| `bbrfidservice.neomod.it` (daily) | **Active-user count** (from v0.7.3). Once a day the app sends a random install ID, made on first use, and nothing else: no name, files, history or hardware details. The service keeps each ID with the last day it was seen for 30 days and shows only totals. Turn it off with **Count me as an active user** in the sidebar. |
| `raw.githubusercontent.com` | The tag dump files themselves, from the public [Bambu Lab RFID Library](https://github.com/queengooborg/Bambu-Lab-RFID-Library), at the exact version the catalog names, checked against the catalog's hashes. |
| `api.github.com` | Once a day, the latest release number for the [update notice](Install-and-Update#the-update-notice). Turn it off with **Check for new releases**. |

Your compatibility history, notes and written-tag records stay on this computer. Nothing is reported
automatically, including errors: if you post logs, see [Getting help](Getting-Help) first.
