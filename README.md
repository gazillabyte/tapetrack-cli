# TapeTrack Command Line Utilities

**Enterprise tape management, reporting and automation from the command line.**

The TapeTrack Command Line Utilities are a collection of programs developed by GazillaByte for interacting with and administering the TapeTrack enterprise tape management system. They allow organisations to integrate tape management operations into existing workflows, generate reports and automate repetitive tasks without requiring the graphical desktop application.

## Features

* Tape inventory, movement, storage history and reconciliation reporting.
* Automated volume movements, confirmations and container assignments.
* Integration with backup software and external media management systems.
* Reporting in formats such as text, CSV, Excel, PDF, HTML and XML, where supported.
* Scheduled processing through Windows Task Scheduler, cron and other enterprise automation tools.
* Scriptable operations using PowerShell, batch files and shell scripts.

## Downloads

Precompiled distributions are available from the [Releases](../../releases) section of this repository.

|Package|Platform|Architecture|
|-|-|-|
|`tapetrack-cli-2026.4.2-windows-x64.zip`|Windows|x86-64|

Select the appropriate package from the release assets. Additional distributions may be published separately.

## Installation on Windows

Download the ZIP archive from the Releases page and extract its contents to a permanent directory. Preserve the directory structure and accompanying runtime files.

For example, from PowerShell:

```powershell
$destination = 'C:\\TapeTrack\\CLI'
Expand-Archive -Path .\\tapetrack-cli-2026.4.2-windows-x64.zip `
    -DestinationPath $destination
Get-ChildItem $destination -Recurse -Filter \*.exe
```

Add the directory containing the executables to your `PATH` environment variable if you wish to invoke the utilities from any directory. Open a new terminal after updating your PATH.

### Windows Package Manager (WinGet)

WinGet distribution is planned under the package identifier `GazillaByte.TapeTrackCLI`. Once the package has been published and approved in the WinGet repository, installation and upgrades will be available using:

```powershell
winget install --id GazillaByte.TapeTrackCLI --exact
winget upgrade --id GazillaByte.TapeTrackCLI --exact
```

Until then, use the ZIP installation procedure above.

## Getting started

Most client operations require access to a TapeTrack Framework Server and appropriate user permissions. Consult the command reference for connection settings, authentication, arguments and environment variables.

Examples of documented utilities include:

|Utility|Purpose|
|-|-|
|`TMSS10Ping`|Test connectivity to a TapeTrack Framework Server.|
|`TMSS10Inventory`|Produce volume inventory reports.|
|`TMSS10MoveList`|Report volumes awaiting movement.|
|`TMSS10Confirm`|Confirm selected volume movements.|
|`TMSS10Reconcile`|Perform repository reconciliation.|
|`TMSS10AssignContainer`|Associate volumes with containers.|

The available utilities vary by distribution. Refer to the release contents and command reference for the applicable options. Avoid placing passwords in scripts, command histories or logs; use the authentication mechanisms documented for your environment.

## Supported platforms

TapeTrack command-line software has been developed for Windows, Linux (Intel and ARM), AIX, HP-UX, IBM i, Solaris and z/OS. Not all utilities are available on every platform. The release assets identify the builds distributed through this repository.

## Documentation and support

* [TapeTrack website](https://www.tapetrack.com/)
* [Official TapeTrack documentation](https://docs.tapetrack.com/)
* [Command Line Utility Reference](https://rtfm.tapetrack.com/cli/introduction)
* [Report output formats](https://rtfm.tapetrack.com/technote/report_output_format)

For technical assistance, contact GazillaByte through your established TapeTrack support channel. Include the utility name, release version, operating system and relevant diagnostic output, with credentials and sensitive data removed.

## Licensing

TapeTrack is proprietary software developed by GazillaByte. Use of the software is subject to the applicable TapeTrack licence agreement. Public availability of compiled releases does not grant an open-source licence or rights to the underlying source code.

This repository is intended for software distribution and does not contain the proprietary TapeTrack source code.

\---

Copyright (c) GazillaByte. All rights reserved.
