# Installing OZFA Disk Control

There are two editions. They are built from one publish of the same code and behave identically;
the only difference is where they keep their data.

| | Installer | Portable |
| --- | --- | --- |
| File | `OZFA-Disk-Control-v3.2.0-Setup.exe` | `OZFA-Disk-Control-v3.2.0-Portable.zip` |
| Installs to | `C:\Program Files\OZFA Disk Control` | wherever you unzip it |
| Data, settings and logs | `%LOCALAPPDATA%\OZFA\DiskControl` | `Data\` beside the executable |
| Start Menu and uninstall entry | yes | no |
| Leaves anything behind | data folder above | nothing |
| .NET prerequisite | none | none |

Both are self-contained: the .NET runtime is inside the download, so nothing has to be installed
first. That is deliberate — this is a tool you reach for on a machine that is already in trouble.

## Requirements

- Windows 10 version 2004 (build 19041) or later, or Windows 11. 64-bit.
- No .NET installation required.
- Administrator rights to read health data and to use the disk tools. See [Health data](#health-data).

## Installer

1. Run `OZFA-Disk-Control-v3.2.0-Setup.exe`.
2. Windows SmartScreen may warn that the publisher is unrecognised — the release is not
   code-signed. Choose **More info → Run anyway** if you are satisfied the download is genuine;
   the checksums are published with the release.
3. Accept the licence and choose a location. The default installs for every user on the machine
   and needs administrator rights; if you do not have them, the privileges dialog lets you
   install into your own profile instead.
4. Optional tasks:
   - **Desktop shortcut.**
   - **Start when I sign in to Windows.** This writes the same registry entry the application's
     own Settings page manages, so the two always agree, and it is removed when you uninstall.
   - **The shared library server.** Only needed if this machine will host the optional shared
     library for other workstations. See [the README](../README.md#running-the-server).

### Upgrading an existing installation

Close OZFA Disk Control completely (including the notification-area process), then run the new setup over the existing installation using the same install scope and location. Do not uninstall the old version or delete the data folder. Back up your data first. Portable users should keep the existing `Data` folder, including `access.json`, and replace only the program files while the application is closed.

Existing licences remain compatible; no new request is needed solely because of this update.

### Uninstalling

Use **Settings → Apps → Installed apps → OZFA Disk Control**, or the Start Menu entry.

Uninstalling removes the program, the shortcuts and — when the account running the uninstaller is
the one the entry was written for, which is the usual case — the sign-in entry. If it survives,
remove it from **Task Manager → Startup apps**; it is listed as *OZFA Disk Control*. It **does
not** remove your history database, settings or logs — a diagnostics tool should not silently destroy the
record of every disk it has ever seen. To remove those as well, delete:

```text
%LOCALAPPDATA%\OZFA\DiskControl
```

## Portable

1. Unzip `OZFA-Disk-Control-v3.2.0-Portable.zip` anywhere — a USB stick, a technician's folder, a
   network share you have write access to.
2. Run `OzfaDiskControl.exe`.

Everything it writes goes into the `Data` folder beside the executable. Nothing is written to the
registry, nothing is installed, and nothing is left on the machine you ran it on.

The window caption, the About page and the status bar all say **Portable** so you can tell at a
glance which edition you are looking at when both are open on one machine. They keep separate
databases and can run side by side.

Two things behave differently in the portable edition, both on purpose:

- **Start with Windows is refused when the folder is on removable or network storage**, with the
  reason shown next to the setting. Registering it would produce a Windows error at every sign-in
  for as long as the stick is somewhere else.
- **If the folder cannot be written to** — a read-only share, a write-protected stick — the
  application falls back to the per-user location and says so on the Settings page rather than
  quietly behaving like the installed edition.

## Running it

Windows gives a drive's health data to administrators only, so the application asks for those rights when it
starts. Decline and it still discovers disks, shows partitions, records history and produces reports; health,
SMART, tests and disk operations wait for the rights, and the pages that need them offer to restart with
them. The status bar says **Read-only** when it is not elevated.

## Tools that open on request

Repair bad sectors, erase weak areas, secure erase, overwrite and burn-in are locked at first. They are free:
choose one on the **Tools** page, press **Ask for access**, and say who you are and for how long you need them.
When KLOWZY has said yes they open by themselves. If you were given a code, enter it under **Settings → Access**.
A computer without the internet can save the request as a file and take the answer as a file; the window and
the same settings page lead through it.

*Erase weak areas* also opens the places of bad sectors, in the drive's report and on every page that lists
them. Until then the program says what is wrong and how often, and that the places are left out.

The tools open for one computer, or, for a portable copy, for the USB stick it is on. Keep `access.json` in the
data folder when you move or restore it. After Windows is installed again on the same computer, ask once more:
the computer is recognised, and what is open for it opens again at once.

## Closing and the notification area

Closing the window puts OZFA Disk Control in the notification area rather than ending it, so
history capture, alerting, temperature events, hot-plug detection and the shared-library queue
keep running. Double-click the icon to bring the window back; its right-click menu has **Open**,
**Rescan disks**, the current monitoring status, and **Exit**, which stops the application
properly.

If you would rather the close button ended the application, turn off **Keep running in the
notification area** under **Settings → Application**.

Only one copy runs at a time per data folder. Starting it again brings the running one to the
front instead of launching a second copy.

## Health data

OZFA Disk Control reads health from the drives themselves. **No other program is needed.** It works for
SATA drives, NVMe drives, and drives in USB docks and enclosures that pass the drive's data on.

Windows gives a drive's health data to administrators only, so the application asks for administrator
rights when it starts. If they are declined it still runs, and the Overview page offers *Read as
administrator*. The prompt can be switched off under **Settings › Application**.

If a drive in a dock shows no health, the dock most likely does not pass it on; try a SATA port or another
dock. The **Diagnostics** page shows how each device was reached and what it answered.

**Optional:** if Hard Disk Sentinel is running on the same machine with *Report status to WMI* enabled, a
drive the engine cannot reach shows what Sentinel publishes for it. It is a separate commercial product,
neither bundled nor required. Reports it saved can be dropped on the **Library** page, and each drive's
earlier readings become its history.
