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

![The Ion Code welcome screen (One Dark)](docs/img/welcome-dark.png)

Ion Code is a portable text editor for Windows built from the official [Pulsar](https://github.com/pulsar-edit/pulsar) builds. Both editions use the same Pulsar rolling build (1.133.2026122104, 21 December 2026): Ion Code runs it on Electron 45 and Nightly on Electron 46 beta. It keeps everything Pulsar can do (packages, themes and the package store), adds no packages of its own, and brings:

- **A newer Electron.** Pulsar's rolling build ships Electron 37 (Chromium 138). Ion Code runs it on Electron 45 (Chromium 156, Node 24); Nightly on Electron 46 beta (Chromium 160, Node 26).
- **Pulsar's newest fixes.** Large files open faster than in Pulsar 1.133.1, and the bundled packages are not preloaded at startup.
- **Portable.** Unzip and run. Your settings stay in the `.ioncode` folder next to the program, not in your user profile.

## Editions

| Edition | What it is | Download |
|---|---|---|
| **Ion Code** | Pulsar's rolling build on Electron 45 | [IonCode-0.1.6-win-x64.zip](https://github.com/IDarkion/ion-code/releases/download/v0.1.6/IonCode-0.1.6-win-x64.zip) |
| **Ion Code Nightly** | The same Pulsar build on Electron 46 beta. Newest and least stable | [IonCodeNightly-0.1.6-win-x64.zip](https://github.com/IDarkion/ion-code/releases/download/v0.1.6/IonCodeNightly-0.1.6-win-x64.zip) |
| **Ion Code Lite** | The minimal, lightest edition | [On hold](https://idarkion.github.io/ion-code/lite.html) |

The zips are about 420 MB (about 1.3 GB unzipped). Windows 10/11, 64-bit.

## Install

1. Download a zip from [Releases](https://github.com/IDarkion/ion-code/releases/latest).
2. Unzip it into a short path, for example `C:\Apps\`. Avoid very deep folders: Windows still has trouble with paths over 260 characters.
3. Run `IonCode.exe` (or `IonCodeNightly.exe`) inside the inner folder.
4. The `.exe` is not code-signed, so Windows SmartScreen may show "Windows protected your PC". Click **More info → Run anyway**.

To uninstall, delete the folder: settings, packages and caches live inside it.

## Packages and themes

The download has only the packages that Pulsar ships. Install any other from **Settings → Install**, as in Pulsar. The viewers that Nightly included up to 0.1.5 are no longer bundled.

Ion Code uses Pulsar's default themes (One Dark, One Light); any Pulsar or Atom theme works.

## How it is built

Ion Code is **not** compiled from source. It takes the official Pulsar portable zip, puts it on the official Electron runtime, and replaces 14 files inside its `app.asar`; every other file in the archive is identical to Pulsar's. The changes cover:

- the name, the configuration folder and the taskbar ID;
- no package preload;
- a few fixes for the newer Electron (see below);
- the welcome and about screens;
- the help links.

Moving to a newer Electron without a compiler works because almost all of Pulsar's native modules use Node-API, which doesn't change between Electron versions. What still needs a fix: `better-sqlite3` is swapped for its Node-API build (13.2.0), the `atom://` scheme is registered with CORS so packages can load their fonts, the clipboard goes through the main process because Electron no longer exposes it inside the window (pasting in the editor failed in 0.1.5; fixed in 0.1.6), and the right-click menu and menu bar check focus with `webContents.isFocused()` because Electron 45 removed `BrowserWindow.isWebViewFocused`. Dropping files on a pane and the tree view's file dates no longer need a patch: Pulsar's rolling build already handles them. `ctags` (used to search symbols in `tags` files) is the only native module that doesn't load.

The website has a [Problems & solutions](https://idarkion.github.io/ion-code/#journey) section that tells how each part was solved.

## Credits and license

Ion Code is based on **Pulsar** (© Pulsar-Edit), which is based on **Atom** (© GitHub Inc.). Both are MIT licensed, and their notices are kept in [LICENSE](LICENSE) and inside every download (`resources\LICENSE.md`). Electron and Chromium licenses ship in the zip as `LICENSE.electron.txt` and `LICENSES.chromium.html`. Third-party software is listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Ion Code is not affiliated with Pulsar-Edit or GitHub.
