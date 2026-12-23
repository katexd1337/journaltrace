<div align="center">

# JournalTrace

**Every deletion leaves a record. Nothing stays hidden.**

A self-contained native Win32 forensic timeline viewer for the Windows NTFS USN Change Journal — no browser engine, no WebView2. Reads live USN records, maps them to 13 event types, and gives you live filters, search, natural sorting, a nine-field record modal and a virtualized 30,000-record table, drawn by its own C++ HTML/CSS engine and Direct2D painter.

[Detailed app README](app/README.md) · [Release notes](RELEASE_v1.0.0.md) · [Issues](../../issues) · [Showcase film](../../releases/latest)

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-000000?style=flat-square)
![C++17](https://img.shields.io/badge/C%2B%2B-17-000000?style=flat-square)
![No WebView2](https://img.shields.io/badge/browser%20engine-none-000000?style=flat-square)
![Film](https://img.shields.io/badge/film-77.803%20s%20%C2%B7%201920%C3%971080%20%C2%B7%2030%20fps-000000?style=flat-square)
![Release](https://img.shields.io/badge/release-v1.0.0-000000?style=flat-square)

<img src="docs/media/01-ledger-opener.jpg" alt="JournalTrace Showcase — Ledger opener: 500 records, 13 event types, journal created 2026-11-26" width="100%">

</div>

---

## Türkçe özet

**JournalTrace**, Windows NTFS USN Change Journal'ını okuyan bağımsız bir Win32 adli zaman çizelgesi görüntüleyicisidir. Canlı USN kayıtlarını okur, 13 olay türüne eşler; istatistik kartları, canlı filtreler, arama, doğal sıralama, dokuz alanlı kayıt modalı ve 30.000 kayıtlık sanal tablo sunar. Arayüz tek bir `journaltrace.html` dosyasında tanımlıdır; uygulama bu sayfayı kendi C++ HTML/CSS yerleşim motoru ve Direct2D/DirectWrite boyama katmanıyla piksel piksel çizer. Tarayıcı motoru, WebView2 SDK'sı veya WebView2 Runtime kullanılmaz.

---

## What is JournalTrace?

JournalTrace reads the NTFS USN Change Journal on a live Windows volume and turns it into a filterable forensic timeline. The entire UI lives in one HTML file, `journaltrace.html`, which is embedded into the executable as an `RCDATA` resource at build time and rendered by a built-in C++ layout and painting engine.

- **No browser engine at build time or run time.** The executable links only Windows inbox libraries (`d2d1`, `dwrite`, `advapi32`, `comdlg32`, `gdi32`, `ole32`, `oleaut32`, `shell32`, `user32`, `version`).
- **Native USN backend.** Enumerates NTFS volumes, opens the volume handle, queries the journal with `FSCTL_QUERY_USN_JOURNAL`, reads records from the first available USN with `FSCTL_READ_USN_JOURNAL`, parses `USN_RECORD_V2` / `USN_RECORD_V3` (file name, reason flags, attributes, file and parent reference numbers, USN, timestamp), maps reasons to 13 event types, and keeps the newest 30,000 records. Scanning runs on a worker thread; **Refresh** runs it again.
- **Own UI runtime.** HTML parser and DOM tree, CSS parser with custom properties, `var()`, `:checked`, `:hover`, `:active`, `:focus-within`, `:nth-child`, `:has()` and `@media (max-width: 900px)`, flex/grid layout subset, hit testing, scrollbars, and a row-pooled virtualized table.
- **Self-contained HTML preview.** Opened directly in a browser, `journaltrace.html` generates 500 deterministic sample USN records across all 13 event types so every control can be exercised without touching a volume. Inside `JOURNALTRACE.exe` only real scanned journal records are shown; the sample generator never runs in the native host path.
- **Motion with a brake.** Title and byline type on with a blinking caret, stat cards count up, rows and modal fields rise in staggered, the Refresh toast slides in — all skipped when the OS requests reduced motion.
- **Ship-ready film.** The same UI is the subject of the 77.803 s showcase film in this repository, rendered from real HTML-preview captures.

### App preview

<img src="docs/media/00-app-preview.jpg" alt="JournalTrace HTML preview — 500 records, 13 event types, stats cards, filters and virtualized table" width="100%">

*The deterministic HTML preview of `journaltrace.html` (500 sample records, 13 event types, Deleted-only searches, record modal).*

---

## The launch film

| | |
|---|---|
| **Title** | JournalTrace Showcase |
| **Runtime** | 77.803 s · 2,334 frames @ 30 fps |
| **Picture** | 1920×1080 · pure `#000000` / `#FFFFFF` · neutral channel spread 0 |
| **Video** | H.264 High, `yuvj420p`, CRF 15, 5.71 Mb/s |
| **Audio** | AAC 48 kHz stereo, 317 kb/s · 43 SFX cues |
| **Loudness** | −14.0 LUFS integrated · LRA 16.7 LU · true peak −3.9 dBFS |
| **File** | `JournalTrace_Showcase_1920x1080.mp4` · 58,715,510 bytes |
| **SHA-256** | `6D0245D443E2C32DA7154C52A5AED0B2A30F7513A6ED190B4DEC7C188CB295ED` |

The film runs through eight chapter labels in a locked kinetic system — Inter Tight headlines, outlined Archivo Black numerals, mono pills, 2 px borders, offset black shadows, a black ticker band, whip cuts and grain:

`01 INTRO` · `02 BRAND IDENTITY` · `03 SCANNING` · `04 ANALYSIS` · `05 RECOVERY` · `06 REPORTING` · `07 OUTRO` · `08 EXTRA MARJINAL`

**What happens on screen**

1. **Ledger opener (0–14.8 s).** Ghost `01` and mirrored glyph, the `JOURNAL` / `TRACE` masthead with the facts rail (`500 RECORDS LOADED`, `13 EVENT TYPES`, `2026-11-26 JOURNAL CREATED`), then a black ledger panel counting up `500` with Created 87, Deleted 57, Renamed 56, 199 data-stream types and 2026-11-26, and a three-band trace close with the `nothing stays hidden.` seal.
2. **Footage acts (14.8–48.27 s).** Real HTML-preview footage walks through launch, stats, the `199 of 500` data-type filter, search, sorting, Deleted-only, the nine-field record modal, Refresh, and the `cheat.exe` search. Focus rings, callout cards and side notes are drawn over the captured UI.
3. **The detect beat.** With the Deleted-only filter active, the search bar is typed `cheat.exe` exactly as typed — the fake cursor types `c`, `h`, `e`, `a`, `t`, `.`, `e`, `x`, `e`. The list resolves to **2 of 500 records**, both Deleted:
   - `2026-12-17 07:53:19` · Deleted · `C:\Users\kate\Downloads\cheat.exe`
   - `2026-11-27 14:10:18` · Deleted · `C:\Users\kate\Documents\cheat.exe`

   The callout reads `FOUND — “CHEAT.EXE” / 2 of 500`; the marginal note reads `MARGINAL — FOUND IN DELETED / cheat.exe, still on record. / Two deleted copies. One search bar. The journal kept both.`
4. **Data finale (48.27–63.07 s).** Report sheet, event-type ledger (counts 87 · 57 · 25 · 31 · 70 · 88 · 21 · 20 · 49 · 25 · 6 · 15 · 6), the 57 Deleted proof, and a 13-card recap built from real captured crops — including `2 of 500. / Deleted + “cheat.exe”.`
5. **Lockup, 08 slab and end card (63.07–77.8 s).** `JOURNALTRACE` lockup with `THE JOURNAL IN THREE NUMBERS` (`500` records read from the journal, `13` event types, `57` deleted events, `7` also match “exe”), the ALL-CAPS `08 EXTRA MARJINAL` slab, and the end card `every trace has a story.`

**Gallery**

| | |
|---|---|
| <img src="docs/media/02-detect-cheat-exe.jpg" alt="Detect beat: cheat.exe search with 2 of 500 callout and marginal note"> | <img src="docs/media/03-search-deleted.jpg" alt="Recap card 10: 2 of 500, Deleted + cheat.exe"> |
| *Detect beat — HTML preview search, result rings, `FOUND — “CHEAT.EXE” 2 of 500` and the marginal side note.* | *Recap card 10 — `2 of 500. / Deleted + “cheat.exe”.` with the cropped search bar and rows.* |
| <img src="docs/media/04-nothing-stays-hidden.jpg" alt="Closing card: Nothing stays hidden."> | <img src="docs/media/05-lockup.jpg" alt="Lockup: JOURNALTRACE with The Journal in Three Numbers"> |
| *Closing card — `Nothing stays hidden.`* | *Lockup — `JOURNALTRACE` and `THE JOURNAL IN THREE NUMBERS`.* |
| <img src="docs/media/06-end-card.jpg" alt="End card: every trace has a story."> | <img src="docs/media/social-preview-1280x640.jpg" alt="Social preview 1280×640"> |
| *End card — `every trace has a story.`* | *Social preview (1280×640).* |

---

## Data on screen

Every number, date, path and count in both the app preview and the film comes from the deterministic USN sample dataset embedded in `journaltrace.html` and re-read from the capture state. No invented values, no placeholder totals.

| Field | Value |
|---|---|
| Records | 500 |
| Event types | 13 |
| Created | 87 |
| Deleted | 57 |
| Renamed | 56 (Renamed from 25 / Renamed to 31) |
| Data-stream types | 199 (extended 88 · overwritten 70 · truncated 21 · stream changed 20) |
| Journal created | 2026-11-26 |
| All `.exe` matches | 67 |
| Deleted `.exe` matches | 7 (`7 ALSO MATCH “EXE”`) |
| `cheat.exe` matches, all rows | 13 |
| `cheat.exe` + Deleted only | 2 (`2 of 500 records`, `1/13 event types`) |

---

## Features

**Application**

- Native C++ USN Journal backend on a worker thread; live scan, Refresh rescan, newest 30,000 records.
- 13 event-type filters with live counts, All / None actions, stats cards (records, created, deleted, renamed, journal created date).
- Search box with caret, selection and `Ctrl+F` focus / select-all, debounced filtering.
- Natural case-insensitive sorting on every column; virtualized table with row pool; hover states.
- Record-details modal with all nine fields (Time, Event, File name, Reason, File reference, Parent reference, Source, USN, Attributes), Escape / backdrop close.
- Scrollbar lane with wheel scrolling, Refresh toast, empty state and footer status line.
- Default client area 1452×946 at 96 DPI, centered and clamped to the desktop work area; DPI-aware v2 window host.

**HTML preview**

- Opens straight from disk with zero external requests or assets.
- Deterministic 500-record generator across all 13 event types, including the `cheat.exe` entries used in the film.
- Mirrors the native interactions: title/byline type-on, blinking caret, stat count-ups, staggered rows, modal, filter states, toast, reduced-motion handling.

**Film pipeline**

- Frozen production kit in `KIT/`: style contract, capture recorder (headless Chromium over CDP), crop generator, render script and QA gates.
- HyperFrames 0.10.63 renders the opener (444 frames) and the end act (442 frames) from HTML + GSAP timelines.
- Remotion 4.0.551 + React 19.3.1 + TypeScript 5.9.3 compose the 2,334-frame master on a pure black-and-white root (`filter: grayscale(1)`, `#000000` / `#FFFFFF` only).
- 43 SFX cues timed in `src/audio.ts` (`SFX_GAIN = 1.35`), single-music-bed mix with a low first 14.8 s and a full drop on frame 444.
- Real PNG crops from the capture feed the finale recap cards and modal shots.

---

## Repository layout

```text
journaltrace/
├─ app/                         # Native Win32 application
│  ├─ journaltrace.html         # UI source of truth: markup, CSS and page script
│  ├─ src/                      # C++17 sources (dom, css, layout, paint, app, journal, util, main)
│  ├─ build.bat                 # one-step MSVC build
│  ├─ build/                    # build output (git-ignored; exe attached to Releases)
│  ├─ .gitignore
│  └─ README.md                 # detailed app documentation
├─ KIT/                         # Frozen showcase film kit
│  ├─ README.md                 # reproducible pipeline
│  ├─ STYLE.md                  # locked style contract
│  ├─ render.ps1                # full Remotion render
│  ├─ capture/                  # headless Chromium CDP recorder, cursor, encoder, crop maker, scenarios
│  └─ qa/                       # audio_qa.js, final_sheet.py, neutral_final.py, color_scan.py, tone_qa.py
├─ films/
│  └─ journaltrace/
│     ├─ BRIEF.md               # film brief
│     ├─ hf-act1/index.html     # HyperFrames opener (444 frames)
│     ├─ hf-end/index.html      # HyperFrames lockup + 08 slab + end card (442 frames)
│     ├─ showcase/              # Remotion project (src/, public/, package.json, remotion.config.ts)
│     └─ qa/                    # contact sheets, stills, audio + neutral QA logs
├─ docs/media/                  # README and social-preview images (real film frames / preview capture)
├─ RELEASE_v1.0.0.md            # GitHub release body
├─ DESCRIPTION.md               # repo description, topics and share copy
├─ .gitignore
├─ README.md
└─ LICENSE                      # required: choose MIT / Apache-2.0 / proprietary
```

---

## Build and run

### Requirements

- **App:** Windows 10/11 x64; Visual Studio 2022 (or Build Tools) with **Desktop development with C++** and a Windows 10/11 SDK. Administrator elevation is requested by the app manifest to open a volume handle for `FSCTL_READ_USN_JOURNAL`.
- **HTML preview:** any modern browser. No server, no dependencies.
- **Film pipeline:** Node.js `^20.19.0 || ^22.13.0 || >=24`, Python 3 with Pillow (`python -X utf8`), `ffmpeg` / `ffprobe` on PATH, PowerShell. HyperFrames is invoked through `npx --yes hyperframes@0.10.63`; Remotion is pinned in `films/journaltrace/showcase/package.json`.

### App

```powershell
cd app
.\build.bat
# -> app\build\journaltrace.exe
```

`build.bat` locates Visual Studio through `vswhere`, compiles `src\journaltrace.rc` to embed `journaltrace.html` as an `RCDATA` resource, and compiles the C++ sources with MSVC (`/std:c++17 /O2 /MT`, static CRT). The only runtime requirement is Windows 10 or Windows 11 with Direct2D and DirectWrite — both inbox components.

Open `app\journaltrace.html` in a browser to run the standalone preview.

### Film — full pipeline

Run from the repository root:

```powershell
# 1. Capture the HTML preview with a synthetic cursor (writes captures/journaltrace)
node KIT\capture\record.js KIT\capture\scenarios\journaltrace.json --out captures\journaltrace

# 2. Encode selected frames to 2560x1600 @ 30 fps H.264 (CRF 14)
python -X utf8 KIT\capture\encode.py captures\journaltrace films\journaltrace\showcase\public\footage.mp4

# 3. Real PNG crops for the finale
python -X utf8 KIT\capture\make_crops.py captures\journaltrace KIT\capture\crops\journaltrace.json films\journaltrace\showcase\public\real

# 4. HyperFrames acts
cd films\journaltrace\hf-act1
npx --yes hyperframes@0.10.63 render . -o ..\showcase\public\hyperframes\act1.mp4 --crf 14 --video-frame-format png
cd ..\hf-end
npx --yes hyperframes@0.10.63 render . -o ..\showcase\public\hyperframes\end.mp4 --crf 14 --video-frame-format png

# 5. Remotion master (1920x1080, 30 fps, 2,334 frames, H.264 CRF 15 slow, AAC 320k)
cd ..\..\..
powershell -NoProfile -ExecutionPolicy Bypass -File KIT\render.ps1 -FilmDir films\journaltrace -OutName showcase.mp4 -Crf 15 -Concurrency 6
# -> films\journaltrace\showcase\out\showcase.mp4
```

The capture path expects a local Chrome/Chromium headless shell (the kit falls back to Remotion's bundled headless shell when `CHROME_PATH` is unset) and consumes the `captures/journaltrace` output of step 1. The `url` field in `KIT\capture\scenarios\journaltrace.json` points at the local `journaltrace.html` (`app/journaltrace.html` once the repo is assembled) — update it if your checkout lives elsewhere. The film's soundtrack is not committed; supply `films/journaltrace/showcase/public/music.wav` and `public/sfx/` locally for a full render (`required: müzik dağıtım lisansı` or your own cleared track).

### Film — QA gates

```powershell
cd films\journaltrace\showcase
npx tsc --noEmit
node ..\..\..\KIT\qa\audio_qa.js out\showcase.mp4
python -X utf8 ..\..\..\KIT\qa\final_sheet.py out\showcase.mp4 ..\qa\sheets
python -X utf8 ..\..\..\KIT\qa\neutral_final.py out\showcase.mp4
ffprobe -v error -show_entries format=duration,size,bit_rate:stream=index,codec_name,codec_type,width,height,r_frame_rate,nb_frames,pix_fmt,sample_rate,channels -of default=nw=1 out\showcase.mp4
```

---

## Quality gates

Verified on the v1.0.0 master (`films/journaltrace/showcase/out/showcase.mp4`):

| Check | Result |
|---|---|
| TypeScript (`tsc --noEmit`) | exit 0 |
| Container | 1920×1080 · 30 fps · 2,334 frames · 77.803 s · H.264 High `yuvj420p` + AAC 48 kHz stereo |
| Loudness (EBU R128) | −14.0 LUFS integrated · LRA 16.7 LU · true peak −3.9 dBFS |
| Segment means (AAC master) | opener −32.4 dB · footage −16.5 dB · finale −15.9 dB · end act −17.0 dB |
| Neutrality | max channel spread **0** on every sampled frame (24 time points + 30 full stills) |
| Visual review | 33-frame contact sheet (every 2.4 s) + 30 full-resolution stills: opener, detect beat, finale recap, lockup, 08 slab, end card |
| SFX cues | 43, retimed to the revised opener and detect shot |
| App build | `build.bat` → `build\journaltrace.exe`, MSVC C++17 static CRT |

QA artefacts live in `films/journaltrace/qa/`: `sheets/sheet_1..3.jpg`, `rev/rev_sheet_1..4.jpg` plus 30 full stills, `audio_qa_rev.txt`, `neutral_rev.txt`, `rev_colorscan.txt`.

**Known limitations**

- The film shows the standalone HTML preview (`Preview · 500 sample records` footer), not the native `.exe` window; the preview generator is the exact same script that powers the browser preview.
- Native scanning needs an elevated process and an NTFS volume that has an active USN Change Journal.
- The bundled `vendor/WebView2` folder in the legacy app tree is an unused archive and is not referenced by the build.

---

## Credits

- **Design & build:** KATEXD1337 (`app` UI, C++ renderer, USN backend, film art direction).
- **Typography:** Inter Tight, Archivo Black, JetBrains Mono (SIL Open Font License).
- **Film tooling:** HyperFrames 0.10.63 (GSAP-driven acts), Remotion 4.0.551, React 19.3.1, TypeScript 5.9.3, headless Chromium over CDP.
- **Data:** `journaltrace.html` deterministic USN sample generator (500 records, 13 event types).

## License

`required: LICENSE` — choose and add a `LICENSE` file (MIT, Apache-2.0 or proprietary) before making the repository public. The third-party soundtrack is not part of this repository and must be licensed separately if you publish rendered video with it.
