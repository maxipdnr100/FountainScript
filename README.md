# FountainScript
FountainScript is a fast, clean, fully offline screenwriting app for Android, built for people who write screenplays in plain text Fountain. It parses Fountain as you type, detects scenes, action and dialogue, keeps your projects organised, and exports a properly paginated PDF — plus TXT, Fountain and Final Draft files. Everything runs on the device: no account, no cloud, no ads, no tracking, no subscription. Available in English, Spanish (Spain) and Spanish (Argentina), in light and dark themes, and it hands your script to its companion app FountainSet with one button when you want to turn it into a technical script or shot list.

<p align="center">
  <img width="192" height="192" alt="logo-192" src="https://github.com/user-attachments/assets/ac95e7f9-6620-4f6d-9f8a-79130aa4151d" />
</p>

<p align="center">
  <b>A fast, clean, offline screenwriting app for Android and Windows.</b><br>
  Write in Fountain. See your pages. Export a real screenplay PDF.<br>
  No ads. No account. No cloud. No tracking.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Android%205.0%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-3.24-02569B?logo=flutter&logoColor=white">
  <img alt="Version" src="https://img.shields.io/badge/version-3.0.5-blue">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
  <img alt="Offline" src="https://img.shields.io/badge/offline-100%25-informational">
</p>

<!-- Optional dynamic badges: uncomment and replace YOURNAME/FountainScript once the repo is public.
<p align="center">
  <a href="https://github.com/YOURNAME/FountainScript/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/YOURNAME/FountainScript?label=release"></a>
  <a href="https://github.com/YOURNAME/FountainScript/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/YOURNAME/FountainScript/total"></a>
  <a href="https://github.com/YOURNAME/FountainScript/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/YOURNAME/FountainScript"></a>
</p>
-->

---
<p align="center">
  <img width="1024" height="500" alt="feature-graphic-1024x500" src="https://github.com/user-attachments/assets/b02b1bc4-39ca-45d5-85df-0402b29b85be" />
</p>

**FountainScript** is a screenwriting app for Android that works on `.fountain` files: plain text, no lock-in, no proprietary format. It is built for writers who want a small tool that opens instantly, never loses a word, and prints a screenplay that looks like a screenplay.

**Version 3.0.5 is the first public, distributable release.** It is the version documented and linked here.

- **No network.** The release build requests no internet permission. Parsing, pagination, statistics and PDF generation all happen on the device.
- **No account, no ads, no telemetry, no subscription.** There is nothing to sign up for and nothing to pay.
- **Your files stay plain text.** A project is a set of `.fountain` files you can open in any other Fountain editor.
- **Works with [FountainSet](#fountainset-integration)**, a separate companion app for technical scripts and shot lists — one button sends the current script across.

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Installation](#installation)
- [How to use](#how-to-use)
- [Fountain syntax examples](#fountain-syntax-examples)
- [Export](#export)
- [FountainSet integration](#fountainset-integration)
- [Languages](#languages)
- [Privacy](#privacy)
- [Building from source](#building-from-source)
- [Roadmap](#roadmap)
- [License](#license)
- [Credits](#credits)

## Features

### Writing

- **Fountain, as you type.** Title page, scene headings, action, character cues, dialogue, parentheticals, transitions, sections, synopsis, centred text, notes, boneyard comments, dual dialogue, forced elements, page breaks, line breaks, bold/italic/underline and explicit scene numbers.
- **Live syntax highlighting** for every element, in light and dark themes.
- **Smart keys.** `Enter` moves from a character cue to dialogue and from dialogue to the next element; `Tab` cycles through element types.
- **Character autocomplete**, learned from the script you are writing.
- **Find & replace**, undo/redo, and a word / scene / page counter under the editor.
- **Focus mode** that dims everything except the line you are on, with optional typewriter centring.
- **Autosave** on a configurable interval, or manual save only if you prefer. Nothing is written behind your back.
- **Fast and stable on a phone.** Keystroke analysis is limited to the paragraph under the cursor; the full analysis waits until you pause, so a long script does not turn typing into a slideshow.

### Structure and analysis

- **Scene, action and dialogue detection** — a scene navigator lists every scene (with search) and jumps to it.
- **Projects** for Movie, TV Series, Novel, Short Film and Trilogy, each with Acts / Seasons-Episodes / Parts-Chapters, drag-and-drop ordering, and one continuous script on export.
- **Breakdown** of characters, props and other tags from scene-heading tags such as `#MIKE #GUN`, with a tap-to-jump list and export to PDF or Excel.
- **Stats and facts**: pages, scenes, words, characters, dialogue and action percentages, per-act pages, INT/EXT and DAY/NIGHT splits, longest and shortest scene, most used words.
- **Versions**: save a named version of a project, open it as a copy, rename it, delete it, or restore it — the current text is saved as a version first, so nothing is lost.
- **Import** `.fountain`, `.txt`, Final Draft `.fdx` and `.docx` (with best-effort detection for Word files).
- **Backup and restore** through the system file picker, so the archive goes wherever you choose — a folder on the phone, an SD card or a synced drive. There is no account and no server.

### Production (optional, per project)

- **Revision colours** for this draft, marked in the editor, the preview and the PDF.
- **Locked page numbers**, so pages that already exist keep their numbers and new pages take `12A`-style labels.
- **Breakdown tags** kept out of the preview and PDF unless you ask for them.

### Export

- **PDF** with real screenplay pagination: US Letter or A4, Courier Prime 12 pt, correct margins, `(MORE)` / `(CONT'D)`, dual dialogue, scene numbers, page numbers, title page.
- **TXT**, **Fountain** and **Final Draft (`.fdx`)**, plus a **`.zip` project archive**.
- **Watermark** (text, opacity, placement, colour) and **page colours** in the industry revision palette.
- **Share** the result to any app on the device.

### App

- **English, Spanish (Spain) and Spanish (Argentina)**, switchable at any time.
- **Light and dark theme** with ten accent colours.
- **Android 5.0 and newer**, no internet permission, ~24 MB.
- **Works with FountainSet** — see [below](#fountainset-integration).

## Screenshots

<p align="center">
  <img width="1080" height="1920" alt="03_breakdown_1080x1920" src="https://github.com/user-attachments/assets/64749674-205c-4823-92d9-847a6982da37" />
  <img width="1080" height="1920" alt="02_preview_1080x1920" src="https://github.com/user-attachments/assets/fc28f552-dc01-47c6-a4bb-292eb83ae939" />
  <img width="1080" height="1920" alt="01_editor_1080x1920" src="https://github.com/user-attachments/assets/4486aeb0-80d2-4cc4-88e4-a87a16f57b96" />
</p>

<p align="center">

  <img width="1080" height="1920" alt="06_about_1080x1920" src="https://github.com/user-attachments/assets/71ed28f1-ee1d-443b-a04a-1887e57315a1" />
  <img width="1080" height="1920" alt="05_settings_1080x1920" src="https://github.com/user-attachments/assets/0dbab957-0f82-404a-b301-9e110c87b860" />
  <img width="1080" height="1920" alt="04_export_1080x1920" src="https://github.com/user-attachments/assets/b19e594c-ba88-49c5-82bd-d1c500b10c0a" />

</p>

> The screenshots in `docs/screenshots/` are real renders of the app's own widgets, not mockups. They are captured on a 720×1280 render surface and shown here at 240 px wide.

## Installation

### Android (APK)

1. Open the [latest release](https://github.com/YOURNAME/FountainScript/releases/latest) and download **`FountainScript-3.0.5-release.apk`**.
2. Open the file on the phone. Android asks to allow installs from this source — allow it once.
3. Install and open **FountainScript**. It needs no internet connection and no account.

Requirements: Android 5.0 (API 21) or newer, about 25 MB of free space. The APK is signed, so it installs normally on any device without developer options.

**Verify the download** (optional):

~~~bash
sha256sum FountainScript-3.0.5-release.apk
# 498737fc99bf0843886f78478824c19fd4c8be836b8f677f4aa3a163f641f92f
~~~

**Updating** from an earlier build: install the new APK over the old one — do not uninstall first. The package name (`com.fountainscript.fountainscript`) and the signing key never change, and projects, settings and versions live in the app's own storage, so nothing is lost.

The APK is distributed only through GitHub Releases, never committed to the repository.

## Install on Windows

1. Download `FountainScript-Setup-3.0.5.exe` and run it. No account, no runtime
   and no Flutter installation is needed — the engine and every DLL ship inside.
2. Windows SmartScreen may say *"Windows protected your PC"* the first time,
   because the executable is not code-signed: **More info → Run anyway**.
3. Prefer no installer? Unzip `FountainScript-3.0.5-portable.zip` anywhere —
   a USB stick works — and double-click `FountainScript.exe`. Keep the whole
   folder together: the `.exe` next to its DLLs and `data\` folder.

On Windows the app behaves like a desktop program: the window is resizable (your
last size and position are remembered, minimum 1100×700), the layout uses the
extra width, file dialogs are the native Windows ones, and the shortcuts are
`Ctrl+N` new project, `Ctrl+O` open, `Ctrl+S` save, `Ctrl+Z` / `Ctrl+Shift+Z`
undo/redo, `Ctrl+F` find, `Ctrl+E` export PDF. Right-clicking in the editor gives
Cut / Copy / Paste / Select All.

Project files are mirrored as plain `.fountain` files in
`Documents\FountainScript\`, exports go to `Documents\FountainScript\Exports\`;
both folders can be changed in Settings. To move work between devices, open or
import the `.fountain` file, or restore a backup `.zip` created on Android.

## How to use

1. **Create a project.** Choose Movie, TV Series, Novel, Short Film or Trilogy, give it a title and author. Every new project starts with a title page and `FADE IN:`.
2. **Write.** Type `INT. HOUSE - DAY` and it becomes a scene heading; an all-caps line becomes a character cue; a blank line separates elements. The Preview tab shows the paginated pages at any time.
3. **Check the numbers.** The counter under the editor shows words, scenes and pages; Stats shows dialogue/action balance, character breakdowns and timings.
4. **Tune the page** in Setup: paper size, margins, headers, `CONT'D`, dual dialogue, text styles, watermark and page colours. The defaults match a standard spec script.
5. **Export** a PDF, TXT, Fountain or Final Draft file, then share it — or press **Send to FountainSet** to continue in FountainSet.
6. **Keep safe copies** with Versions (named drafts inside the project) and with backup/restore through the system file picker.

## Fountain syntax examples

A complete, correct Fountain page:

~~~fountain
Title: The Long Night
Credit: Written by
Author: Your Name
Draft date: 3 December 2026
Contact: you@example.com

INT. KITCHEN - NIGHT

Rain on the window. A kettle ticks as it cools.

MIKE
(quietly)
You said you'd call.

SARAH
I know what I said.

She puts the cup down.

> CUT TO:

EXT. STREET - CONTINUOUS

Mike crosses the road. A car passes.

[[A note for the writer, not printed.]]

/* A boneyard comment, also not printed. */

INT. CAR - NIGHT #MIKE #KEYS

SARAH
(shouting)
Drive!
~~~

What FountainScript recognises:

| Element | How to write it |
|---|---|
| Scene heading | `INT.` / `EXT.` / `EST.` / `I/E.` + location + ` - ` + time, or a line starting with `.` |
| Action | Any plain paragraph |
| Character | An all-caps line above dialogue, or `@MIKE` to force it |
| Dialogue | The lines under a character cue |
| Parenthetical | `(quietly)` between cue and dialogue |
| Transition | `CUT TO:` / `FADE OUT.`, or `> CUT TO:` |
| Dual dialogue | `^` at the end of the second character's dialogue block |
| Section / synopsis | `# Act One`, `= A short summary` |
| Centred text | `> THE END <` |
| Note / boneyard | `[[note]]`, `/* comment */` |
| Page break | `===` |
| Bold / italic / underline | `**bold**`, `*italic*`, `_underline_` |
| Scene number | `INT. HOUSE - DAY #12A#` |
| Breakdown tag | `INT. CAR - NIGHT #MIKE #KEYS` |

Full syntax reference: [fountain.io](https://fountain.io/syntax).

## Export

| Format | Extension | What you get |
|---|---|---|
| PDF | `.pdf` | A paginated screenplay: title page, 12 pt Courier Prime, 1"/1.5" margins, page numbers, `(MORE)` / `(CONT'D)`, dual dialogue, scene numbers, optional watermark and revision page colours |
| Plain text | `.txt` | The script as readable text, no formatting |
| Fountain | `.fountain` | The project merged into one clean Fountain document |
| Final Draft | `.fdx` | Final Draft XML with title page and paragraph types, for Final Draft and compatible apps |
| Project archive | `.zip` | Every document plus settings, for backup or moving to another device |

Every export can be shared straight to any app on the device, and each PDF export also stores an automatic version of the project so you can go back to exactly what you sent.

## FountainSet integration

**FountainSet** is a separate app, by the same author, for the next stage of the work: the technical script and the shot list. FountainScript is the writing side; FountainSet reads the script you wrote.

- The **Export** tab has a **Send to FountainSet** button, and the project list's ⋮ menu has the same action.
- It first saves the project — so what is sent is exactly what you see, never an older save — then hands the current `.fountain` file to FountainSet.
- FountainSet opens with the script loaded. No copy-paste, no file manager, no email to yourself.
- **FountainSet is not required.** If it is not installed, FountainScript says *"Install FountainSet to use this"* and nothing else happens: no crash, no redirect to a store, no data leaves the device.
- FountainSet's package name is `com.fountainset.fountainset`.

FountainScript is fully usable on its own. The hand-off is a convenience for people who also use FountainSet.

## Languages

| Language | Code | Notes |
|---|---|---|
| English | `en` | Default |
| Español (España) | `es-ES` | Neutral Spanish, "tú" |
| Español (Argentina) | `es-AR` | "vos" in the guide and tutorial prose; buttons stay neutral |

The language is chosen on first launch, before the tutorial, saved, and can be changed at any time in Settings. The whole interface is localised — screens, dialogs, the Fountain guide, the tutorial, error messages and export labels. Script text itself is never translated: it is your file.

Adding a language is a normal Flutter localisation job: copy `lib/l10n/app_en.arb`, translate the values, then run `flutter gen-l10n`.

## Privacy

- **Offline by design.** The release build does not request the `INTERNET` permission. There is no analytics, no crash reporting, no advertising SDK, no Firebase, no Google services and no tracking of any kind.
- **No account.** No email, no login, no identifier, no device fingerprint.
- **No cloud.** Projects, versions, settings and backups live in the app's own storage or in a file you export. FountainScript never uploads anything.
- **No ads and no in-app purchases.** Nothing is gated, nothing expires, there is no upsell.
- **The only outbound action** is opening a link you tap yourself (the Fountain syntax site, the store page for a rating, or a share sheet) in your browser — an ordinary intent, not a network call from the app.

## Building from source

Requirements: **Flutter 3.24** or newer (Dart 3.4+), **JDK 17**, **Android SDK 34**.

~~~bash
git clone https://github.com/YOURNAME/FountainScript.git
cd FountainScript
flutter pub get
flutter analyze
flutter test
flutter build apk --release
~~~

The APK is written to `build/app/outputs/flutter-apk/app-release.apk`.

**Signing.** Release signing reads `android/key.properties` when that file exists; it is not part of the repository, and neither is the keystore. To produce a release build with your own key, create `android/key.properties`:

~~~properties
storePassword=your-store-password
keyPassword=your-key-password
keyAlias=your-key-alias
storeFile=your-keystore.jks
~~~

and place the keystore in `android/` (the `storeFile` path is relative to that folder). Without `key.properties`, the build falls back to the Flutter debug key so a fresh clone still compiles — the resulting APK installs fine, but Android treats it as a different signer from the official release, so it will not update an installed copy of FountainScript.

**Note on the Windows target:** add `sqlite3.dll` next to the executable, or add `sqlite3_flutter_libs` to `pubspec.yaml` and rebuild.

## Roadmap

Planned, in no particular order, and with no dates promised:

- A virtualised editor for very long scripts, so typing stays instant at 300+ pages.
- Packaging for F-Droid.
- More interface languages.
- Better keyboard support on tablets and Chromebooks.
- Optional FountainSet round-trip (send, edit in FountainSet, come back).

Feature requests and bug reports are welcome in [Issues](https://github.com/YOURNAME/FountainScript/issues).

## License

FountainScript is released under the **MIT License** — see [LICENSE](LICENSE). You may use, copy, modify, merge, publish, distribute, sublicense and sell copies, provided the copyright notice and permission notice are kept.

The PDF layout and the Fountain parser are a Dart translation of [Afterwriting](https://github.com/ifrost/afterwriting-labs) by Piotr Jamróz (MIT). Its notice, and the OFL notice for the bundled Courier Prime fonts, are reproduced in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and inside the app under *About ▸ Open source licenses*.

## Credits

- **Afterwriting** — Piotr Jamróz — the reference implementation of the Fountain parser, the page liner and the print profiles. MIT.
- **Courier Prime** — Quote-Unquote Apps — the bundled typeface. SIL Open Font License 1.1.
- **Flutter** and the Dart team, plus the open-source packages this app depends on (`flutter_riverpod`, `pdf`, `sqflite`, `file_picker`, `share_plus`, `path_provider`, `package_info_plus`, `archive`, `intl`, `url_launcher`).
- **Fountain** — the plain-text screenplay format, and the community that keeps it simple.
- Created and maintained by **MÁXIMO PEDERNERA**. With love from Argentina.

---

<p align="center"><sub>Write it in plain text. Keep it on your device.</sub></p>
