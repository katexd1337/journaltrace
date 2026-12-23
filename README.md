<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=40&duration=2400&pause=1600&color=FFFFFF&center=true&vCenter=true&width=650&height=70&lines=JOURNALTRACE;DIGITAL+FORENSICS">
  <img alt="JournalTrace Digital Forensics" src="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=40&duration=2400&pause=1600&color=111111&center=true&vCenter=true&width=650&height=70&lines=JOURNALTRACE;DIGITAL+FORENSICS">
</picture>

A native Windows forensic timeline viewer for the NTFS USN Change Journal — no browser engine, no WebView2.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-111111?style=flat-square)
![Language](https://img.shields.io/badge/language-C%2B%2B-111111?style=flat-square&logo=cplusplus&logoColor=white)
![Architecture](https://img.shields.io/badge/architecture-x64-111111?style=flat-square)
![Focus](https://img.shields.io/badge/focus-Digital%20Forensics-111111?style=flat-square)
![Engine](https://img.shields.io/badge/engine-no%20WebView2-111111?style=flat-square)

<br>

https://github.com/user-attachments/assets/83e0e86c-bedd-4e4a-bf8a-ccb00720f3e6

</div>

## Overview

**You deleted it. It didn't leave.**

Every change on an NTFS volume leaves a mark — files created, renamed, overwritten, truncated, deleted and buried. Windows writes it down in the USN Change Journal. **JournalTrace** reads that ledger and puts it in front of you: what changed, when it changed, where it lived, and every fact the journal kept on the way out.

No cloud. No account. No noise. Just the newest 30,000 journal records in one fast timeline — thirteen event types, nine facts per record, search, sort, filters and a record view that shows you everything. A native Windows utility built for the machine on your desk and the story still sitting on its disk.

Every action leaves evidence. Every file leaves a receipt. The past is still on disk — JournalTrace is how you read it.

## Features

- **Nothing stays hidden.** Every creation, deletion, rename, overwrite, truncation, and attribute or security change the journal recorded, collected into one timeline.
- **Thirteen ways to read a change.** Tick event types on and off with live counts — Created, Deleted, Renamed from, Renamed to, Data overwritten, Data extended, Data truncated, Stream changed, Info changed, Security changed, Hard link changed, Reparse changed, Other. One click to isolate a trail, one click to bring it all back.
- **Numbers before noise.** Stat cards put the totals on the table — records, created, deleted, renamed, and the day the journal was born.
- **Find the name, not the needle.** Type a file name into the search bar and watch the list strip itself down to the matches. `Ctrl+F` jumps straight into the bar and selects what's already there.
- **Sort it like you mean it.** Click any column for a natural, case-insensitive order — names sort the way a human reads them, not the way a machine spits them out.
- **Deep journal, zero drag.** The table handles the newest 30,000 records without breaking a sweat — scroll to the bottom, it keeps up.
- **Open the row. Get all nine facts.** Time, event, file name, reason, file reference, parent reference, source, USN, attributes — every field the journal holds, in one record view. Nothing hidden, nothing guessed.
- **Refresh, don't reset.** Run the scan again after new activity without losing the filters you set. The timeline updates; your view stays where you left it.
- **Deleted doesn't mean gone.** Isolate Deleted and the files someone thought were buried are still there — full path, full timestamp, still on record.
- **Runs on your machine. Only your machine.** A standalone Windows executable. No browser, no runtime download, no account, no network call. Evidence never leaves the box.
- **Reads the journal. Never touches it.** Read-only from first click to last — no edits, no trims, no cleared records, no cleanup.
- **Easy on the eyes, quiet on the system.** Respects Windows' reduced-motion preference and stays light while it works.

### How to use it

1. Launch **JournalTrace** as administrator on the Windows machine you're examining. It reads the NTFS volume journals and fills the timeline.
2. Narrow the field: tick event types on or off, type a file name into the search bar, click a column to sort.
3. Open any row for the full nine-field record.
4. Hit **Refresh** after new activity and watch the journal update in place — filters intact.

## Screenshots

Actual application UI. Captures were taken from the built-in HTML preview (`journaltrace.html`), which loads the deterministic 500-record sample dataset.

| Main interface | Event-type filter |
| :---: | :---: |
| ![Main interface](docs/screenshots/main.png) | ![Event-type filter](docs/screenshots/filter.png) |
| <sub>All records · 13/13 event types · 500 of 500</sub> | <sub>Data-stream types · 4/13 event types · 199 of 500</sub> |

| Search | Sort by file name |
| :---: | :---: |
| ![Search](docs/screenshots/search.png) | ![Sort by file name](docs/screenshots/sort-file.png) |
| <sub>Search <code>journaltrace</code> · 39 of 500</sub> | <sub>Natural sort on File name · 500 of 500</sub> |

| Sort by event | Deleted only |
| :---: | :---: |
| ![Sort by event](docs/screenshots/sort-event.png) | ![Deleted only](docs/screenshots/deleted.png) |
| <sub>Natural sort on Event · 500 of 500</sub> | <sub>Deleted only · 1/13 event types · 57 of 500</sub> |

| Record details | Deleted `.exe` search |
| :---: | :---: |
| ![Record details](docs/screenshots/record-details.png) | ![Deleted .exe search](docs/screenshots/deleted-exe-search.png) |
| <sub>Record modal · all nine fields</sub> | <sub>Deleted + <code>cheat.exe</code> · 2 of 500</sub> |

## Requirements

| Component | Requirement |
| --- | --- |
| OS | Windows 10 / Windows 11 |
| Architecture | x64 |
| Runtime | Windows inbox Direct2D + DirectWrite — no WebView2, no browser engine |
| Privileges | Administrator elevation (requested by the manifest) to open a volume handle and query the USN journal |
| Build tools | Visual Studio 2022 / MSVC (`/std:c++17 /O2 /MT`, static CRT) |
| SDK | Windows 10 / 11 SDK |

## Build

Compile the project using:

```bat
build.bat
```

The build script locates Visual Studio through `vswhere`, compiles `src\journaltrace.rc` to embed `journaltrace.html` as an `RCDATA` resource, and compiles the C++ sources with MSVC, linking only against Windows system libraries (`d2d1`, `dwrite`, `advapi32`, `comdlg32`, `gdi32`, `ole32`, `oleaut32`, `shell32`, `user32`, `version`). The executable is produced at `build\JOURNALTRACE.exe`.

The release is a standalone executable: no internet connection, no WebView2 Runtime and no separate development environment are required on the target machine.

### Usage

1. Run `build\JOURNALTRACE.exe` as administrator. JournalTrace opens the NTFS volume journals, scans the change journal and fills the timeline.
2. Filter by event type, search by file name, sort any column and open a row to inspect all nine record fields.
3. Press **Refresh** to scan again after new activity.

For a quick tour without touching a real volume, open `journaltrace.html` directly in a modern browser.

## Data source

JournalTrace reads the live NTFS USN Change Journal through the volume handle:

```text
\\.\<Volume>    →    FSCTL_QUERY_USN_JOURNAL    →    FSCTL_READ_USN_JOURNAL
e.g. \\.\C:
```

For forensic cross-checking, the same records are stored on disk in the journal streams of the volume:

```text
<Volume>\$Extend\$UsnJrnl:$J      change journal records
<Volume>\$Extend\$UsnJrnl:$Max    maximum size and allocation delta
```

Each journal record carries a USN, timestamp, reason mask, source info, file reference number, parent file reference number and file name. JournalTrace parses `USN_RECORD_V2` and `USN_RECORD_V3` entries, maps the reason flags to 13 event types, and keeps the newest 30,000 records in memory. The journal is read only — JournalTrace never modifies, trims or deletes it.

`journaltrace.html` also runs standalone in a browser as a preview: it generates 500 deterministic sample USN records across all 13 event types so every control can be exercised. Inside `JOURNALTRACE.exe` only real scanned journal records are shown; the preview sample generator never runs in the native host path.

## Timestamp interpretation

USN record timestamps are 64-bit Windows FILETIME values — 100-nanosecond intervals since 1601-01-01 00:00:00 UTC — recorded in UTC.

JournalTrace interprets these values into readable date and time during forensic examination. UTC is the underlying reference; note the display time zone before correlating timestamps with artifacts that use a different time basis.

## Forensic notes

- The USN Change Journal is a rolling log, not a complete execution history. Records are retained within the journal's configured maximum size; older records are overwritten as the journal wraps.
- Deleted-file records stay in the journal after the file itself is gone, until they are overwritten, trimmed or the journal is reset.
- `USN_REASON_*` values are bit flags: one record can report multiple reasons. JournalTrace maps reasons into 13 event types for presentation; the mapping is a readable grouping, not a one-to-one replacement for the raw mask.
- File reference numbers are volume-local and can be reused after the original file object is deleted. Use the parent reference number and file name to establish context.
- The journal can be deleted or reset, and not every NTFS volume has an active journal. Missing records do not establish that a file or executable was never created, modified or deleted.
- The journal covers only the NTFS volume it belongs to. Activity on other volumes or non-NTFS file systems is not represented.
- Timestamps come from the system clock; account for clock skew and time zone when building a timeline.
- Use JournalTrace alongside other artifacts — `$MFT`, `$LogFile`, raw `$UsnJrnl:$J` parsing, Event Logs and the rest of the evidence set — when reconstructing system activity.
- The screenshots in this README come from the HTML preview and therefore show the 500-record sample dataset (`Preview · 500 sample records` in the footer), not live volume data.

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
