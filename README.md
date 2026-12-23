# JOURNALTRACE

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&height=180&color=000000&text=JOURNALTRACE&fontColor=FFFFFF&fontSize=48&fontAlignY=50&animation=fadeIn&desc=DIGITAL%20FORENSICS%20%2F%20EVIDENCE%20ANALYSIS&descAlignY=72&descSize=13" width="100%" />
</p>

<p align="center">
  <strong>NOTHING DISAPPEARS. EVERYTHING LEAVES A TRACE.</strong>
</p>

<p align="center">
  A Windows forensic utility focused on Background Activity Moderator (BAM) artifact analysis.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PLATFORM-WINDOWS-FFFFFF?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/LANGUAGE-C%2B%2B-FFFFFF?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/FOCUS-DIGITAL%20FORENSICS-FFFFFF?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/STATUS-IN%20DEVELOPMENT-FFFFFF?style=flat-square&labelColor=000000" />
</p>

---

## 01 / OVERVIEW

**JournalTrace** is a Windows-based digital forensics utility designed to analyze Background Activity Moderator (BAM) artifacts.

Built with a focus on precision, clarity, and forensic investigation, JournalTrace aims to make artifact examination more accessible through a dedicated analysis workflow.

Every trace matters. Every artifact has a story.

## 02 / FEATURES

- **BAM Analysis** — Examine Background Activity Moderator artifacts.
- **Artifact Extraction** — Retrieve available forensic information from BAM data.
- **Timestamp Analysis** — Inspect recorded activity timestamps.
- **Structured Results** — Present extracted information in a readable format.
- **Lightweight Architecture** — Designed for efficient Windows execution.
- **Standalone Execution** — Targeted as a portable executable without requiring a separate runtime installation.

## 03 / TECH STACK

| Component | Technology |
|---|---|
| Language | C++ |
| Platform | Windows |
| Build System | MSVC |
| Artifact | Windows BAM |
| Architecture | x64 |

## 04 / GETTING STARTED

### Download

Download the latest available build from the [Releases](../../releases) section.

### Run

1. Download the JournalTrace executable.
2. Place it in your preferred directory.
3. Run `JournalTrace.exe`.
4. Follow the application's analysis workflow.

No additional installation should be necessary for a properly packaged standalone release.

## 05 / BUILD FROM SOURCE

### Requirements

- Windows 10 / 11
- Visual Studio 2022
- MSVC C++ toolchain
- Windows SDK
- Resource Compiler

### Compilation

Clone the repository:

```bash
git clone https://github.com/KATEXD1337/JournalTrace.git
```

Navigate into the project directory:

```bash
cd JournalTrace
```

Run the build script:

```bat
build.bat
```

The compiled executable will be generated according to the project's build configuration.

## 06 / FORENSIC PURPOSE

JournalTrace is intended for legitimate digital forensic examination, artifact research, and system activity analysis.

Its purpose is to help investigators understand the traces left behind by Windows activity.

**Deleted doesn't mean gone.**

## 07 / DISCLAIMER

JournalTrace is provided for educational, research, and legitimate forensic purposes.

Users are responsible for ensuring that their use of this software complies with applicable laws and regulations.

## 08 / AUTHOR

<p align="center">
  <strong>KATEXD1337</strong>
  <br/>
  DIGITAL FORENSICS / SOFTWARE ENGINEERING
</p>

<p align="center">
  <code>WE READ WHAT YOU TRIED TO ERASE.</code>
</p>

---

<p align="center">
  <sub>JOURNALTRACE — NOTHING STAYS HIDDEN.</sub>
</p>
