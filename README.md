<div align="center">

<img src="docs/images/brand-logo.png" width="520" alt="OZFA Disk Control" />

**Professional disk diagnostics, history and management for Windows technicians.**

Version 3.2.0 · English, Turkish and Arabic · Windows 10 20H1 or later, 64-bit · No .NET installation required

Published installers and checksums are available as GitHub Release assets in this repository.

</div>

---

![The Overview page](docs/images/overview-light.png)

OZFA Disk Control is a desktop workstation for people who work with disks: HDDs, SSDs, NVMe
drives, USB storage, and disks being prepared for CCTV and NVR duty. It asks each drive itself, with
its own engine, through a SATA port, an M.2 slot or a USB dock. It identifies every device properly
rather than by drive letter, explains its condition, remembers what it has seen over time,
tests it — reading by default, writing only after a confirmation — takes it from intake
to a verdict, prepares or erases it when you ask, and refuses to touch anything it cannot positively
identify.

It is dense on purpose. Health, temperature, protection status and capacity are visible for every
attached device at once, and the pages behind them are one press away.

> **This repository holds releases only.** OZFA Disk Control is proprietary software and its
> source code is not published. Downloads, release notes, checksums and the documentation below
> are what lives here.

| | |
| --- | --- |
| ![SMART](docs/images/smart-dark.png) | ![History](docs/images/history-dark.png) |
| **S.M.A.R.T.** — every attribute with its raw value, what it means and where it has been going. | **History** — what a disk has done over time, and what changed between two inspections. |
| ![Sector repair](docs/images/repair-dark.png) | ![Tools](docs/images/tools-light.png) |
| **Sector repair** — live, with a Stop button that is always in reach. | **Disk tools** — pick a tool, confirm once with a button that names the disk. Five of them open on request. |
| ![Library](docs/images/library-dark.png) | ![Arabic](docs/images/overview-arabic.png) |
| **Library** — every drive ever seen, with the readings of imported Hard Disk Sentinel reports. | **In your language** — English, Turkish and Arabic. |

*The drives in these pictures are simulated.*

## What it does

- **Finds and identifies** every physical disk — model, serial, firmware, bus, capacity, logical
  and physical sector size — and keeps that identity stable across ports, renumbering and
  reconnection.
- **Reads condition from the drive itself**, with no other program installed: health,
  temperature, power-on time, lifetime writes, sector counters, the full SMART table, and the drive's
  own error, self-test, statistics and pending-defect logs. SATA and NVMe, on the board or in a dock.
- **Explains the score**: every point a drive is short of 100 is named, with what it
  means and what to do next. A good score lists what was checked and found in order.
- **Repairs unreadable sectors** *(not yet hardware validated)*: finds them, saves what can
  still be read, rewrites only what cannot, and proves each one on the media.
- **Erases weak areas** *(not yet hardware validated)*: shows the drive's sector list and writes zeros a
  few gigabytes around every address in it, in one run, so the drive clears or replaces the weak sectors
  nearby as well.
- **Opens its strongest tools on request**: repair, weak area erase, secure erase, overwrite and burn-in are
  locked until KLOWZY opens them for a computer. They are free, and the request is sent from inside the
  program. See [Tools that open on request](#tools-that-open-on-request).
- **Remembers**: event-driven history per device, a searchable library of every disk the
  installation has ever seen, and a "what changed" comparison between any two inspections.
- **Takes your old records with it**: drop Hard Disk Sentinel reports, single files,
  folders or zips, on the Library page, and each drive's earlier readings become its history.
- **Warns**: provider-neutral alerting with thresholds you set, duplicate suppression, and
  Windows notifications, organized by disk so one drive's alerts are one click away.
- **Tests, without writing**: quick check, read/verify, a full surface scan with a response-time
  block map, and a sequential read benchmark with temperature measured either side.
- **Burn-in and counterfeit detection** *(not yet hardware validated)*: a write-verify
  burn-in that writes every block with the patterns you choose and reads every block back; a fast,
  sampled capacity check for USB sticks and cards that report more space than they have; and
  position-tagged sectors that name the address a wrongly-returned block came from, so a counterfeit
  is found and its real size estimated. Live progress, throughput, time left and a block map while
  it runs; every failed range, the coverage and a five-word verdict afterwards. Nothing is ever
  passed on the strength of a write that returned success.
- **Overwrite erase** *(not yet hardware validated)*: zeros, ones or a seeded random
  pattern over every block, with a full read-back, for drives whose firmware erase is unavailable.
  Its record says plainly what an overwrite cannot reach — remapped sectors, and on SSDs and flash
  the over-provisioned areas — and never calls it a purge.
- **Runs the job**: a Jobs page per ticket, with the drives attached to it and everything recorded
  about them as one timeline; an active job whose ticket is stamped on new work; a technician
  report and a plainer customer report; and printable drive labels with a QR code that finds the
  drive's record again. Named bays for the ports on your bench, saved test profiles (Quick Check,
  CCTV Intake, CCTV Qualification, Resale Readiness, Flash Authenticity, and your own), and optional
  read-only intake of drives plugged into a bay while a job is active.
- **Takes a drive from intake to a verdict**: give a job a profile and every drive on it is
  qualified stage by stage — identify, inspect, read tests, the destructive stage the profile calls
  for, verdict — as *Pass*, *Warning*, *Fail*, *Incomplete* or *Not assessed*. A burn-in or erase the
  profile requires is only ever opened on the Tools page for one drive, where it is reviewed and
  confirmed; no profile or intake can start one.
- **Explains the device**: a Device page with the chain of devices between the disk and the
  computer, the negotiated USB speed and whether UASP is in use, capacity figures that expose a
  Host Protected Area, a configuration overlay or a 2 TiB bridge limit, plain-language findings
  for offline, read-only, zero-size and unreadable disks, and Locate Drive to flash the right
  drive's activity light.
- **Speaks your language**: English, Turkish or Arabic, chosen beside the theme button. Reports, saved
  records and SMART attribute names stay in English.
- **Runs the drive's own self-tests**: SMART short and extended on SATA drives, Device Self-test on
  NVMe drives, with the result taken from the drive's own log.
- **Reads the direction of travel**: what the stored inspections say about how health and the
  sector counters have moved, kept separate from what they are now, and never extrapolated into a
  prediction.
- **Prepares disks**: initialize, GPT/MBR, create and delete partitions, drive letters, volume
  labels, online/offline and quick format — each one planned, checked against the safety rules
  and confirmed before it runs, with an extra warning when the drive is failing and an audit entry that
  survives the application being closed part-way. Anything running shows a Stop button; a firmware
  erase, which cannot be stopped, says so instead.
- **Formats a whole disk in one confirmation**: right-click a device, read one window that names it and
  lists every partition it will destroy, press *Format Disk 2*. All partitions are removed, one is
  created across the whole disk and formatted the way Settings says. The device is still refused when
  Windows depends on it, still re-identified immediately before every write, and the run still stops if
  the disk has been unplugged or swapped for another one.
- **Manages disks where you look at them**: right-click menus on devices and on partitions, each
  entry enabled only where it is valid and disabled with the reason on hover rather than hidden; a
  Partitions page that accounts for the whole device, unallocated space included, as a summary
  line, a proportional map and a table; and a read-only Properties window carrying every
  identifier the application holds.
- **Firmware erase**: ATA Secure Erase, ATA Enhanced Secure Erase, NVMe Sanitize and NVMe Format,
  offered only where the drive reports support and can accept the command now, one disk at a time,
  and checked afterwards — the drive re-identified, its own erase state read back, the partition
  table looked for and sampled blocks compared with what they held before. Every erase gets a
  printable record that states what was checked and what none of it can prove.
- **Drive capabilities**: what each drive supports and what state it is in — protocol, path,
  SMART, TRIM, ATA Security (frozen, locked, password), sanitize and format support — read from the
  drive with queries that cannot change it, with every "no" explained. Diagnostics adds a
  troubleshooting report that says, per drive, why SMART, identity or an erase is unavailable
  through a particular USB bridge.
- **Reports**: a technician report per device as PDF, JSON or CSV, or copied from the page as text.
- **Keeps its records safe**: automatic, checked backups of the history, export and a guarded
  restore, erase records sealed into a tamper-evident chain, and settings that move between
  workstations.
- **Shares, optionally**: a local-first shared library across your own LAN, off by default.
- **Keeps working when the window is closed**, monitoring from the notification area.

## Download and install

Two editions are published with each release. They are built from one publish of the same code and
behave identically; the only difference is where they keep their data.

| | |
| --- | --- |
| **`OZFA-Disk-Control-v3.2.0-Setup.exe`** | Normal Windows installation: Start Menu entry, uninstall entry, optional desktop shortcut, optional sign-in start. Data lives under `%LOCALAPPDATA%\OZFA\DiskControl`. |
| **`OZFA-Disk-Control-v3.2.0-Portable.zip`** | Unzip and run. Data, settings and logs live in a `Data` folder beside the executable, so the whole installation travels with the folder and leaves nothing behind. |

Both are self-contained — the .NET runtime is inside the download. That is deliberate: this is a
tool you reach for on a machine that is already in trouble, and "install the .NET Desktop Runtime
first" is a poor first instruction.

Full instructions, including how to uninstall and what is left behind, are in
**[docs/INSTALL.md](docs/INSTALL.md)**.

### Verify your download

`SHA256SUMS.txt` is attached to every release. On Windows:

```powershell
Get-FileHash .\OZFA-Disk-Control-v3.2.0-Setup.exe -Algorithm SHA256
```

Compare the result with the line for that file in `SHA256SUMS.txt`. From 1.4.0 the file also works
with `sha256sum -c SHA256SUMS.txt` on Linux or Git Bash.

The release is **not code-signed**, so Windows SmartScreen will warn that the publisher is
unrecognised. Verify the checksum, then choose **More info → Run anyway**.

## Health data

Health comes from the drive, read by OZFA Disk Control's own engine. **No other program is needed.**

It reaches SATA drives on a motherboard port, NVMe drives in an M.2 slot, and drives in USB docks and
enclosures: SATA drives through the SAT standard that most docks pass on, NVMe drives through the
bridges of JMicron, ASMedia and Realtek. A dock that passes nothing on is listed as Windows sees it,
and the page says why there is no reading.

Windows hands a drive's health data to administrators only, so the application asks for those rights
when it starts. Decline, or switch that off in Settings, and everything except health and the disk
tools works as before.

**A drive in a dock is shown by its own name.** Its own model and serial number replace the dock's in the
list, the Library, the history and the reports, and the drive is asked again before every write. A
reading is never carried over to the drive that takes its place.

**The score** was fitted on 3,247 readings of workshop hard disks and checked against 3,985 readings that
had played no part in the fit. There it falls in the same severity band as an established commercial tool
93 % of the time, and within one band 99.7 % of the time. No solid-state drive was among them; the flash
and NVMe rules follow what the specifications define the fields to mean.

**Hard Disk Sentinel is optional.** If it is running with *Report status to WMI* enabled, a drive the
engine cannot reach shows what Sentinel publishes for it. It is a separate commercial product by a
different author and is neither bundled nor required.

The engine was developed against simulated drives and has **not yet been verified on real hardware**. It
can only read, so the worst it can do is show nothing. If a drive shows no health, **Why no health data?**
on its Overview saves a diagnostic archive, with serial numbers and names replaced by placeholders.

## Tools that open on request

Five tools can do the most harm in unpractised hands, so a download does not come with them open:

| Tool | On the Tools page under |
| --- | --- |
| Secure erase | *Erase for good* |
| Overwrite | *Erase for good* |
| Repair bad sectors | *Test and repair* |
| Erase weak areas | *Test and repair* |
| Burn-in test | *Test and repair* |

Everything else works without asking. Nothing is sold: there is no price, no account and no trial.

**The places of bad sectors.** A drive with bad sectors names some of them, and a test finds more. Where they are
on the drive is part of *Erase weak areas*, which lists them on the Tools page, and everything else that would
name one opens with the same tool: the list in the report, the drive's error log on Overview, the results of
tests and tools, their history, and the records of write tests and erases. Until then the same lists say what is
wrong and how often, and that the places are left out. In a report that holds for the page, for what is copied,
and for the PDF, JSON and CSV files. Counters, results and the picture of the surface are everybody's.

**Asking.** A locked tool has a lock on its tile, and **Ask for access** where its button would be. The window
asks for a name, a way to reach the person, what the tools are for, for how long (a week, a month, a year,
without an end), which tools, and a message if they like. *What will be sent* lists every value before it is
sent. KLOWZY reads each request; when the answer is yes, the tools open by themselves and Windows says so.
**Settings → Access** shows where things stand, until when the tools are open, and the device code.

**With a code.** KLOWZY can give somebody a code of twelve characters. **Settings → Access → Enter a code** takes
it. It works once, for one computer, and needs the internet at that moment.

**Without the internet.** The request can be saved as a file and sent from another device. The answer comes
back as a text or a file and is entered in the same place as a code.

**What holds the lock.** An answer is a licence for one device: which tools, and until when, signed with a key
that exists only on KLOWZY's own computer. The program can check a signature and cannot make one. A run that
has begun to write is finished even if the licence ends meanwhile.

**Which device.** An installed copy belongs to its computer. A portable copy on a USB stick belongs to the
stick, so a technician's tools come along to every computer it is put into. The device is recognised by a
one-way hash of its serial number, made for this program alone; the number itself is not sent.

**Ending.** A licence can have an end, and KLOWZY can withdraw one; the program learns of that when it is next
online. Setting the clock back does not make a licence last longer: the tools close until the clock is right.

## Safety

This application can destroy data. Everything below is enforced in code and covered by tests:

- The Windows **system and boot disk is never a destructive target**.
- **Anything the running Windows depends on is protected**, wherever it lives: the volume Windows
  is running from, the system partition the firmware booted, an active page file or hibernation
  file, and the recovery partition Windows itself names. No confirmation unlocks them.
- **A disk is not protected merely for looking like a system disk.** An old Windows installation, a
  Microsoft Reserved Partition, an old EFI or recovery partition from another computer — none of
  those is anything this machine uses, and a secondary disk carrying them can be erased after an
  explicit confirmation. What they earn is a warning naming exactly what is about to be destroyed.
- **A drive letter alone never selects a target.** Identity is resolved to a physical device.
- Every destructive plan is **shown in full** — model, serial, capacity, physical disk number and
  the affected partitions — and **confirmed explicitly** before anything is written, with one button
  that names the action and the disk it acts on: *Format Disk 2*, *Erase Disk 3*. Nothing is typed, and
  every check listed here applies whatever is confirmed.
- **A drive in a dock is identified by itself, not by the dock.** Many docks give one serial number to
  every drive they hold, so the drive is asked for its own, again at the moment of writing. A drive that
  does not answer is not written to.
- **A repair writes only to sectors that will not read**, and to none of them unless a sector known to be
  good has just been read: a dock that stops answering is never mistaken for a bad drive.
- **An erase of weak areas is destructive and says so.** The confirmation gives how much is erased, names
  the partitions it reaches, and says when the partition table is inside one of the areas. Nothing outside
  the areas is written.
- **A locked tool is never reported as protection.** *This tool opens on request* is about who may use the
  tool and says nothing about the disk. Opening a tool skips none of the checks on this list.
- The target is **re-checked against the device immediately before execution, and again before
  every step that writes**, including whether the running Windows has come to depend on it since
  the plan was built. An operation follows the device, not the disk number it had when the plan was
  reviewed — Windows reassigns those whenever anything is plugged in. A device pulled out mid-run,
  replaced at the same number, or a device list that could not be read all stop the run where it
  is.
- **An ambiguous identity fails closed**, never open.
- **Needing administrator rights is never reported as protection.** It is a separate state with its
  own way out — *Continue as administrator* restarts the application elevated and reopens the same
  device, then asks for the plan to be built and confirmed again against a fresh scan. The
  application asks for the rights when it starts, because reading health needs them; Settings switches
  that off.
- **A firmware erase runs on one disk at a time**, re-reads the drive's security and sanitize state
  immediately before the command and refuses on any change, is never sent through a USB bridge,
  and never unlocks, bypasses or removes a password it did not set. A command that returned is not
  reported as an erased drive: what was checked afterwards, and what each check found, is recorded.
- **Encryption is stated, never assumed.** Before a plan destroys partitions, their BitLocker
  state is read; an encrypted or locked partition gets a warning, and one whose state Windows would
  not report gets *encryption unknown* — never "not encrypted".
- **A USB stick or card with no serial number stays refused** until it is unplugged and plugged back
  in while the Tools page watches. Only that exact device coming back, with nothing else changing,
  allows destructive work on it, for 30 minutes and with a warning.
- **The write engine can only be reached through a confirmed plan.** A disk is opened for writing
  only against a single-use authorization issued for one step, immediately after the target was
  re-verified. Every volume on the disk is locked and dismounted first, the opened device is checked
  once more for its disk number, exact capacity and serial, and it is re-identified every 30 seconds
  while the run is under way: a swap, a renumbering, a disconnect, or a check that cannot be made
  stops the run. One erase or write run at a time, never queued.
- **Intake only reads.** Automation in a named bay runs read-only checks, has no way to write, and never
  touches a drive that was already plugged in when the application started.
- The shared library **only ever receives records**. Nothing on a network can start an operation,
  run a test or reach a disk on this machine.

> ### ⚠ Real destructive execution is not yet verified on hardware
>
> The planner, the safety checks and the confirmation are complete and covered by tests, including every
> refusal formatting a disk and the firmware erase can produce. A **real
> format, repartition, firmware erase, write-engine run or sector repair has so far only been executed
> against test backends and simulated drives**, because no disposable disk was available during
> development — no Secure Erase, Sanitize or Format command has been sent to a drive, and **no block
> has been written to a real drive by the write engine** (burn-in, capacity check, overwrite, repair, weak area erase).
> The application says so in the confirmation, and every erase and write-test record says so too. Treat
> a real run as unproven, and use a disk you can afford to lose. **Check these tools on this hardware**,
> on the Tools page, walks through proving each workflow on a disk you declare disposable, and keeps a
> record of what was actually tested.
>
> The 1.2 protection rules themselves were checked against real hardware: the system and boot disk
> is refused with its dependencies named, and a secondary disk carrying a leftover Microsoft
> Reserved Partition and a mounted volume is allowed with a warning naming both.

## Privacy

**Nothing about your disks ever leaves your machine, and nothing about you does unless you write it down and
send it.** There is no telemetry, no analytics and no crash reporting.

There are exactly three outbound connections the application can ever make:

- **The update check**, to this repository's public releases feed. This one **is on by default** —
  shortly after start-up, and once a day after that. The request carries the running version
  number and nothing else: no machine name, no user name, no identifier of any kind, and nothing
  whatsoever about your disks. It reads a version number and stops there; it **cannot download an
  update, cannot install one, and cannot run anything**. Opening a release happens in your own
  browser. Turn it off entirely in Settings → Updates; everything else works with no network at
  all. The **Stable** channel is the default and never offers a pre-release; **Beta** is opt-in.
- **The shared library**, to a server address you type in yourself. Off by default.
- **KLOWZY's website, for the [tools that open on request](#tools-that-open-on-request)**, and only once you
  ask for them. The request carries what you wrote in its window, the program's version, edition and language,
  the version of Windows, and a code that stands for this computer; the window lists all of it before you press
  Send. After that the program connects when you enter a code or press *Check now*. In version 3.2.0 it
  also checks waiting requests and checks active licences once per minute while the application is in the foreground.
  Automatic Access checks pause when minimized, hidden or in the background. Overdue checks resume on return.
  The checks carry only the device code, the program's version and the licence's number. If you never ask, it never connects. What happens to a request is described at
  [klowzy.com/ozfa-disk-control/privacy](https://klowzy.com/ozfa-disk-control/privacy).

Everything the application records — disk identities, inspections, SMART snapshots, alerts, test
results, jobs and the disk-operation audit trail — is stored locally in a SQLite database, under
your user profile for the installed edition and beside the executable for the portable one, and
its backups are kept in a folder beside it. A drive label's QR code holds only the drive's Library
reference and its serial number. An exported settings file contains no machine name, no access
token and no history.

## Documentation

- [Installing and uninstalling](docs/INSTALL.md) — both editions, and what is left behind.
- [Portable edition read-me](docs/PORTABLE.md).
- [Changelog](CHANGELOG.md).
- [Third-party notices](THIRD-PARTY-NOTICES.md) — every library that ships, and its licence.
- [Licence](LICENSE) — proprietary end user licence agreement.

## Licence

OZFA Disk Control is **proprietary software**. It is not open source and its source code is not
published. The compiled application is licensed for personal use and for the internal business use
of your organisation, including commercial repair work; redistribution and resale are not
permitted. See [LICENSE](LICENSE).

Developed by **KLOWZY**.
