<p align="center">
  <img src="docs/img/logo-256.png" width="128" alt="Ion Code logo">
</p>

<h1 align="center">Ion Code</h1>

<p align="center"><b>A Hyper-Hackable Text Editor for the AI Era</b><br>Based on Pulsar and Atom</p>

<p align="center">
  <a href="https://idarkion.github.io/ion-code/">Website</a> ·
  <a href="https://github.com/IDarkion/ion-code/releases/latest">Download</a> ·
  <a href="https://github.com/IDarkion/ion-code/issues">Report an issue</a>
</p>

![Ion Code Nightly with the live Markdown editor and its toolbar (One Dark)](docs/img/markdown-dark.png)

Ion Code is a portable text editor for Windows built from the official [Pulsar](https://github.com/pulsar-edit/pulsar) releases (Pulsar 1.133.1, Electron 32). It keeps everything Pulsar can do (packages, themes and the package store) and adds:

- **Faster startup.** The window appears right away and packages load in three phases (visual, functional, secondary) instead of all at once.
- **Live viewers** (Nightly edition) for Markdown, CSV, Excel/Word, PDF and HTML, all inside the editor.
- **A Markdown editor with a toolbar** (Nightly): headings, bold, lists, tasks, links, tables and code blocks in one click, a status bar with word count, and ` ```csv ` blocks shown as colored, numbered tables.
- **Portable.** Unzip and run. Your settings stay in the `.ioncode` folder next to the program, not in your user profile.

## Editions

| Edition | What it is | Download |
|---|---|---|
| **Ion Code** | Pulsar with fast startup | [IonCode-0.1.2-win-x64.zip](https://github.com/IDarkion/ion-code/releases/download/v0.1.2/IonCode-0.1.2-win-x64.zip) |
| **Ion Code Nightly** | The above plus the live viewers. Newest and least stable | [IonCodeNightly-0.1.2-win-x64.zip](https://github.com/IDarkion/ion-code/releases/download/v0.1.2/IonCodeNightly-0.1.2-win-x64.zip) |
| **Ion Code Lite** | The minimal, lightest edition | Under construction, [coming soon](https://idarkion.github.io/ion-code/lite.html) |

Each zip is about 380 MB (about 1.2 GB unzipped). Windows 10/11, 64-bit.

## Install

1. Download a zip from [Releases](https://github.com/IDarkion/ion-code/releases/latest).
2. Unzip it into a short path, for example `C:\Apps\`. Avoid very deep folders: Windows still has trouble with paths over 260 characters.
3. Run `IonCode.exe` (or `IonCodeNightly.exe`) inside the inner folder.
4. The `.exe` is not code-signed, so Windows SmartScreen may show "Windows protected your PC". Click **More info → Run anyway**.

To uninstall, delete the folder: settings, packages and caches live inside it.

## Built-in packages (Nightly)

| Package | What it does |
|---|---|
| `md-vivo` | Markdown that renders as you type (CodeMirror 6). Only the line under the cursor shows the raw syntax; `Esc` or a click on the margin renders everything. Toolbar for formatting, a View / Code switch, word count, and ` ```csv ` blocks as colored, numbered tables (one color per column when you edit them). |
| `csv-vivo` | `.csv` / `.tsv` as a fast spreadsheet-like table (Rust/WebAssembly engine), with per-column filters. Smooth with files of tens of MB. |
| `office-vivo` | Read-only viewer for `.xlsx`, `.xlsm`, `.xlsb`, `.ods` and `.docx`, with Excel-style number formats. |
| [`pdf-ion`](https://github.com/IDarkion/pdf-ion) | PDF viewer using the one already inside Chromium. Nothing extra to download. Also on the Pulsar package registry. |
| [`html-ion`](https://github.com/IDarkion/html-ion) | Opens self-contained HTML pages (reports, dashboards, prototypes) in a tab and reloads on save. Also on the Pulsar package registry. |
| `orden-por-tipo` | File panel ordered by type: folders first, then files by extension and name. |
| `motor-vivo` | The shared Rust/WASM file engine used by the viewers. |

Note: the built-in packages' menus and labels are in Spanish for now.

Ion Code uses Pulsar's default themes (One Dark, One Light); any Pulsar or Atom theme works. Own themes will come in a later version.

## How it is built

Ion Code is **not** compiled from source. It starts from the official Pulsar portable zip and patches its `app.asar` byte for byte. Every patched file keeps its exact size, so the archive index stays valid, and each patch checks the original text before it writes anything. The patches cover:

- the name, the configuration folder and the taskbar ID;
- the fast startup;
- the welcome and about screens;
- the help links.

The packages are added afterwards as normal Pulsar packages.

The website has a [Problems & solutions](https://idarkion.github.io/ion-code/#journey) section that tells how each part was solved.

## Credits and license

Ion Code is based on **Pulsar** (© Pulsar-Edit), which is based on **Atom** (© GitHub Inc.). Both are MIT licensed, and their notices are kept in [LICENSE](LICENSE) and inside every download (`resources\LICENSE.md`). Electron and Chromium licenses ship in the zip as `LICENSE.electron.txt` and `LICENSES.chromium.html`. Third-party libraries used by the built-in packages are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Ion Code is not affiliated with Pulsar-Edit or GitHub.
