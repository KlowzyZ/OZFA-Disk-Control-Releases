# Third-party notices

OZFA Disk Control is built on the .NET platform and a small number of libraries. Everything in
this list is redistributable under a permissive licence, and every one of them is a package the
release artifacts actually contain — this is an inventory of what ships, not a list of what the
repository happens to reference.

The OZFA Disk Control mark, the horizontal wordmark and the drawings of the drives are the product's own
artwork. The only typefaces named are the ones Windows already provides.

## Icons

| Component | Version | Licence | Why it is here |
| --- | --- | --- | --- |
| Fluent UI System Icons, by Microsoft (`@fluentui/svg-icons`) | 1.1.348 | MIT | The small glyphs and the coloured symbols of the interface, some of them recoloured. |

> MIT License
>
> Copyright (c) 2020 Microsoft Corporation
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
> associated documentation files (the "Software"), to deal in the Software without restriction, including
> without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the
> following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial
> portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT
> LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO
> EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
> IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR
> THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Runtime

| Component | Version | Licence | Why it is here |
| --- | --- | --- | --- |
| .NET Runtime, Windows Desktop Runtime, ASP.NET Core Runtime | 10.0 | MIT | The platform. Both release artifacts are self-contained, so these ship inside them. |

## Libraries

| Package | Version | Licence | Why it is here |
| --- | --- | --- | --- |
| CommunityToolkit.Mvvm | 8.4.0 | MIT | `ObservableObject` and the relay commands behind every view model. |
| Microsoft.Data.Sqlite | 10.0.0 | MIT | The local history, library, alert, test, audit and sync database. |
| SQLitePCLRaw.bundle_e_sqlite3 (and core, lib, provider) | 3.0.5 | Apache-2.0 | The native SQLite engine under the above. Pinned to 3.0.x rather than the 2.1.11 that Microsoft.Data.Sqlite 10.0.0 resolves, because that version's bundled native library carries advisory GHSA-2m69-gcr7-jv3q. |
| Microsoft.Extensions.Hosting | 10.0.0 | MIT | The host and dependency-injection container the application is composed in. |
| Microsoft.Extensions.Configuration.Binder | 10.0.0 | MIT | Reads the shipped configuration file into the application's options. |
| Microsoft.Extensions.Logging.Abstractions | 10.0.0 | MIT | The logging interface every component is written against. |
| Microsoft.Extensions.Options | 10.0.0 | MIT | Options plumbing for the provider and database settings. |
| Serilog.Extensions.Hosting | 9.0.0 | Apache-2.0 | Structured logging, wired into the host. |
| Serilog.Sinks.File | 7.0.0 | Apache-2.0 | The rolling log file under the data directory. |
| Serilog.Sinks.Debug | 3.0.0 | Apache-2.0 | Debugger output. Only enabled when a debugger is attached. |
| System.Management | 10.0.0 | MIT | WMI queries: disk enumeration and the optional second health source. |
| System.Security.Cryptography.ProtectedData | 10.0.0 | MIT | DPAPI protection for the stored shared-library access token. |

## Build-time only

These are used to produce a release and are not part of any shipped artifact.

| Component | Version | Licence | Why it is here |
| --- | --- | --- | --- |
| xunit | 2.9.3 | Apache-2.0 | The test suite. |
| xunit.runner.visualstudio | 3.1.0 | Apache-2.0 | Test discovery and execution. |
| Microsoft.NET.Test.Sdk | 17.14.1 | MIT | Test host. |
| Inno Setup | 6.x or 7.x | Inno Setup licence (free, including commercial use) | Compiles the Windows installer. Not redistributed; the installer it produces contains no Inno Setup source. |
| Pillow | 11.x | MIT-CMU | Renders the brand assets at build time. Build tool only; not shipped. |

## Not bundled

**Hard Disk Sentinel** is a separate commercial product by Janos Mathe. It is optional: OZFA Disk Control
reads drives with its own engine, and uses the data Sentinel publishes over WMI, when it is present and
licensed on the same machine, only for a drive the engine cannot reach. It can also import reports that
Sentinel saved. It is not included in any OZFA Disk Control artifact, is not installed, is not
redistributed, and none of its icons, artwork, strings or code are used. See the notes on the About page
and in the README.

## Consulted, not included

The drive engine is original code written from the published ATA, SAT, SCSI and NVMe specifications.
**smartmontools** (GPL-2.0-or-later) was consulted as a reference for how the USB bridges of JMicron,
ASMedia and Realtek wrap NVMe commands, which their makers do not publish. No smartmontools code, drive
database or text is included in any OZFA Disk Control artifact.
