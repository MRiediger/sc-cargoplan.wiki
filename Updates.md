From v0.5.0 on, SC-CargoPlan updates itself from its GitHub releases. Coming from v0.4.0 or older, get v0.5.0 by hand
once: [Installation › Coming from v0.4.0](Installation-and-first-start#coming-from-v040-or-older). From v0.6.0 on, its
ship data update themselves too, without a new version: [Ship data](#ship-data).

## How it works

Once per start, after the overlay is up, CargoPlan asks GitHub whether a newer version is out. If there is one, the
overlay's bottom line says so:

![The overlay's bottom line offering v0.5.1 with Update and Skip this version](media/updates-line.png)
<!-- SHOT: U1 -->

- **Update** downloads it: `Downloading update · 42 %`, then `Installing update · restarting`. CargoPlan closes, a small
  progress window shows while the files are swapped, and the new version starts with the same start switches. Your
  plan, your ticks, the view and the overlay's place are as they were.
- **Skip this version** hides that one version. A newer one is offered again.
- While the overlay is locked (also while the game has the mouse), the line shows only its text. Unlock it to click.
- Rows in the editor you haven't planned are lost when you click **Update**, as when you close CargoPlan.

Nothing is downloaded until you click **Update**. A check that fails (no network, GitHub busy, no answer within 10 s)
shows nothing; you just aren't told about a new version this time.

## Settings › Updates

![The Updates section of the settings window with a skipped version](media/updates-settings.png)
<!-- SHOT: U2 -->

- **Check for updates on startup** (on by default): off means CargoPlan never asks GitHub on its own.
- **Skipped version: v0.5.1** with **Clear**: shows only after you skipped one. **Clear** offers it again.
- **Check now** asks right away, also with the switch off. It keeps a skipped version skipped. What it says:

| Status | Meaning |
|---|---|
| `Up to date` | You have the newest version. |
| `Update available: v0.5.1` | A newer one is out; the overlay's bottom line offers it. |
| `v0.5.1 is skipped` | The newest one is the one you skipped. **Clear** it to get it offered. |
| `Check failed · see cargoplan.log` | GitHub didn't answer (no network, its limit). Try again later. |
| `Not an update package – download the ZIP` | This copy wasn't started from the release ZIP's `SC-CargoPlan.exe` and can't update itself. Download the ZIP. |
| `Dev build – updates disabled` | A build of your own, not a release. |

## What it sends

CargoPlan makes three kinds of requests, all of them downloads (GET) from GitHub, without an account or a token. As with
any download, GitHub sees your IP address and the User-Agent: `SC-CargoPlan/<version>` for ship data and holograms,
`Velopack/<version>` (the update tool) for the update check. Nothing else is sent. Each has its own switch:

| Request | When | Switch |
|---|---|---|
| Update check: the release list of this project | once per start; the new version only on **Update** | **Updates › Check for updates on startup** |
| Ship data check: `manifest.json` of the latest data release, about 130 KB | once per start; `ships.zip` (about 100 KB) only on **Update** | **Ship data › Check for ship data updates on startup** |
| Ship holograms: one file per ship, about 0.3 MB | when you pick a ship while a hologram look is on | **Ship view › Download ship holograms** ([more](Ships-and-cargo-grids#ship-holograms)) |

With a switch off, CargoPlan makes no such request on its own; **Check now** still asks once when you click it. Without
a network CargoPlan works as before.

## When an update fails

The bottom line says `Update failed · <reason>` with **Retry**. Your current version keeps running.

| Reason | What to do |
|---|---|
| `no network` | Check your connection, then **Retry**. Nothing was changed. |
| `cancelled` | You said No when Windows asked for administrator rights (the folder is below `Program Files`). **Retry** asks again without downloading again; or move the CargoPlan folder somewhere you can write to. |
| `folder not writable` | CargoPlan runs as administrator and still can't write its folder. Move the folder somewhere you can write to, or download the new ZIP by hand. |
| `see cargoplan.log` | Something else, for example GitHub's limit or a broken release. **Retry** later; if it stays, [report a bug](Troubleshooting#report-a-bug). |

## A folder below Program Files

CargoPlan can update a folder you can't write to, but Windows asks for administrator rights for the swap. After the swap
CargoPlan runs as before, not as administrator. Say No and the old version starts again with `Update failed ·
cancelled`. The downloaded version then waits in `%LocalAppData%\CargoPlan\packages`. Simpler: extract CargoPlan to a
folder of your own, such as `Documents`.

## Size

The first update after you extracted a ZIP downloads the whole version, about 90 MB. After that, a small update package
is enough if you are exactly one version behind; otherwise CargoPlan downloads the whole version again. The update from
v0.8.0 to v0.9.0 is larger once, about 8 MB: the VR mode brings a Windows component along.

## Ship data

The ships CargoPlan knows come as data releases of their own, from
[sc-cargoplan-shipdata](https://github.com/MRiediger/sc-cargoplan-shipdata), rebuilt once a month
([Ships and cargo grids › Ship data updates](Ships-and-cargo-grids#ship-data-updates)). The ZIP brings the data of its
day; newer ones come like a new version:

- Once per start, after the update check, CargoPlan asks for the latest data release. If it is newer than yours, a
  second bottom line says `Ship data update available · 2026.12`, below the update line when both come.
- **Update:** `Downloading ship data`, then `Ship data updated · restarting`. CargoPlan restarts with the new ships;
  plan, ticks and view stay. No administrator prompt: the data go to `%LocalAppData%\SC-CargoPlan\ships`.
- **Skip this version** hides that data release; a newer one is offered again.
- A data release made for a newer CargoPlan isn't offered; instead the overlay says
  `Ship data 2026.12 needs an app update`. Update CargoPlan first.
- Downloaded ship data that can't be read never stop CargoPlan: it says
  `Downloaded ship data 2026.12 not loaded – using the built-in 2026.11.1.` and runs on the data in its ZIP.

In the settings, section **Ship data** ([Preferences › Ship data](Preferences#ship-data)): **Check now** says
`Up to date · 2026.11.1`, `Ship data update available: 2026.12`, `2026.12 is skipped` or
`Check failed · see cargoplan.log`.

When a ship data update fails, the line says `Ship data update failed · <reason>` with **Retry**; your ship data stay
as they were.

| Reason | What to do |
|---|---|
| `no network` | Check your connection, then **Retry**. |
| `download damaged` | A file didn't match its checksum. **Retry**; if it stays, [report a bug](Troubleshooting#report-a-bug). |
| `folder not writable` | `%LocalAppData%\SC-CargoPlan` can't be written. Check its permissions or your virus scanner. |
| `see cargoplan.log` | Something else. **Retry** later; if it stays, [report a bug](Troubleshooting#report-a-bug). |

## For bug reports

- `%LocalAppData%\SC-CargoPlan\cargoplan.log`: CargoPlan's own log, with a line for each check and the update tool's
  lines marked `Velopack:`.
- `%LocalAppData%\velopack\velopack_CargoPlan.log`: the log of Velopack, the update tool. Only this one has the swap
  itself (administrator prompt, why it failed).

Attach both to a [bug report](Troubleshooting#report-a-bug) and say which version you updated from.

For developers: trying an update without a release, the release files and the update feed:
[docs/update-testing.md](https://github.com/MRiediger/sc-cargoplan/blob/main/docs/update-testing.md).
