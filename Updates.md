From v0.5.0 on, SC-CargoPlan updates itself from its GitHub releases. Coming from v0.4.0 or older, get v0.5.0 by hand
once: [Installation › Coming from v0.4.0](Installation-and-first-start#coming-from-v040-or-older).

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

One request per check to the release list of this project on GitHub. Nothing about you or your PC is sent. With
**Check for updates on startup** off, CargoPlan makes no request until you click **Check now**. The other network access,
ship holograms, has its own switch: [Ships and cargo grids](Ships-and-cargo-grids#ship-holograms).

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
is enough if you are exactly one version behind; otherwise CargoPlan downloads the whole version again.

## For bug reports

- `%LocalAppData%\SC-CargoPlan\cargoplan.log`: CargoPlan's own log, with a line for each check and the update tool's
  lines marked `Velopack:`.
- `%LocalAppData%\velopack\velopack_CargoPlan.log`: the log of Velopack, the update tool. Only this one has the swap
  itself (administrator prompt, why it failed).

Attach both to a [bug report](Troubleshooting#report-a-bug) and say which version you updated from.

For developers: trying an update without a release, the release files and the update feed:
[docs/update-testing.md](https://github.com/MRiediger/sc-cargoplan/blob/main/docs/update-testing.md).
