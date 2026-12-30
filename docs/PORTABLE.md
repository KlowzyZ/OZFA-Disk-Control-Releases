# OZFA Disk Control — Portable edition

Professional disk diagnostics, history and management. Nothing to install.

## Start here

1. Run **`OzfaDiskControl.exe`** from this folder.
2. That is all.

Everything the application writes — its database, your settings, its logs — goes into the
**`Data`** folder beside the executable. Nothing is written to the registry, nothing is
installed, and nothing is left behind on the machines you run it on. Copy this folder to another
stick and your entire history goes with it.

The file `portable.marker` in this folder is what selects this behaviour. Deleting it makes the
application store its data under `%LOCALAPPDATA%\OZFA\DiskControl` instead, like an installed
copy. The `Data` folder is left where it is if you do.

## What it does without anything else installed

- Finds every physical disk and identifies it properly — model, serial, firmware, bus, capacity,
  sector sizes — rather than by drive letter.
- Reads each drive's health itself: SMART, NVMe health and the drive's own logs, in a dock too.
- Shows partitions, volumes, capacity and what is protected.
- Runs read-only tests: a quick check, a full surface scan with a block map, and a sequential
  read benchmark.
- Records history, raises alerts, and produces technician reports as PDF, JSON or CSV.
- Formats, partitions, repairs and erases disks, after checking them against the safety rules.
- Speaks English, Turkish and Arabic: the button beside the theme changes the language.

## What needs something else

**Health data and disk operations need administrator rights.** Windows gives a drive's SMART and NVMe
data to administrators only, so the application asks for those rights when it starts. No other program is
needed. Decline and it still runs; the pages that need more offer to restart with the rights.

The status bar says which you have.

**Five tools open on request**: repair bad sectors, erase weak areas, secure erase, overwrite and burn-in. They
are free. Press **Ask for access** on the Tools page, or enter a code under **Settings → Access**. They open for
the USB stick this folder is on, so they come along to every computer you put it into. On an ordinary disk they
open for that computer only.

## Things worth knowing

- **Closing the window does not stop it.** It goes to the notification area and keeps monitoring.
  Its right-click menu has Open, Rescan disks and Exit. Turn this off under
  **Settings → Application** if you would rather the close button quit.
- **Start with Windows is refused from a USB stick**, with the reason shown beside the setting.
  It would fail at every sign-in when the stick was elsewhere.
- **If this folder is read-only** the application falls back to storing data under your user
  profile and says so on the Settings page. It will not pretend to be portable when it is not.
- **One copy at a time per folder.** An installed copy and this one keep separate databases and
  can run side by side; the window caption says which is which.

## Safety

This application can destroy data. It refuses the disk Windows is running from
and everything else the running Windows depends on, never selects a target by drive letter alone,
shows the full identity of the device before acting, requires explicit confirmation, and
re-checks the device immediately before execution.

**Real destructive execution has not yet been verified against hardware.** The planner, the
safety checks and the confirmation are complete and tested; a real format or repartition has so far
only been run against a test backend. Use a disk you can afford to lose.

---

`READ-ME-FIRST.md` · OZFA Disk Control · KLOWZY · see `LICENSE` and
`THIRD-PARTY-NOTICES.md`
