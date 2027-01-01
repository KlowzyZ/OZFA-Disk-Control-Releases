# Changelog

## 3.2.0 — 2027-01-02

- Support licences approved by the owner's authorized KLOWZY Command Center companion, as well as existing licences.
- Check active licences once per minute while OZFA is in the foreground. Pause automatic access checks when the application is minimized, hidden or in the background, and resume overdue checks when it returns.
- Existing licences, settings and history remain compatible with an in-place installer upgrade. For portable copies, keep the existing `Data` folder.
- Offline licences continue to work until expiry, subject to the existing licence rules; remote withdrawal is detected on a successful subsequent check.
- No change to disk operations. The previous real-hardware validation limitations still apply.

## 3.1.0 — 2026-12-31

Weak sectors can be cleared the way technicians clear them by hand, a report can be copied without
saving it first, and the five strongest tools now open on request.

**NOT YET HARDWARE VALIDATED.** The new tool was developed against simulated drives and has not written to a
real one. It destroys data in the areas it erases, so try it first on a drive that may be lost.

### Added

- **Erase weak areas**, on the Tools page under *Test and repair*. It shows the drive's sector list and
  erases from 3 GB before to 3 GB after every address in it, all in one run, then reads the areas back and
  writes again whatever did not take. 1, 5 and 10 GB can be chosen instead. The confirmation says how much is
  erased, which partitions it reaches, and whether the partition table is among it. The result compares the
  drive's own counters before and after.
- **Five tools open on request**: repair bad sectors, erase weak areas, secure erase, overwrite and burn-in. They
  stay free. Ask for them from inside the program, on the Tools page: say who you are, what for, and for how
  long, and see everything that is sent before it is sent. When KLOWZY has said yes they open by themselves. A
  code works too, and a computer without the internet can ask and be answered with a file. Everything else in
  the program is open as before.
- **Settings → Access**: what is open and until when, the state of a request, and the device code.
- **The report can be selected and copied**: any part of it with the mouse, or all of it with *Copy all*.
- **The sector list in the report**, with the place of each address on the drive.
- **Where the bad sectors are opens together with *Erase weak areas***, in the report and on every page that would
  name an address: the drive's error log on Overview, the results of the tests and tools, the history and the
  records of write tests and erases. Until then the same lists say what is wrong and how often, say that the
  places are left out, and offer to ask for them. What is on the screen fills itself in when the answer comes.

### Changed

- **The first run is light and fills the screen.** Dark is one press away on the top bar. A program that was
  used before keeps the theme and the window it was left with.
- **The Report button** is in the drive's header, beside the protection badge, instead of on the top bar.
  Ctrl+R still works.
- **The repair carries on when a drive drops a write from its cache.** Some drives accept a write to a bad
  sector and only fail when the cache is written out. That used to end the run; now the sector is written
  again and the read-back decides.
- **Overview offers a repair only while the drive's counters call for one.** It used to go on offering it
  because the drive's error log still named the old addresses.
- **The program can connect to klowzy.com**, for the tools above and only after somebody has asked for them.
  Nothing about the drives is ever sent. The README lists what is, and when.

### Fixed

- **A window that filled the screen came back small** from the notification area when it had been minimized first.
- **A drive's report was half in English on the screen** in Turkish and Arabic. The files it is saved to stay in
  English.
- **Text in input fields began further in than the hint it replaced.**
- **The columns of a table stayed squeezed together beside an empty strip** after the window had been made much
  narrower.
- **Bad sectors beyond 137 GB were placed at 137 GB.** The short error log holds a limit instead of the address when
  it is too large for it. The address is now taken from the extended log, which is read further back than
  before, and the limit is never taken for a place on the drive.
- **In Arabic, counters read backwards.** *48 → 0* was laid out so that it read as *0 → 48*.

## 3.0.0 — 2026-12-28

A new face, less of it, and two more languages. The interface was redrawn from nothing: the drives stay on
the left, everything else is on one bar at the top, and the pages lost the panels nobody read. It uses less
than half the memory it did.

**NOT YET HARDWARE VALIDATED.** What 2.0.0 said still holds: the engine's reading, the repair and the write
tests were developed against simulated drives and have not been verified on a real one. Nothing in how a
disk is read or written changed in this release.

### Added

- **Turkish and Arabic**, beside English. Chosen with the button next to the theme, or in Settings. Arabic
  runs right to left. Reports, saved records and the names of SMART attributes stay in English, and a rare
  technical message may still appear in English.
- **A Stop button** on everything that can be stopped, large and red, and a second one on the bar at the
  bottom that follows a run onto every other page. A firmware erase cannot be stopped, and says so.
- **The volumes** under the drive list, with their free space.
- **Coloured icons**, and a picture for each kind of drive.

### Changed

- **Tools** is a page of tiles. Pick one, press its button, read one confirmation that names the disk, its
  serial number and what is on it, and press the button with the disk's number. The separate review and
  confirm sections are gone; every check behind them still runs.
- **Running time in days.** Above 24 hours it reads *1,100 days, 11 hours* instead of a count of hours.
- **Overview, Tests, History, Settings and About** say the same with less.
- **Memory.** On simulated drives, private memory with the window open fell from 182 to 84 MB, and with
  every page visited from 199 to 91 MB. The installed application is 23 MB smaller.
- The window no longer uses the graphics card to draw, which is part of that saving.

### Removed

- **Compare drives** and the **Bench** page. Checking drives as they arrive in a bay still works, and earlier
  sessions stay in the history.
- **The dry run button.** The confirmation shows the same steps before anything is written.
- The separate Quick Format window. *Format disk* does the same through the one confirmation.

### Fixed

- The file version of 2.0.0 said 1.9.0.0. It now follows the product version.

## 2.0.0 — 2026-12-27

OZFA Disk Control reads drives itself. Health no longer depends on Hard Disk Sentinel or on any other
program: the application has its own engine, which talks to SATA drives, NVMe drives and the drives in
USB docks. Around it, the Overview page now says what is wrong, why, and what to do; unreadable sectors
can be repaired; years of Sentinel reports can be brought along; and nothing asks for a typed phrase.

**NOT YET HARDWARE VALIDATED.** The engine and the repair were developed and tested against simulated
drives, temporary image files and the text of 7,232 saved reports. Neither has met a real drive yet. The
engine can only read, so the worst it can do is show nothing. The repair writes, so try it first on a
drive that may be lost; validation step B7 is the procedure.

### Added

- **OZFA Engine.** SMART attributes and thresholds, the drive's own failure prediction, the error,
  self-test, statistics and pending-defect logs, temperature with its recorded extremes, Seagate's FARM
  log, and the NVMe health log. SATA drives are read on a motherboard port and through docks that follow
  the SAT standard; NVMe drives in an M.2 slot and through JMicron, ASMedia and Realtek enclosures. It can
  express reads only, leaves a sleeping drive asleep, and never speaks to a drive that is erasing itself.

- **Drives in a dock by their real name.** The drive's own model and serial number replace the dock's, in
  the list, the history and the safety checks. A dock that gives every drive the same serial number no
  longer makes them look like one drive, and history already filed under the old name moves with it. The
  drive is asked again before every write. NVMe drives show the serial number on their label too, where
  Windows only repeats their unique id.

- **A health score that explains itself.** Every point short of 100 has a reason beside it, with what it
  means. A good score lists what was checked and found in order. The score was fitted on 3,247 readings of
  workshop hard disks and checked against 3,985 others: the same severity band as an established
  commercial tool 93 % of the time, within one band 99.7 % of the time.

- **Repair unreadable sectors** (Tools). Reads around the places the drive's logs and the last scan name,
  or the whole drive; saves what can still be read; rewrites only sectors that will not read; and proves
  each on the media. Nothing is written unless a sector known to be good has just been read, so a dock
  that stops answering is never mistaken for a failing drive.

- **Import Hard Disk Sentinel reports** (Library). Files, folders and zip archives, chosen or dropped.
  Every drive's earlier readings become its history and trend, and dropping the same folder again adds
  only what is new.

- **S.M.A.R.T. in plain words.** The selected attribute is explained, its value given with a unit, and its
  stored readings charted, imported ones included.

- **Self-tests in docks** that pass ATA commands on, once the drive has said which one it is.

### Changed

- **Confirmation is one button.** It names the action and the disk, *Format Disk 2*, beside the model,
  serial number and capacity. The typed phrase, the tick boxes and the confirmation-level setting are
  gone. *Dry run* is a button of its own. What protects the wrong disk is unchanged: the running Windows'
  disks are refused, and the target is identified again before the run and before every write.

- **Overview** is rebuilt around the verdict: the score, the finding, the advice, the counters that decide
  it, and the reasons. Health is read again every minute.

- **Every page works in a small window.** Pages scroll as a whole once they no longer fit, tables leave
  out columns shown elsewhere, and the confirmation is always reachable.

- **Administrator rights are asked for at start-up**, because Windows gives a drive's health data to
  administrators only. Decline, and everything else still works; **Settings › Application** switches the
  prompt off.

- **Hard Disk Sentinel is an optional second source**, used only for a drive the engine cannot reach.

### Fixed

- Two services filing a newly connected drive at the same moment could lose its first reading.
- Intake could take in drives that were already connected when the application started.
- Counts read "1 device" or "3 devices" instead of "device(s)", table cells line up with their headers,
  and a sorted column shows which way it is sorted.

## 1.9.0 — 2026-10-09

The write engine, and intake to verdict. A dedicated, isolated engine that writes every block of a
drive and reads it back — for a burn-in, for finding counterfeit capacity, and for overwriting a
drive whose firmware erase is unavailable — behind the same planner, confirmation, executor and
target re-identification as every other destructive workflow. And a qualification sequence on the
Jobs page that takes a drive from identification to a verdict against a profile.

**NOT YET HARDWARE VALIDATED.** No block has been written to a real drive by this build. The write
engine was developed and tested only against simulated drives and temporary image files; the
Windows device code that opens a disk for writing has never run against hardware. The application
says so wherever a write run is offered, and every record it produces says so.

### Added

- **Write-verify burn-in** (Tools). Writes every block of the device with each chosen pattern and
  reads every block back, comparing it with what was written. Patterns: position-tagged random (the
  default, and the only one that can detect address aliasing), 0xAA, 0x55, 0xFF and 0x00, each one
  pass, repeated for up to three cycles (eight passes at most). A write that returned success is
  never counted as evidence: every verdict rests on the read-back.

- **Position-tagged sectors.** Every sector of a tagged pass begins with the run's random seed, the
  byte offset it was written to and the pass, under a check, followed by pseudo-random content
  derived from them. A sector read back is classified exactly: as written; written to *another*
  address (aliasing — the read names the address it came from); an earlier pass's data (the write
  did not land); another run's data; a constant (nothing kept); or corrupted (the bytes that differ
  are counted).

- **Fake-capacity detection.** A full tagged burn-in finds a device that wraps its addresses at any
  size, and one that keeps nothing past its real size, and estimates what it really holds — from
  the common divisor of the aliasing distances, or from where the run of lost data begins.

- **Capacity check** (Tools). The fast, sampled check: tagged 64 KiB probes at offset zero, every
  power of two, points either side of them, and a power-of-two grid across the claimed capacity —
  all written, the cache flushed, then all read back in reverse order. It finds counterfeits that
  wrap at a power-of-two or grid boundary and those that discard data past their real size. It is
  always reported as a sample — *Pass (sampled)*, coverage *Partial* — and never as a complete
  validation; the full burn-in is that.

- **Overwrite erase** (Tools). Zeros, ones or a seeded random pattern over every block the drive
  exposes, with an optional full read-back (on by default). For HDDs behind adapters, USB sticks and
  cards where a firmware erase is unavailable. The plan states the limit for the device in front of
  it — on SSDs and flash: *not a sanitize or a purge*; on hard disks: remapped sectors are not
  reached — and so does every record. Overwrites are erase records: stored in the audit trail,
  checked afterwards (every block overwritten, full read-back, same drive present, no partition
  table), sealed into the erase-record chain and printed through the existing erase record, which
  now says who performed the erase and which limit applies.

- **Live progress and the block map.** While a write run is under way the Tools page shows the
  phase, the pass, progress, position, current and phase throughput, elapsed time, the time left
  (only once there is enough of the run to estimate from), problems so far, and when the device was
  last re-identified — with a block map coloured by write and read results. Afterwards: the
  verdict, the coverage, the capacity finding, what was measured, why a run stopped, and every
  failed range (problem, offset, length, pass, what was found), with the printable record.

- **Write-test records.** A burn-in or capacity check is filed with the device's tests as a
  destructive test, with the bytes written and read back, mismatched sectors, the coverage, the
  capacity finding and estimate, the block map, the five-level verdict and the audit entry of the
  operation that carried it out. A new printable *Write-verify record* / *Capacity check record*
  prints the verdict beside its coverage every time. History schema 10.

- **Intake to verdict** (Jobs). A job can name a profile, and every drive on it is qualified
  against it, stage by stage: Identify, Inspect, Read tests, the destructive stage the profile calls
  for, Verdict. The destructive stage is only ever *opened* from here — the button takes the
  technician to the Tools page on that drive with the workflow chosen, and nothing is planned or run
  until the plan is reviewed and confirmed there. The technician report carries every drive's stages.

- **Profiles for the job.** *CCTV Qualification* (read checks, then a full burn-in) and *Flash
  Authenticity* (quick checks, then a capacity check) join Quick Check and CCTV Intake; *Resale
  Readiness* now calls for an erase before release. A profile's destructive stage is never run by
  the profile, a Bench pass or intake — Bench says so in amber when one is chosen — and it travels
  with exported profiles.

- **Hardware validation steps B1–B6** in the Hardware Validation Runner (**Tools › Validate…**), for
  proving the write engine on a disposable drive.

### Changed

- **Verdicts use the five Bench words everywhere.** A drive on a job, a label and the customer
  report now read *Pass*, *Warning*, *Fail*, *Incomplete* or *Not assessed* (1.8 said *Good*,
  *Needs attention* and *Failing*). *Incomplete* is new: a write test that stopped, or a stage the
  job's profile requires that has not run. A write test that stopped is the latest word on that
  test, so an older pass no longer speaks for the drive.

- **One whole-device run at a time.** The firmware-erase gate now covers the write engine too: a
  second erase or write run is refused while one is under way, never queued. A write run also takes
  the read-test lease, so it cannot start while a test or a Bench pass is reading, nothing can be
  tested while it runs, and a drive running its own self-test is not written to.

- The block map distinguishes *written, not yet read back* and *read back wrong* from reads.

- Saved profiles keep the destructive stage of the profile they were made from.

### Safety

- The write engine is kept apart from everything that reads: the interface every read test uses is
  unchanged and still has no write operation at all.
- A device can be opened for writing only against a write authorization, which only the
  executor can create, for one step of one confirmed plan, immediately after the target was
  re-resolved and re-verified. It is single-use and expires after two minutes.
- Before the first block is written the handle itself is asked which disk it is, how large it is
  (exactly the planned capacity), which serial it reports (it must agree when both are present) and
  whether it accepts writes. Every volume on the disk is locked and dismounted first and held so
  for the whole run; a volume that cannot be locked, or that spans another disk, refuses the run
  before anything is written.
- While a run is under way the device is re-identified every 30 seconds and at the end of every
  write phase. A device that cannot be re-identified for three minutes, answers as another device,
  or moves to another disk number stops the run. A disconnect stops it as a disconnect, never as
  bad blocks; only errors that describe the media are recorded as bad blocks, and anything
  unrecognised stops the run.
- The planner refuses a write run on a disk the running Windows depends on (PROTECTED), a device
  without a trustworthy identity, a device that does not report its sector size, a read-only disk,
  and RAID, Storage Spaces, virtual and iSCSI volumes. Every plan destroys the whole disk and demands
  the typed phrase; BitLocker and failing-media warnings apply as for every destructive plan.
- An interrupted run says how far it got: progress is written to the operation's intent line every
  30 seconds, and the next launch's *Interrupted* record quotes it — for an overwrite, that the
  drive must be treated as **not** erased. Runs cannot be resumed and nothing claims they can.
- Firmware erase is unchanged.

### Fixed

- A profile's description named its range twice.

### Tests

- The engine against simulated drives: healthy, a sector that reads back wrong, write and read
  faults narrowed to their ranges, writes that silently do not land, counterfeits that wrap at an
  arbitrary size and at a power of two, counterfeits that keep nothing past their real size (full
  and sampled), a drive pulled mid-run, cancellation, a re-identification that fails or throws, a
  device of the wrong size, and verified and unverified overwrites. One run uses a temporary image
  file.
- The executor: dry runs never open a device, the authorization is single-use and cannot be made
  outside it, a swapped or renumbered device stops the run, a second run is refused, elevation and a
  missing engine refuse cleanly. The service: audit and test records, the sealed overwrite record,
  the test-lease refusal, and the interrupted overwrite.
- Render tests for the write-engine panels and the Jobs qualification in both themes. No test
  enumerates or opens a real device.

### Not yet verified on hardware

- **Everything the write engine does to a real device**: locking and dismounting volumes, opening a
  physical disk for writing, the handle checks, every write, flush and read-back, the disconnect and
  identity checks during a run. Verified only against simulated drives and image files.
- Everything listed under 1.8.0 and 1.7.0 as not verified on hardware remains so.

## 1.8.0 — 2026-09-26

A shop-floor release. Jobs and work orders, named bays, saved test profiles, drive labels and a
customer-facing report; the drive's own self-tests; a Device page that explains how a drive is
attached and why it misbehaves; and a history that backs itself up, can be restored, and seals
its erase records so a changed one shows. Nothing in this release adds a way to write to a disk.

### Added

- **Jobs.** A new Jobs page: open one per ticket, attach the drives that came in on it, and read
  everything recorded about them — inspections, tests, bench passes, disk operations, erase
  records, capability snapshots — as one timeline. One job can be *active*: tests, bench passes and
  disk operations started while it is active are stamped with its ticket, and the status bar says
  so. Attaching a drive also puts the job's ticket and customer on its Library entry. Closing a job
  keeps its records and its reports.

- **Two job reports.** A technician report with the whole timeline, and a shorter customer report:
  each drive's verdict (*Good*, *Needs attention*, *Failing* or *Not assessed*) with the one-line
  reason, the checks performed, and any erase records by number. Verdicts are drawn only from what
  was recorded — the last health reading and the latest run of each test — and *Good* needs both a
  healthy reading and a clean test. The customer report says that a result is not a warranty.

- **Drive labels.** Printable 57 × 32 mm labels with model, serial, capacity, verdict, date,
  ticket and a QR code holding the drive's Library reference (`OZ-` and ten hex digits) and its
  serial. Typing or scanning the reference into the Library search finds the drive's record. The
  QR encoder is written into the application; its output was decoded by an independent decoder at
  every version it produces. Labels are previewed at print size and printed through the Windows
  print dialog, one per page.

- **Named bays.** Name the port a drive is plugged into from its Device page — "Bay 3", "Front
  dock" — and every drive later plugged into the same port shows that name in the disk list. A bay
  is the port's place in the Windows device tree, not an identity: nothing that writes, correlates
  health or keys history reads it, and a drive whose port has no name is simply unmapped.

- **Test profiles.** Bench offers Quick Check, CCTV Intake and Resale Readiness, and saves your
  own. A profile sets the checks, the range, the drive's own self-test and a capability snapshot;
  everything it sets stays editable. Every profile reads only.

- **Read-only intake.** Optional, off by default, set up under **Settings › Workshop**. A drive
  plugged into a bay marked for intake while a job is active is attached to the job and checked
  with the intake profile as a Bench pass — which can only read. Drives already attached when the
  application starts are left alone, and a drive that arrives with no active job is reported, not
  quietly skipped.

- **The drive's own self-tests.** SMART short and extended self-tests on ATA drives and Device
  Self-test on NVMe drives, started from the Tests page or a Bench profile. Progress and the
  result come from the drive's own self-test log; the drive's log is shown beside the history;
  a test the drive or its adapter cannot run says why (most USB bridges cannot pass the command),
  and a Bench pass does not hold that against the drive. A self-test started before the
  application closed is recorded from the drive's own log the next time that drive's Tests page is
  opened.

- **Device page.** A new disk tab: the chain of devices between the disk and the computer, the
  port, the negotiated USB speed, UASP or Bulk-Only, whether the device and the port can do USB 3,
  and hubs in between; the capacity Windows reports against the drive's own user area, native
  maximum and factory maximum, with Host Protected Area, Device Configuration Overlay and 2 TiB
  bridge limits named when the figures show them; and findings, most serious first — device
  problem codes, offline and read-only disks, zero-size devices, USB links slower than the device
  can do, and partitions Windows cannot mount, with what their first sectors hold (NTFS, exFAT,
  FAT, ReFS, BitLocker, ext, XFS, Btrfs, HFS+, APFS, LUKS, LVM, swap, ISO 9660, blank) where the
  drive can be read. Detection only: the page never changes a Host Protected Area, an overlay or
  anything else it finds.

- **Locate Drive.** On the Device page: 30 seconds of scattered reads in bursts, so the right
  drive's activity light flashes in a rhythm no idle drive has. Reading only.

- **Encryption in destructive warnings.** Before a plan that destroys partitions, BitLocker state
  is read for each of them. Encrypted or locked partitions get an *ENCRYPTED* warning; a partition
  whose state Windows would not report — Windows reports BitLocker only to administrators — gets
  *ENCRYPTION UNKNOWN*, never "not encrypted". A warning, not a refusal.

- **Unplug-and-reconnect confirmation** for serial-less USB sticks and SD cards, on the Tools
  page. A device with no trustworthy serial stays refused until it is unplugged and reconnected
  while the page watches; if exactly that device went away and came back and nothing else changed,
  destructive work on it is allowed for 30 minutes, with a warning in every plan. Another device
  changing, two identical devices, or Windows' arrival stamp moving cancels it. The identity used
  for the target check is unchanged.

- **Frozen-drive guidance.** An ATA drive refused for Secure Erase because its firmware froze
  security at start-up now gets the steps that usually unfreeze it and a **Check again** that
  re-reads the drive and says what changed.

- **Hardware Validation Runner.** **Tools › Validate…** walks through proving the destructive
  workflows on a disk you declare disposable by typing its serial number. It runs nothing: each
  step names the Tools workflow to run, and the runner records your verdict with what the audit
  trail showed for that step. The record lists what was not tested. A disk the running Windows
  depends on can never be declared.

- **History backups.** The history is copied with SQLite's online backup and checked with
  `integrity_check` every 24 hours (ten automatic copies kept), before every schema upgrade, before
  every restore, and on request. **Settings › Local database** lists the copies, exports one, and
  restores one: the file is checked first, what it holds is shown, the current history is backed
  up, and the application restarts.

- **Sealed erase records.** Every erase record is sealed with a SHA-256 hash over a canonical form
  of the record and the previous record's hash, and numbered (`ER-000001`, …). Records from 1.7 are
  sealed on first start. The erase record shows whether its seal still matches, and **Settings ›
  Local database › Check now** checks the whole chain. The seal shows tampering; it is not a
  certificate, and the record says so.

- **Capability snapshots.** What a drive reports it can do — erase support, security state,
  capacity figures — is kept whenever it changes, shown on the History page and in the disk report.

- **Settings transfer.** Export preferences and saved test profiles to a file and import them on
  another workstation. Nothing that names the machine, no sync access token, no bays and no history
  are included, and intake is never switched on by an import.

### Changed

- The Tools and shell view models were split by concern; behaviour is unchanged.
- The navigation rail gained Jobs; its labels give way to icons slightly earlier on narrow windows.

### Fixed

- **Times shown in UTC.** The Tests page history, the Tools page audit trail, Bench sessions and the
  interrupted-operation alert printed stored times without converting them, so they were off by
  the machine's UTC offset. All now show local time.
- **A self-test was recorded as passed when it was only started.** The Tests page recorded a pass
  as soon as the drive accepted the command. The result now comes from the drive's own log, and a
  test whose result could not be observed says so.

### Not yet verified on hardware

- **Self-tests** were read on this build's development machine — the NVMe self-test log and
  support flags of two NVMe drives — but **no self-test was started** on real hardware, and no ATA
  self-test path has been exercised.
- **READ NATIVE MAX and DCO IDENTIFY** (Host Protected Area and overlay detection on ATA drives)
  have not been run against an ATA drive; NVMe namespace capacity was read and matched Windows.
- **BitLocker state** was read only unelevated, where Windows refuses it and the warning correctly
  says *unknown*.
- **USB speed, UASP and the hub query** were read against a USB device on the development machine,
  not against a USB storage device. The **partition signature** read and **Locate Drive** need
  administrator rights and were not run.
- **The unplug-and-reconnect confirmation** has been exercised against simulated device lists, not
  a real card reader.
- As in 1.7, **no destructive command has been sent to a drive by this build**. The Hardware
  Validation Runner exists to do that deliberately, on a disk declared disposable.

History schema 9.

## 1.7.0 — 2026-09-23

An advanced disk operations release. Drives can now be asked to erase themselves in firmware —
ATA Secure Erase, NVMe Sanitize, NVMe Format — and every drive can be asked what it supports
before anything is offered. The erase path is the existing destructive path with more gates on
it, not a second one beside it.

### Added

- **Secure erase / sanitize**, a new workflow on the Tools page and a new entry on the device
  context menu. Five methods: ATA Secure Erase, ATA Enhanced Secure Erase, NVMe Sanitize (Crypto
  Erase), NVMe Sanitize (Block Erase) and NVMe Format (cryptographic erase). Each is issued through
  the interface Windows documents for it: ATA pass-through for the ATA Security commands, and the
  storage stack's reinitialize-media request for NVMe Sanitize and Format.

  Every method is listed for every drive, and one that cannot be used says why in the drive's own
  terms: security-frozen by the firmware at start-up, a password already set, locked, attempts
  exhausted, the sanitize action not reported in SANICAP, a controller that may hold other
  namespaces, a sanitize already in progress, a Windows build too old to name the sanitize method,
  or a drive behind a USB bridge. Nothing is offered on assumption: a drive whose identify data
  could not be read is offered nothing, with the reason the query failed.

  The plan dismounts the disk, issues the erase, brings the disk back and re-reads the machine. It
  always demands the typed phrase. It is refused as **PROTECTED** for anything the running Windows
  depends on, exactly like every other destructive workflow, and needing administrator rights is
  still reported separately with the offer to restart elevated.

- **Two new gates specific to erasing.** The drive's erase-relevant state — protocol, path,
  security flags, sanitize state, namespace count, serial — is captured when the plan is reviewed
  and read from the drive again immediately before the run starts and again immediately before
  the erase command itself, after the dismount. Anything different refuses the step. And erases
  run **one disk at a time**: a second erase requested while one is running is refused, never
  queued.

- **Checked afterwards, and recorded as checked.** A command that returned is not treated as an
  erased drive. Blocks at the start, middle and end of the drive are sampled and hashed before the
  erase (the data itself is never kept), and afterwards the drive is re-identified, its own state
  read back — no password set and not locked for ATA, a successful last sanitize for NVMe — the
  partition table looked for, and the same blocks compared. The result is one of *all checks
  passed*, *partially verified*, *command completed; not independently verified*, *verification
  failed* or *not verified*, with every check listed and a check that could not be made stated as
  not performed rather than counted as passed. Every record carries the same sentence about what
  none of this can prove.

- **Erase records.** Erases are stored in the existing operation audit trail with the method, the
  work order, the verification level and each check's finding, including interrupted runs. An
  interrupted ATA erase names the temporary password on the line that survives, so a drive left
  locked by a power cut can be unlocked from any machine. Each erase has a printable record —
  preview, PDF, JSON, CSV — that states it is a record of what the drive reported and what was
  read back, not a certificate.

- **Drive capabilities** in the Properties window: protocol, the path to the drive, SMART support
  as the drive reports it and whether a health reading was obtained, TRIM/UNMAP, media, the ATA
  Security state, ATA and NVMe sanitize support, NVMe Format support, namespaces, and every erase
  method with its availability or reason. Read with queries that cannot change the drive, most of
  them without administrator rights. **Copy troubleshooting** puts the whole section on the
  clipboard as text.

- **Diagnostics › Drive capabilities and adapters.** Reads every attached drive and explains, per
  drive, why SMART, identity, Secure Erase and Sanitize are or are not available — including what
  the adapter catalogue knows about the USB bridge in front of it.

- **USB adapter catalogue, revision 2.** Thirteen new entries, identified by their USB vendor and
  product ids, including the USB-to-NVMe bridges (JMicron JMS583, Realtek RTL9210, ASMedia
  ASM2362), the common SATA bridges and older USB 2.0 bridges with unreliable pass-through. Every
  entry is marked as expected from the chip rather than observed on a specific enclosure. A bridge
  that is not listed is still explained, still handled exactly as before, and nothing is assumed
  about it.

### Fixed

- **Report tables were blank in the preview window.** The panel that lays table cells out reported
  a height of zero when placed in a list, so every table in the report preview — the SMART table,
  the bench device list, the check list — showed its headings and no rows. PDF, JSON and CSV
  exports were unaffected. Present since 1.0.0; found while checking the erase record's preview.
- **The Tools page could discard a reviewed plan on its own.** Rebuilding a dropdown's list made
  the dropdown write an empty choice back, which the page took as the technician changing it. It
  now ignores the list being rebuilt, and the result of a run that has just finished stays on
  screen when the device list refreshes afterwards.

### Not yet verified on hardware

**No erase command has been sent to a drive by this build.** Every structure and control code in
the erase backend is taken from the Windows SDK headers and the ATA and NVMe specifications; the
capability queries share that code path and were run against real NVMe drives, which is how the
Identify Controller and Sanitize Status layouts were confirmed. The planning, the gates, the
refusals, the one-at-a-time rule and the verification are covered by tests against constructed
drives, including a drive that becomes frozen between the dismount and the erase and an erase that
the drive reports complete but did not carry out. The Tools page says this at the moment a real
run is chosen, and the erase record says it on every copy. The procedure that would verify it on
disposable drives is written down with the existing disk-write validation plan.

History schema 8.

## 1.6.0 — 2026-09-20

A disk-management release. Everything needed to prepare a disk was already here and took a page,
two dropdowns, a review, a typed phrase and a mode switch to reach. This release makes the common
case one menu entry and one confirmation, and leaves every check that stands behind it exactly
where it was.

### Added

- **Quick Format Disk.** Whole-disk preparation in one confirmation: every existing partition
  removed, a fresh partition table written, one partition created across the whole disk and
  quick-formatted, and OZFA re-reads the machine afterwards. Reachable by right-clicking a device
  in the disk list, and from a button on the Partitions page.

  The dialog shows the physical disk number, model, serial and capacity, lists every partition it
  is about to destroy with its letter, label, file system and size, states what will exist
  afterwards, and enumerates the steps. Below all of it is one checkbox — *I understand that all
  data and partitions on this disk will be deleted* — and the button stays dead until it is
  ticked.

  **No phrase is typed, and nothing else was relaxed to achieve that.** The device is still
  refused outright when the running Windows depends on it; a device whose identity cannot be
  established is still refused as ambiguous; the machine is still re-enumerated immediately before
  the run and the device re-identified before *every* write step, so a disk that has been
  unplugged, renumbered or swapped for another one stops the operation part-way rather than being
  followed; a drive showing failing media still raises its own acknowledgement; and administrator
  rights are still reported separately from protection, in different words, with an offer to
  restart elevated. The acknowledgement itself is enforced by the executor, not only by the
  dialog's disabled button.

  The acknowledgement is the *complete* confirmation for this workflow. Quick Format never asks
  for a typed phrase, whatever **Settings › Disk tools › Confirmation level** is set to — a fast
  path that sometimes grew a second gate would be one nobody could predict without opening
  Settings first. The confirmation level continues to govern every other destructive workflow,
  Prepare disk included.

- **Settings › Quick Format Defaults.** Partition style, file system, allocation unit, volume
  label, and whether the new volume takes the next free drive letter or is left unmounted.
  Defaults are GPT, NTFS, the file system's own allocation unit, the next available letter and
  the label `Data`. The page restates the whole recipe as one sentence, because the point of these
  settings is that they are not shown again at the moment they are applied. MBR is offered and
  carries its 2 TB caveat on screen; FAT32 is not, because Windows will not create a FAT32 volume
  above 32 GB and a default that is refused on nearly every disk is not a default.

- **Context menus on devices and partitions.** Right-clicking a row in the disk list offers Open,
  Properties, Quick Format Disk, Initialize Disk, Create Partition and Bring Online / Take
  Offline. Right-clicking a row on the Partitions page offers Open, Properties, Change and Remove
  Drive Letter, Change Volume Label, Create Partition, Format Partition, Delete Partition and
  Quick Format Disk.

  A right-click selects the row it lands on before the menu opens, so what the menu acts on is
  always what the rest of the window is showing. An entry that is not valid for the selection is
  disabled and keeps the reason in its tooltip — "this disk has no unallocated space", "this
  partition carries no mounted volume", "PROTECTED: the running Windows uses this partition" —
  rather than disappearing. Destructive entries are red and weighted; a disabled one drops to
  muted grey, because "you cannot do this" outranks "this is dangerous". Every entry except Open,
  Properties and Quick Format hands the work to the Tools page with the workflow and partition
  already chosen: the menu is a faster route to the planner, never a way around it.

- **A Partitions page that accounts for the whole device.** A summary line — partition style,
  capacity, partition count, allocated, unallocated, online state, read-only — then a proportional
  map, then a table in which unallocated space is a row like any other. A disk whose free space
  was only implied by offsets that did not meet now states it in three places. Sizes, free space
  and offsets are right-aligned so a column can be compared at a glance.

- **Properties.** A read-only window with every identifier the application holds for a device —
  model, serial, firmware, unique ID, device path, bus, media, sector sizes — its layout summary,
  and, when a partition was right-clicked, that partition and its volume. Where a USB enclosure
  answered Windows with its own name, the window says so and says which identity destructive
  targeting uses.

### Changed

- Quick Format Disk is confirmed by acknowledgement rather than by a typed phrase, and by the
  acknowledgement alone: the confirmation level no longer applies to it. Every other whole-disk
  workflow, including Prepare disk from a profile, is unchanged and still demands the phrase —
  and still demands it for every write when the level is raised.
- The disk-tool defaults and the Quick Format defaults are separate settings with separate pages.
  The first are starting points for forms a technician then edits; the second are the whole of
  what a menu entry does to a disk.

### Fixed

- Context-menu entries would not have shown their destructive colour or their disabled state: the
  application-wide text colour overrode the colour each entry set for itself, in both themes. The
  same class of bug as the 1.0 toolbar-contrast fix, caught in a render check before it shipped.

### Still not verified on hardware

Unchanged from 1.5.0 and now covering one more workflow. Planning, the protection verdict, the
target re-identification, the confirmation flow and the audit trail are complete and covered by
tests, including every refusal Quick Format can produce. What has never run is a Windows storage
call that actually changes a partition table: every disk on the development machine holds real
data and is protected. The notice on the Tools page and in the Quick Format dialog says so, and
stays until the write path has been carried out on a disposable disk.

## 1.5.0 — 2026-09-18

A technician-workflow release. The bench is the place this application is actually used, and until
now it only ever looked at one disk at a time.

### Added

- **Bench Mode.** Select several attached devices and run read-only checks across all of them in
  one pass: a health and SMART snapshot, a quick read check, a surface read scan and a sequential
  read benchmark. Results fill into the same list that was ticked, one row per device, with the
  real model, the serial where the device reported a trustworthy one, health, temperature, the
  checks performed, how long each took, and a Pass / Warning / Fail verdict with the sentence
  behind it.

  **Bench Mode cannot write to a disk.** That is structural rather than a default: the batch path
  has no way to express a destructive step. Erasing, partitioning and formatting stay on the Tools
  page, one device at a time, behind the planner, the target check and the typed confirmation —
  selecting six drives at once is the worst possible moment to make a write one click easier.

- **Scheduling that does not saturate one cable.** Four drives in a dock look like four independent
  devices and are, for everything except bandwidth: they reach the machine through one USB link.
  Reading them together produces four throughput figures that are each a quarter of the truth and
  four surface scans whose slow blocks are the other three drives' fault. Devices are grouped by
  the adapter or hub they share and worked through one at a time; independent devices run together,
  up to a configurable number of groups. Grouping applies only when a throughput measurement was
  selected — a quick check cannot be distorted by contention, only slightly slowed. When the device
  tree cannot be read, external devices are treated as sharing one link, which is the conservative
  reading, and the page says so.

- **Work orders.** A ticket number, a customer reference and technician notes can be attached to a
  bench session and to any device in the Library. They are printed on the bench summary, stamped on
  to test results and disk-operation audit entries as they happen, and searchable from the Library
  box. All three are free text a person typed: nothing is looked up anywhere.

- **A printable bench summary.** A finished pass opens as a document with the session, the job, the
  outcome counts, a device table, a table of every check with the range and block size its numbers
  came from, and the findings behind each verdict. It goes through the same preview and the same
  PDF, JSON and CSV writers as a single-device report, and every block is labelled as measurement
  or as interpretation. Past sessions can be reopened and printed again.

- **Trend analysis over stored inspections.** The History page gains a "Direction of travel" panel
  that reads the whole stored range rather than the last two inspections: which way health,
  reallocated, pending, weak and bad sectors have moved, over how many readings and what period.

  It says "not enough evidence" readily. Two readings an hour apart are reported as what was seen
  and carry no rate; a rate per thirty days is only computed once the readings span more than a
  day, and a direction is only called settled at four readings over a week. Current state and
  historical trend are always two separate statements, because "three pending sectors" and "pending
  sectors have gone from zero to three since March" lead to different decisions. Nothing is
  extrapolated — there is no projected failure date and no remaining-life estimate of this
  application's own making anywhere in the feature.

- **A versioned USB adapter catalogue.** Keyed by the USB vendor and product ids read from the
  device tree, which are assigned by USB-IF and burned into the bridge, unlike the SCSI strings
  further down the stack that an enclosure vendor rewrites freely. It explains why a device looks
  the way it does — a bridge that answers with its own name, a serial that is absent or shared
  across units, a bridge that does not pass SMART through — and records whether each entry was
  observed on hardware by this project or is expected from the bridge family.

  **It never relaxes a rule.** Every behaviour it describes was already handled generically, and an
  adapter that is not listed behaves exactly as it did before the catalogue existed. Its version is
  stamped on every bench session so a note on an old summary can be traced to what the store said
  at the time.

- **"Always start OZFA Disk Control as administrator", off by default.** Everything except disk
  management works unelevated, and the disk tools already offer to restart elevated at the moment
  they need to, so off stays the recommendation. On a dedicated bench machine a consent prompt at
  startup beats one in the middle of a job. It cannot loop: it does nothing when the process is
  already elevated, nothing when the launch is itself the result of an elevation request, and
  nothing on a sign-in launch, where there would be nobody to answer the prompt. A dismissed prompt
  leaves the application running normally and Settings says why.

### Fixed

- **A disk-management plan could be sent to the wrong device if Windows renumbered it.** Every
  platform call names its target by physical disk number, and a plan records the number the device
  had when it was reviewed. The check before a run correctly followed the device rather than the
  number — renumbering after a hot-plug is normal and must not block correct work — but the run
  itself still issued the old number. A plan reviewed while a drive was Disk 2 would have been
  executed against whatever held Disk 2 at that moment.

  Operations are now addressed to the identity the check re-resolved, and the target is
  re-identified immediately before **every** step that writes, not only before the first. A device
  pulled out between two steps of a running plan, or replaced at the same number, stops the run;
  the steps that already ran stand and the result says plainly that the device is part-way through.
  An enumeration that could not complete also stops the run, because a device list that failed to
  read is not evidence that anything is still there.

### Changed

- The Library search box also matches a ticket number and a customer reference, and the entry
  editor takes both alongside the notes and tags.
- Diagnostics reports Bench Mode and the adapter catalogue's version.
- The toolbar keeps its navigation labels down to a slightly wider window, because Bench joined the
  rail. Below that it still sheds labels rather than buttons.

### Still not verified on hardware

- **A real format or repartition has still never been run against a disposable disk.** The planner,
  the safety checks, the confirmation flow, the target re-identification and the dry run are
  complete and covered by tests, including the cases added above; what has not happened is the
  backend actually writing to metal. The Tools page says so at the moment a real run is selected,
  and will keep saying so until a disk can be sacrificed to prove it.

## 1.4.0 — 2026-09-16

Built from shop feedback on 1.3: one hot-swap bug that 1.3 did not fully close, and the workflow
around the disks a technician is actually handling.

### Fixed

- **A replaced disk could still show the previous drive's health or name until Rescan.** 1.3 held
  back a health record that belonged to a drive which had just been pulled, but it only remembered
  that for one refresh. In the shop the sequence is rarely one refresh: the drive is pulled, the
  application refreshes with the bay empty, and a few seconds later a different drive goes in. By
  then nothing was wearing the old record any more, so there was nothing left to hold, and Hard
  Disk Sentinel's unchanged, stale record matched the new drive by position. Pressing Rescan before
  Sentinel had looked again did not hold anything either, because the device list had not changed
  during the Rescan itself.

  A held record now stays held across any number of refreshes, manual Rescan included, until there
  is evidence that the provider has read the hardware again: it publishes a different set of
  devices, or the held record's own readings (temperature, power-on time, bytes written, SMART raw
  values) move, which can only happen when the drive answering to that record is attached. Nothing
  else releases it. A disk whose reading is being withheld says **Waiting for provider rescan**, and
  history and alerting skip it rather than recording "no health data" for a drive that has not been
  judged.

### Known limitation

- **How quickly figures appear after a swap is decided by Hard Disk Sentinel.** Sentinel publishes
  no scan time and no marker for a removed drive, so a record it has not refreshed is
  indistinguishable from a current one. OZFA now refuses to show such a record rather than guess,
  but it cannot make Sentinel rescan sooner, and polling faster would not change what Sentinel
  publishes. The definitive fix is the planned native SMART/NVMe provider, which reads the drive
  itself and has no second scan schedule to wait for.

### Changed

- **The drive's own name is used everywhere the disk list uses it.** Behind a USB dock or adapter,
  the Library, the Alerts page, alert labels and report titles now show the drive's real model and
  serial, with the enclosure named alongside. The library entry keeps what Windows reported, shows
  it as "Windows saw", and can be searched by either. Correlation, history keys and the
  verification before a destructive operation still use Windows' identity only.
- **Alerts are organized by disk.** The page lists devices on the left, most urgent first, with
  unread counts and the worst unread severity; selecting one shows only that disk's alerts, newest
  first, and the selected alert's full detail beneath. "All devices" keeps the chronological view.
  Alerts raised before 1.4 under an adapter's name are grouped under the drive's name.
- **Disk list rows stay put during hot-swaps.** Internal disks are listed first in disk-number
  order; external devices keep the row they first took, and a drive pushed into a dock bay takes the
  row of the one it replaced instead of jumping to the bottom. Internal and external headings appear
  when both kinds are attached.
- **Stable and Beta update channels.** Settings → Updates offers a channel; Stable is the default.
  Stable now also skips a release the publisher has marked as a pre-release, not only one with a
  pre-release version number.

### Added

- **Failing-media warning before destructive preparation.** When a destructive plan is reviewed for
  a drive that Sentinel rates Critical, or that has pending sectors, bad sectors, or serious
  reallocations, the Tools page names each sign of failure and explains what writing to it costs.
  Neither dry run nor execution runs until the warning is acknowledged. It is a warning, never a
  refusal.
- **Interrupted-operation audit.** A real disk operation records its intent before it touches the
  device and replaces that entry with the result afterwards. If the application dies part-way, the
  next launch marks the entry **Interrupted** with the device's state unknown, and raises a critical
  alert for that disk.
- **"Why no health data?"** One click on Overview or Diagnostics saves a single archive with the
  provider's status, every record it published and its fields, each disk's matching verdict and the
  recent logs, and shows it in File Explorer. Serials, unique identifiers, device paths, volume
  labels, the machine name and the Windows account are replaced with consistent placeholders before
  anything is written.
- **Match confidence on the disk list.** Health figures attached on limited evidence — a model and
  capacity resemblance, or the provider's device number behind an adapter — carry a small ≈ marker
  whose tooltip gives the reason.

### Release

- `SHA256SUMS.txt` is written with LF line endings, so `sha256sum -c` works on Linux and Git Bash.
  Checksum files for 1.0.0–1.3.0 are unchanged.
- The history database moves to schema version 6 (new columns only). An older build refuses a
  newer database rather than risk it, so after running 1.4 a 1.3 installation will not open the
  same history.

### Not verified on hardware

- The hot-swap hold and the stable row order are tested against constructed machines that
  reproduce the reported sequences, including a removal and an insertion in separate refreshes and
  a Rescan pressed in between. They have not been run against a real dock with Hard Disk Sentinel
  running: the development machine has no USB-to-SATA adapter.
- **No real format or repartition has been executed against a disposable disk.** Unchanged since
  1.2: planning, the safety checks, the confirmation flow, the dry run and now the intent audit are
  complete and tested; the moment the backend writes has only been exercised against a test
  backend, and the Tools page still says so.
- Secure Erase and NVMe Sanitize are not included.

## 1.3.0 — 2026-09-10

Two problems found using 1.2 on the bench, one of them serious.

### Fixed

- **A swapped-in disk could briefly show the health of the disk it replaced.** With two drives in a
  dock, taking both out and putting two different ones in produced, for a few seconds, the old
  drives' health figures sitting under the new drives. A manual Rescan corrected it.

  Three things lined up to cause it. Windows publishes the new devices within a second or two and
  hands them the disk numbers the old ones had. Hard Disk Sentinel scans on its own schedule, so it
  is still describing the drives that were pulled out — and nothing inside those records marks them
  as stale, because every field in them is a real reading of real hardware. And a dock that answers
  for its drives gives both bays the same product string and no serial, which leaves the health
  provider's own device numbering as the only thing left to match on. Correct evidence, correct
  numbering, wrong drives.

  The application now keeps track of which health record it put on which disk, and of exactly what
  the provider was publishing at the time. When the machine changes — the device list differs, or
  Windows reports a storage arrival or removal — a record that a disk was wearing before the change
  is held back for as long as the provider's output has not moved, because output that has not moved
  is a provider that has not looked again. While anything is held back, matching a disk by the
  provider's device number is switched off entirely, since position is precisely the evidence that
  goes wrong across a swap.

  Holding a record back is not throwing it away: a serial or a unique identifier agreeing is proof
  the same device is back, and proof still wins. A drive unplugged and plugged into another port
  keeps its own reading, and so does every disk that reports a serial of its own. The hold is
  scoped to records worn by a disk that is either gone or indistinguishable from a replacement —
  a machine's internal disks are not affected by a USB stick being plugged in.

  Every state the application publishes now carries a number identifying the set of devices it
  describes, and a state describing a set that has already been replaced is dropped rather than
  displayed. That closes the last gap: an answer about the previous machine arriving after the new
  one is on screen.

- **A disk being waited on now says so, instead of reporting no health data.** "No health data" is a
  verdict about a drive. A device attached three seconds ago that is still being asked about has not
  earned one, and a technician who reads it as a verdict puts a working disk on the reject pile.
  Those devices now read **Detecting health data…** until the answer arrives or the attempt is over.

### Changed

- **The wait for a health provider to catch up is longer, and it starts after a swap as well as
  after an arrival.** What is really being waited on is the provider's own scan interval, which is
  measured in tens of seconds, so the backoff now runs nine attempts across a minute rather than
  five across nineteen seconds, and stops the moment the answer arrives. It re-asks the provider,
  not the machine: discovery is not re-run, a device that has been attached for a while is never
  re-asked about, and the retry is abandoned outright if the machine changes underneath it. When it
  ends without an answer, the device reports no health data — which by then is the truth.

  History capture and alerting continue to sit the wait out, so a reading that was merely late does
  not become a "health data disappeared, then came back" pair in a disk's history or an alert about
  nothing.

- **Disks behind a USB adapter are now named after the drive even when the adapter's name looks
  plausible.** In 1.2 the drive's real model was substituted only when what Windows reported was
  obviously not a model — empty, numeric, or a bridge chipset's name. That missed the case this was
  reported for: the same two-bay dock passes both real models through with two disks in it, and
  reports its own perfectly ordinary-looking product name with one disk in it. "Does the Windows
  name look plausible" is therefore not a usable test.

  Where a health record has been correlated to a device behind an enclosure and that record names
  real media, the record now wins — it was read from the drive, while Windows read whatever answered
  on the bus. The one exception is a provider model that is merely a shortened form of the one
  Windows already has, since providers routinely clip the field (Hard Disk Sentinel stops at
  twenty-five characters) and trading a complete name for a truncated one describing the same drive
  would be a loss dressed up as a fix. The enclosure is still named alongside the drive.

  Nothing about this changes which device is which: correlation, history and the check that runs
  immediately before a destructive operation all continue to use the identity Windows reported, and
  the Tools page keeps displaying that identity so a confirmation always shows the identity it is
  actually checking.

### Not verified on hardware

- The stale-health fix, the retry and the adapter naming are covered by tests that reproduce the
  reported scenarios against constructed machines — including the swap where the two device lists
  are indistinguishable from each other. **None of it has been run against a real dock**: the
  development machine has no USB-to-SATA adapter, and Hard Disk Sentinel could not be started
  during this build, so no live correlation was exercised at all. What a specific dock publishes,
  and how long a specific Sentinel installation takes to rescan, decide what you will actually see.
- **No real format or repartition has been executed against a disposable disk.** Unchanged from
  1.2: planning, the safety checks, the confirmation flow and the dry run are complete and tested;
  the moment the backend writes has only ever been exercised against a test backend.

## 1.2.0 — 2026-09-09

Three problems found while using 1.1 on the bench. Nothing else changed.

### Fixed

- **A secondary disk was refused simply for containing an old Windows.** Protection was decided by
  what a disk looked like: any EFI System Partition, Microsoft Reserved Partition or recovery
  partition made the whole disk untouchable. A technician's second disk is usually a disk pulled
  out of another computer and carries exactly those, so the disk that most needed erasing was the
  one the application would not touch.

  Protection is now decided by a single question — **does the Windows installation that is running
  right now depend on this disk?** The boot disk, the system disk, the volume Windows is running
  from, any partition holding an active page file or hibernation state, and the recovery partition
  Windows itself names all still protect their disk absolutely, and no confirmation can unlock
  them. A partition *type* on a disk nothing on this machine uses no longer refuses anything: it
  produces a warning that names what is about to be destroyed, including the mounted volumes and
  the fact that another computer may stop starting.

  The two verdicts are now said in two different sets of words, because collapsing them was half
  the problem. **PROTECTED** means the application refuses. **DESTRUCTIVE WARNING** means it will
  proceed and the data will be gone. Identity checking is unchanged and still fails closed: a
  device with no trustworthy serial, no capacity or an unreadable partition table is refused, and
  the target is re-resolved and re-judged immediately before anything is written.

- **Needing administrator rights was presented as though the disk were protected.** Disk
  management requires an elevated process, and a refusal for that reason read like a safety
  verdict about the drive. It is now reported as what it is, and the page offers **Continue as
  administrator**, which restarts the application elevated and reopens the same device.

  The plan does not travel. Only the device's identity does — the elevated copy re-reads the
  machine, re-evaluates protection, and asks for the plan to be reviewed and confirmed again,
  because the device list can change while the consent prompt is on screen. Dry runs continue to
  work without elevation, exactly as before.

- **A disk plugged in while the application was running could show "No health data".** Windows
  publishes a device as soon as the bus enumerates it, which for some drives is before Hard Disk
  Sentinel has finished its own scan — so the disk appeared complete in every respect except its
  health, and pressing Rescan a few seconds later fixed it.

  The application now waits that race out by itself: for a newly connected device only, it re-asks
  the health provider five times over nineteen seconds and stops the moment a reading arrives. It
  re-asks the provider, not the machine — discovery is not re-run — and a device that has been
  attached for a while is never re-asked about, so this can never become a permanent poll. History
  and alerting sit out the wait, so a reading that was merely late does not become a "health data
  disappeared, then came back" pair in the disk's history or an alert about nothing.

### Changed

- **Disks in USB adapters are now named after the drive, not the adapter.** Some adapters answer
  the Windows storage stack with the bridge chipset's own product string, or with a placeholder as
  bare as `0`, while Hard Disk Sentinel reads the drive's real identity through the same adapter.
  Where a health reading has already been correlated to the device, the drive's model — and its
  serial and firmware where the adapter clearly supplied neither — is what the disk list, the
  header, the Overview page and the report now show, with the enclosure named alongside it.

  The substitution is display only, and narrow: it happens only for a device reached through an
  enclosure, only where a reading was already matched to it, and only where what Windows reported
  is recognisably not a drive model and what the provider reported is. A drive that names itself
  is never renamed. Everything that decides *which device is which* — correlation, history, and
  the check that runs immediately before a destructive operation — continues to use the identity
  Windows reported, and the Tools page keeps showing that identity so the confirmation always
  displays the identity it is actually checking.

### Not verified on hardware

Honest about what this release has and has not been run against:

- The protection rules were verified on a real two-disk machine: the system/boot disk is refused
  with its dependencies named, and a secondary NVMe carrying a leftover Microsoft Reserved
  Partition and a mounted volume is now correctly allowed with a warning that names both.
- The USB-adapter identity change and the hot-plug retry are covered by tests, but the development
  machine has no USB-to-SATA adapter attached, so neither has been seen working against a real
  bridge. The behaviour with a specific adapter depends on what that adapter publishes.
- No real format or repartition has been executed against a disposable disk. Planning, the safety
  checks, the confirmation flow and the dry run are complete and tested; the moment the backend
  actually writes has still only been exercised against a test backend. The Tools page says so
  where the choice is made.

## 1.1.0 — 2026-09-08

### Fixed

- **Disks in USB adapters and docks showed "No health data".** A USB-to-SATA/NVMe bridge answers
  the Windows storage stack on the drive's behalf and reports the serial number baked into the
  adapter rather than the one printed on the drive, while Hard Disk Sentinel reaches past the
  bridge and reports the real one. One device therefore presented two unrelated serials, and the
  rule that two different serials prove two different devices — correct for a directly attached
  disk — threw the reading away before the model or the capacity was ever looked at. Health,
  temperature, performance and the SMART table now appear for externally attached disks.

  Adapters that go further and publish the bridge chipset's own name as the model, leaving nothing
  in the record that describes the drive, are handled by a last-resort pass over the health
  provider's own device numbering — but only after that numbering has been proved against the
  disks in the same scan that matched on their own identity. Capacity is only ever a veto, never
  the evidence.

  Safety is unchanged. A reading matched this way is labelled in the interface as matched on
  limited evidence, and can never authorize a format or a repartition: those still require a
  unique identifier. Two disks that cannot be told apart leave both readings unattached, because
  showing one disk's health under another disk's name would be worse than showing none.

- **Correlation failures are now explained in the log.** "No health data" looked identical whether
  the provider never saw the disk, saw it and rejected it on an identifier, or matched two disks
  equally well and dropped the reading as ambiguous. Each is now a different sentence naming which
  fields disagreed — never what they contained.

### Changed

- **A sign-in launch now stays in the notification area by default.** Asking Windows to start
  something when you sign in is a request for it to be watching, not a request for a window in
  front of whatever you signed in to do. Monitoring, history capture, alerting and hot-plug
  detection run exactly as before; starting the application yourself still shows the window. An
  existing installation keeps whatever it was already set to. The choice is also now disabled
  until "start when I sign in" is switched on, since it has nothing to decide before then.

- **Corrected the update and privacy documentation.** The 1.0.0 notes said no update repository was
  configured, which was already untrue of the published build. Automatic checking is on by default
  and contacts GitHub for this product's list of releases; it sends no machine, user or disk
  information, and it cannot download or install anything.

### Known limitation

- The USB correlation fix has **not yet been confirmed against real bridge hardware** — none was
  available on the build machine. It is covered by tests and is fail-closed by construction: it
  suspends a disproof and can never raise a match to the confidence a destructive operation
  requires. If your adapter still reports no health data, the log now says which fields disagreed.

## 1.0.0 — 2026-09-07

The first public release.

### Highlights

- **Two editions.** `OZFA-Disk-Control-v1.0.0-Setup.exe` installs normally, with Start Menu and
  uninstall entries and an optional sign-in start. `OZFA-Disk-Control-v1.0.0-Portable.zip` runs
  from anywhere and keeps its database, settings and logs in a `Data` folder beside the
  executable. Both are self-contained: no .NET installation is required.
- **It keeps monitoring when you close the window.** Closing goes to the Windows notification
  area rather than ending the application, so history capture, alerting, temperature events,
  hot-plug detection and the shared-library queue all continue. The icon's menu has Open, Rescan
  disks, the current monitoring status, and Exit.
- **It remembers where it was.** Window position, size and maximized state come back across
  launches — and are refused when they would land on a monitor that is no longer connected. The
  Light/Dark/Follow Windows choice is remembered too, with dark as the first-run default.
- **One copy per data folder.** Starting it again brings the running window to the front. An
  installed copy and a portable copy keep separate databases and can still run side by side.

### Changed

- **Removed the menu bar.** Every `File · Disk · View · Report · Configuration · Help` entry was
  a second route to something already one press away on the toolbar, on the tab strip, or on the
  Settings page — at the cost of a row of vertical space on every screen. The toolbar now carries
  the product mark at its head.
- **Rebuilt the Settings page** as a category rail with one group on screen at a time:
  Application, History capture, Alerts, Disk tools, Network, Local database. Six panels stacked
  in one scrolling column made every group narrow and put Save several screens away from most of
  what it saved.
- **New Application settings:** theme, keep running in the notification area, start with Windows,
  start minimized to the notification area, and disk connected/removed notifications.
- **Removed the Performance page.** Its tab was present, permanently disabled and explained
  itself, which is honest but is still a dead entry in a finished product's navigation.
  Benchmarking is on the Tests page.
- **Reworded the About page** and gave it the edition and data folder.
- **A generated application icon** with a separate simplified drawing for the 16- and
  24-pixel frames, so the mark stays legible at notification-area size.
- One notification-area icon for the whole application. Alerts previously raised a second one,
  which read as a different program.

### Added

- **Official branding.** The OZFA Disk Control mark is now the application, taskbar, notification
  area, shortcut and installer icon, as a proper multi-resolution `.ico` (16 through 256) whose
  small sizes are optically compensated rather than merely resampled. The horizontal lockup heads
  the About page and the README. Both are derived from the source artwork by
  the brand build script; the transparency is cut from the artwork's own edge rather than masked to
  a guessed corner radius, so there is no pale rim on a dark taskbar.
- **An update checker.** About shows the installed version, the status, when it last checked, and
  a Check for updates button; Settings gains an Updates category. It reads a version number and
  nothing else — it cannot download or install, and opening a release happens in your browser.
  Automatic checking is on by default, once a day, stable releases only, and one notification per
  new version rather than one per check.

### Fixed

- A `SectionPanel` title ran straight through a wide header badge at narrow widths. A `Grid` does
  not clip its children, so a star column squeezed to nothing still drew at full width.
- **The light theme's toolbar labels were nearly invisible after switching themes** — they
  measured 1.1:1 against the rail. An implicit `TextBlock` style sets the page text colour on
  every TextBlock in the application, including the labels inside toolbar buttons, so they never
  inherited the colour of the control hosting them; in the dark theme the wrong colour and the
  right one are nearly identical, which is why only the light theme showed it. Chrome labels and
  glyphs now take their colour from the control that hosts them, chrome state changes moved from
  template triggers to style triggers, and both palettes share one measured set of chrome values
  (primary ink 14.9:1, muted 8.2:1, disabled 4.2:1, selected fill carrying white at 4.9:1).
- The toolbar pushed its action buttons — Rescan among them — off the right-hand edge at the
  minimum window size. It now drops the navigation labels, and then the product name, before it
  drops anything you can press.
- A launch that was meant to start in the notification area still put the window on screen,
  because applying a saved window placement is itself what makes a window visible.

### Known limitations

- **Real destructive execution is not yet verified against hardware.** The planner, the safety
  checks, the confirmation flow and the dry run are complete and covered by tests; a real format
  or repartition has so far only been executed against a test backend, because both disks in the
  development machine hold protected roles. The application says so at the point a real run is
  chosen.
- **Advanced health data requires Hard Disk Sentinel Professional** with WMI enabled. It is a
  separate commercial product, is not bundled, and needs your own licence. Everything else works
  without it.
- **Native SMART and NVMe access is not implemented.** The provider boundary exists so it can be
  added without any page, report, database or safety rule changing.
- The release is **not code-signed**; Windows SmartScreen will warn on first run.
