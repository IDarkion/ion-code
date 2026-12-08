# Third-party notices

Ion Code itself is distributed under the MIT License (see `LICENSE`). It bundles the following third-party software.

## Base application

| Component | License | Notice in the download |
|---|---|---|
| Pulsar 1.133.1 (© Pulsar-Edit) and Atom (© GitHub Inc.) | MIT | `resources\LICENSE.md` |
| Electron 45 (Nightly: Electron 46 beta) | MIT | `LICENSE.electron.txt` |
| Chromium and its components | BSD-3-Clause and others | `LICENSES.chromium.html` |
| Pulsar's bundled packages and their dependencies | various (mostly MIT) | inside each package folder in `resources\app.asar` |

## Themes

| Component | License |
|---|---|
| `ion-dark-ui`, `ion-dark-syntax`, `ion-light-ui`, `ion-light-syntax`: derived from Pulsar's One Dark and One Light themes (© GitHub Inc. and Pulsar contributors) | MIT |

## Built-in packages (Ion Code Nightly)

### md-vivo

| Library | Version | License |
|---|---|---|
| CodeMirror 6: `@codemirror/*` (autocomplete, commands, language, language-data, legacy-modes, lint, search, state, streamparser, view and the `lang-*` packages) © Marijn Haverbeke and others | 6.x | MIT |
| Lezer: `@lezer/*` (common, highlight, lr, markdown and the language grammars) © Marijn Haverbeke and others | 1.x | MIT |
| `@marijn/find-cluster-break` | 1.0.4 | MIT |
| `crelt` | 1.0.7 | MIT |
| `style-mod` | 4.1.5 | MIT |
| `w3c-keyname` | 2.2.8 | MIT |

### office-vivo

| Library | Version | License |
|---|---|---|
| SheetJS Community Edition (`xlsx`) © SheetJS LLC | 0.20.3 | Apache-2.0 |
| `docx-preview` © Volodymyr Baydalka | 0.4.1 | Apache-2.0 |
| `jszip` © Stuart Knightley and others (used under MIT) | 3.10.2 | MIT or GPL-3.0-or-later |
| `pako` | 1.0.11 | MIT and Zlib |
| `lie`, `immediate`, `setimmediate`, `readable-stream`, `string_decoder`, `safe-buffer`, `process-nextick-args`, `core-util-is`, `isarray`, `util-deprecate` | — | MIT |
| `inherits` | 2.0.4 | ISC |

### motor-vivo (Rust, compiled to WebAssembly; also copied inside csv-vivo and office-vivo)

| Crate | Version | License |
|---|---|---|
| `flate2` | 1.1.11 | MIT or Apache-2.0 |
| `zlib-rs` | 0.6.9 | Zlib |

The full license texts of the npm libraries are included in their folders under `packages\<package>\node_modules\`.
