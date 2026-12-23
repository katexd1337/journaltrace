 <div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=40&duration=2400&pause=1600&color=FFFFFF&center=true&vCenter=true&width=650&height=70&lines=JOURNALTRACE;DIGITAL+FORENSICS">
  <img alt="JournalTrace Digital Forensics" src="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=40&duration=2400&pause=1600&color=111111&center=true&vCenter=true&width=650&height=70&lines=JOURNALTRACE;DIGITAL+FORENSICS">
</picture>

A lightweight Windows forensic utility for analyzing Background Activity Moderator (BAM) execution artifacts.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-111111?style=flat-square)
![Language](https://img.shields.io/badge/language-C%2B%2B-111111?style=flat-square&logo=cplusplus&logoColor=white)
![Architecture](https://img.shields.io/badge/architecture-x64-111111?style=flat-square)
![Focus](https://img.shields.io/badge/focus-Digital%20Forensics-111111?style=flat-square)
![Access](https://img.shields.io/badge/registry-read--only-111111?style=flat-square)

<br>

https://github.com/user-attachments/assets/5a14a39d-135a-4f9d-b2b4-dd0dd7619910

</div>

## Overview

JournalTrace is a Windows digital forensics utility designed to examine Background Activity Moderator (BAM) registry artifacts.

BAM maintains execution-related information associated with Windows user accounts. JournalTrace analyzes these records to help identify executable paths, user SIDs, and recorded execution timestamps.

The goal is simple: turn raw Windows forensic artifacts into readable and structured information.

## Features

- BAM registry artifact analysis
- Executable path extraction
- User SID identification
- Windows FILETIME timestamp interpretation
- Execution record inspection
- Structured forensic data presentation
- Lightweight Windows application
- Standalone executable designed for offline operation

## Screenshots

_Add application screenshots here._

| Main interface | Forensic analysis |
| :---: | :---: |
| ![Main interface](docs/screenshots/main.png) | ![Analysis interface](docs/screenshots/analysis.png) |

<sub>Screenshots should represent actual application output.</sub>

## Requirements

| Component | Requirement |
| --- | --- |
| OS | Windows 10 / Windows 11 |
| Architecture | x64 |
| Runtime | Standalone packaged executable |
| Privileges | Administrator recommended |
| Build tools | Visual Studio 2022 / MSVC |
| SDK | Windows SDK |

## Build

Compile the project using:

```bat
build.bat
```

The build script initializes the Visual Studio compilation environment and produces the JournalTrace executable.

The intended release is a standalone executable that does not require an internet connection or a separate development environment on the target machine.

## Data source

JournalTrace focuses on the Windows Background Activity Moderator registry artifact.

Modern Windows versions:

```text
HKLM\SYSTEM\CurrentControlSet\Services\bam\State\UserSettings\<SID>
```

Older Windows layouts:

```text
HKLM\SYSTEM\CurrentControlSet\Services\bam\UserSettings\<SID>
```

The artifact contains user-associated executable entries and binary timestamp information.

## Timestamp interpretation

BAM execution timestamps use the Windows FILETIME format.

JournalTrace interprets these values to make execution-related timestamps readable during forensic examination.

Timestamps should be interpreted in their documented time zone, with UTC used as the underlying reference.

## Forensic notes

- BAM primarily provides the most recent recorded execution timestamp for an entry, not a complete execution history.
- User attribution is based on the associated Security Identifier (SID).
- Not every executable produces a BAM entry.
- Executables launched from network shares or removable media may not be represented.
- BAM records may be removed during Windows maintenance and boot processes.
- Missing records do not establish that an executable was never launched.
- BAM should be correlated with other forensic artifacts when reconstructing system activity.

## Project identity

**JOURNALTRACE**

`NOTHING DISAPPEARS. EVERYTHING LEAVES A TRACE.`

Developed by **KATEXD1337**.

---

<div align="center">

**KATEXD1337**

`DIGITAL FORENSICS / SOFTWARE ENGINEERING`

<sub>WE READ WHAT YOU TRIED TO ERASE.</sub>

</div>
