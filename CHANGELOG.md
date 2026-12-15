# Changelog

All notable changes to ConvertCAD. Versions follow *major.minor.patch*.

## [Unreleased]

### Fixed
- In colour layer mode, solid fills now share a layer per distinct source
  RGB colour (for example, `HATCH_FF0000` for red). Style and single layer
  modes keep using `HATCH`.

## [1.4.0] — 2026-11-10

### Added
- **List of all texts** (*Settings > Output > List of all texts*, command line
  `--texts`): every text of the drawing — notes, paragraphs, dimension values, leader
  notes, SHX and OCR texts — in `<name>_texts.csv` and `<name>_texts.txt` next to the
  drawing, with its sheet, its position in the drawing and its position on the paper
  sheet (mm from the top-left corner). To search the drawings or feed a search engine.
  Saved with the drawing, layer edits applied.
- **New update window** instead of the bar: *Later* or *Update and restart* (downloads
  only the changed files, then ConvertCAD restarts), with a *What's new* link. The
  automatic check (once a day) never runs while ConvertCAD starts: it waits for a quiet
  moment, when nobody uses ConvertCAD and nothing is running. The *Updates* button (top
  right) checks at any time.
- **Dimensions checked with the drawing scale**: ConvertCAD measures each dimension and
  compares its value with the scale the sheet shows (or the calibrated one). A value
  that does not match is still rebuilt, but on the new layer **DIM_CHECK** (magenta), to
  review; doubtful texts that do not match (a label, a count) stay texts.
- **Any dimension end**: open arrows, outlined arrows, dots, crosses (X), and any shape
  the sheet repeats at the ends of its dimension lines (squares…), learned from the
  sheet. They are written with the matching AutoCAD arrow, or drawn inside the
  dimension.
- **Values written in several pieces**: metres with raised centimetres (3⁵⁰), stacked
  fractions and tolerances (25 +0.1/−0.2), a value split in two texts. Dimension values
  written with AutoCAD SHX fonts are recognised too.
- **Dimensions that cannot be rebuilt stay together**: their value, line and arrows form
  one group on layer DIM_RAW, so they move as one.

### Changed
- Arrow and text sizes are judged locally: a large detail next to small dimensions no
  longer hides them.
- Rebar notes and counts (`5 HA12`, `4T16`, `2 P1`) are no longer taken as dimension
  values.
- The report counts the dimensions to check (DIM_CHECK) and the grouped ones.
- **Dimension values read like in the PDF**: never upside down whatever the order in
  which the PDF draws the arrows, and horizontal when the PDF writes them horizontally on
  a vertical dimension. The dimension line is no longer cut under its value.
- **Dimensions take the PDF sizes**: arrow length, tick size, extension lines (where they
  start and how far they pass the dimension line), dimension line passing the end ticks;
  no extension line is added where the PDF has none, and no duplicate line is left under
  a chain of dimensions.
- **Leaders drawn like in the PDF**: the landing meets the note where it does in the PDF
  (middle of the first line — AutoCAD's default —, underline…), without the extra kink
  and underline of 1.3.0; notes turned 90° stay turned; notes on the left of a leader are
  anchored on their right edge.
- **More dimensions recognised**: arrows larger than about 3 mm and sheets printed larger
  ("fit to paper"); values with a label, count, brackets, tolerance or remark (`L=3500`,
  `2x1500`, `(3500)`, `3500 ±5`, `3500 (TYP.)`, `3500*`, `EQ`); feet-inches (`12'-6"`).
  A dimension line whose value is not recognised no longer becomes a leader.
- Terms of use and privacy policy: the update check and the update download are
  described as they work now.

## [1.3.0] — 2026-11-04

### Added
- **Updates that download only the files that changed.** When a new version exists, a
  bar under the toolbar offers it: *Update now* downloads only the changed files (usually
  a few MB instead of 170 MB), checks each one, and puts them in place when you restart
  or close ConvertCAD. If anything goes wrong, every file is put back as it was. Windows,
  portable folder or installation for the current user; elsewhere the bar offers the full
  download. Users of 1.2.x download 1.3.0 once in full (their version cannot do this yet).
- **Update check on by default**, at most once a day at start-up (switch it off with
  *Help > Check for updates automatically*). *Help > Check for updates…* and the *Updates*
  button check at any time. *Skip this version* hides a version until the next one.
- Command line: `--check-update`, `--update`, `--update-from <zip>`.

### Changed
- The program is packaged so that a code change touches only small files (our code as
  separate files, the library archives beside the programs), and builds are
  reproducible (identical files for identical code).
- **Libraries:** the releases are built with exact library versions
  (`requirements-lock.txt`, unchanged from 1.2.3) and a pinned Python; they change only
  for a security fix or a needed feature. Known vulnerabilities are checked on every
  change and every week.
- Privacy policy: the daily update check and the update download are listed.

## [1.2.3] — 2026-11-03

### Changed
- Interface polish: the language button has the size of the theme button and no frame;
  no white line above the Settings / Layers / Report tabs; the grey line under the
  Source PDF / DXF result tabs is continuous (blue only under the selected tab); panel
  titles in regular weight and slimmer; no line between *Open PDF* and its arrow.
- Sheets panel: the green "Vector" tag is gone, the paper size takes its place (scanned
  and empty sheets are still named under the sheet).
- Welcome screen: the step numbers are centred in their circles.

## [1.2.2] — 2026-11-02

### Fixed
- **Ticking or unticking a sheet** in the Sheets panel showed "An unexpected error
  occurred (TypeError: toggled() only accepts 0 argument(s))".

### Added
- **Feedback** button (right end of the menu bar, also in Help): opens a short form in
  the web browser to report a problem or suggest an improvement — no account needed.
  ConvertCAD sends nothing itself; the version, system and language are only filled in
  the form.
- **Updates** button next to it (same as Help > Check for updates).
- **Language button** (EN, FR, ES, DE, AR) at the right end of the toolbar, in place of
  the "?" button (the Help menu keeps the guide and the other help items).

### Changed
- New application icon.
- Interface colour: plotter blue (#1D5FD1), the colour of the icon and the website,
  instead of teal. Active object-snap buttons are blue.
- The side-panel bars ("Sheets", "Settings · Layers · Report") are written in the same
  colour as the panel titles.
- The Source PDF / DXF result bar has a grey line under it, like the other bars.

## [1.2.1] — 2026-10-31

### Fixed
- **Accented letters in DWG files** (é, è, à, ç…) came out as "?": the drawing passed to
  the DWG converter was read with the wrong character encoding.
- **Text size**: each font now keeps its own capital height (Courier New text was about
  25 % too big, Times New Roman about 7 %).
- **Report in the interface language**: conversion options, page notes and the block list
  were in English.
- **Yes / No buttons** of questions (quitting with an unsaved result…) were in English;
  Qt's own dialogs (OK, Cancel, file dialogs) now follow the interface language too.

### Added
- **Text keeps its font, length and alignment**: the DXF text style uses the PDF font
  (Arial, Arial Narrow, Times New Roman, Courier New, Calibri, Verdana, Tahoma, Segoe UI,
  Georgia, Trebuchet MS, ISOCPEUR, bold and italic); a width factor keeps the length of
  condensed text; paragraphs stay left-aligned, centred or right-aligned like the PDF
  (title blocks). Fonts not recognised are shown with Arial at the PDF length.
- **Imperial units**: inches and feet, imperial scales (1/4" = 1'-0", 1" = 20'…) in the
  scale list and read from title blocks; the DXF is marked imperial ($MEASUREMENT 0).
- **Collapsible side panels**, like AutoCAD palettes: click the bar on the window edge,
  or Ctrl+0 to collapse both.
- **DXF preview on an AutoCAD-like model space**: dark blue-grey background with a grid
  (major line every 5) and the X / Y axes.

### Changed
- *Convert a folder* moved next to *Open PDF* in the toolbar.

## [1.2.0] — 2026-10-30

### Added
- **Radius, diameter, angle and arc length dimensions.** An arrow touching a circle or an
  arc along its radius with an "R…" / "Ø…" value becomes a true RADIUS or DIAMETER
  dimension (value inside or outside, with its landing). Two arrows on an arc pointing
  along it become an ANGULAR dimension when the value ("45°", "30°15'") agrees with the
  drawn arc, or an ARC LENGTH dimension when the value is written with "⌒" or matches the
  arc length at the sheet scale. Values that disagree with the drawing are not rebuilt
  (they stay on `DIM_RAW`). ARC_DIMENSION is written from DXF 2007; for older versions and
  DWG the arc length dimension is kept as its drawing on layer `DIM`.
- **Texture hatches**: sand, concrete, gravel, earth, brick, insulation and dotted areas,
  which plotters explode into thousands of dashes and dots, become one HATCH with the
  standard AutoCAD pattern (AR-SAND, AR-CONC, GRAVEL, EARTH, BRICK, AR-B816, AR-BRSTD,
  INSUL, DOTS) at the scale, angle and origin measured on the PDF, inside the drawn
  boundary. A pattern is kept only when, drawn again, it reproduces the PDF pieces; sand
  and concrete, which look random, are accepted on their statistics and the report says
  their scale and position are estimated. Anything else stays as lines.
- **Repeated symbols at any angle** (a valve turned 30°…) become one block, with the
  measured rotation (and mirroring).
- **Arcs on scanned drawings**: curved strokes are traced as ARC entities (door swings,
  fillets, curved walls) instead of chains of short lines.
- **Selection in the result preview** (read-only): click an entity to highlight it; the
  status bar shows its type, layer and size, and its layer is selected in *Layers*.
- **Interface in Spanish, German and Arabic** (*View → Language*), with the user guide, the
  OCR guide and the terms of use; Arabic is written right to left (the drawings are not
  mirrored). Translations not yet reviewed by native speakers. Windows installer wizard in
  Spanish, German and Arabic too.
- **Optional update check** (*Help → Check for updates…*, *Check for updates at startup*,
  off by default): one request to GitHub for the latest version number; nothing is sent,
  nothing is installed.

### Changed
- Toolbar tools show their icon only when their labels do not fit the window (longer
  German and Spanish labels); the name stays in the tooltip.
- DWG: 3-point angular dimensions are adapted for LibreDWG (it refused the whole drawing).

## [1.1.2] — 2026-10-30

### Fixed
- **Select area**: a coloured page background was cut to the selected area and written as a
  hatch of the area's size, which hid the drawing in CAD and covered the overlay check. The
  page background is now recognised when the page is read, before the cut, and left out as
  on a whole-sheet conversion (a white page background is no longer taken for a text mask
  either).

## [1.1.1] — 2026-10-29

### Fixed
- **Large scanned sheets are traced about 30 times faster**: the circle search took 4–5
  minutes on an A1 sheet (200 dpi); it now takes seconds. Small circles are searched at
  full resolution, large ones on a reduced copy and then placed exactly at full
  resolution; the speckles of poor scans are smoothed out first, and a circle is kept only
  when the ink really follows its perimeter. The same circles are found (sample scan: the
  same 13; A1 test sheet with 40 circles: 35 found in 7–8 s, clean or poor scan — 35
  before, in about 4 min).

## [1.1.0] — 2026-10-29

OCR rebuilt around one engine: PaddleOCR's PP-OCR models run by RapidOCR, with one model
built in and the others downloaded from the program when needed.

### Added
- **OCR languages and models…** (*Settings → Scanned pages*, *Tools* menu): download
  Arabic, Cyrillic, Greek, Korean, Devanagari, Thai, Tamil, Telugu and the maximum
  accuracy models from a drop-down list, with a progress bar and *Cancel*; remove them;
  **Install from file…** for computers without internet (files recognised by their
  checksum). Every file is checked (SHA-256) before it is kept.
- Models stored per user (`%LOCALAPPDATA%\ConvertCAD\ocr_models`,
  `~/.local/share/convertcad/ocr_models`), next to the program in portable mode, or in
  `CONVERTCAD_OCR_MODELS`; the Windows uninstaller removes them, updates keep them.
- **Mixed-script drawings**: *English, French… + Arabic* (or another script) reads both,
  each line keeping the reading of its own script.
- *OCR accuracy*: Standard (built-in model) or Maximum (larger models).
- Command line: `--ocr-lang latin|<script>|latin+<script>`, `--ocr-quality
  standard|maximum`, `--get-ocr-model ID…`; `--list-ocr` lists the models.
- Workflow *OCR models release* publishes the downloadable models (release
  `ocr-models-v1`); `scripts/get_ocr_models.py` reworked for maintainers.

### Changed
- One built-in OCR model (PP-OCRv6 small, about 30 MB): English, French and 45 other
  Latin-script languages, plus Chinese and Japanese. The language list shows the installed
  languages only; a missing choice stays visible, marked *(not downloaded)*, and the
  built-in model is used (the report says so).
- The downloads no longer bundle the larger OCR models and the Arabic model (smaller
  downloads); 1.0 settings are converted (`eng+fra+ara` → *English, French… + Arabic*,
  *Maximum — PaddleOCR* → *Maximum* accuracy).
- The only network connection of the program: downloading an OCR model when the user asks
  (terms of use updated).
- **Large sheets are read much better**: the OCR reads the page at 150 dpi (at least 2000
  pixels on the long side) instead of shrinking every page to 2000 pixels. On an A1 test
  sheet with 260 labels of 1.8–3.5 mm, about 80 % are read instead of 31–44 %; large
  sheets take longer.

### Fixed
- Arabic lines (and the new Thai and Devanagari models) are no longer turned upside down
  by the text-orientation classifier, which is not used with the script models any more.
- **Privacy:** ONNX Runtime (the OCR runtime) recorded usage data — program path,
  system, processor, a device identifier — and uploaded it to Microsoft (seen on Linux
  with ONNX Runtime 1.31); 1.0 switched off only its events, too late. It is now switched
  off before the library loads (`ORT_DISABLE_TELEMETRY`), so ConvertCAD really sends
  nothing.

### Removed
- The Tesseract OCR engine (and pytesseract), the optional PaddleOCR library
  (`requirements-paddle.txt`), the *OCR engine* setting and *Also read vertical text*
  (vertical text is always read).

## [1.0.0] — 2026-10-29

First public release. ConvertCAD converts 2D PDF drawings — vector exports from CAD
software or scans — into editable **DXF and DWG** files built with real CAD entities.

### Conversion
- Geometry: Bezier curves rebuilt as true ARC / CIRCLE or one exact SPLINE, touching
  segments joined into LWPOLYLINEs, duplicates removed, page rotation handled.
- **Dashed lines rebuilt**: dashes that CAD plotters write as separate pieces become one
  line with a linetype measured on the PDF (DASHED, CENTER, DASHDOT, PHANTOM, DOT, DIVIDE).
- **Hatch patterns rebuilt**: hundreds of parallel lines become one pattern HATCH with its
  angle and spacing (gratings too); white masks under texts become holes. Solid fills
  become SOLID hatches.
- Real **DIMENSION** entities from arrows or oblique ticks + line + value (the PDF value is
  kept); unmatched measurement texts go to the review layer `DIM_RAW`.
- **Leaders** rebuilt as MULTILEADER (classic LEADER for old DXF versions), with
  multi-line notes, arrows at the line end or at the arrow base, notes on or under the
  landing; stair "UP / DN" arrows and titles are not taken as leaders.
- **Blocks**: repeated symbols become one BLOCK and INSERTs — including copies rotated by
  90°/180°/270° and mirrored copies.
- Text: TEXT and MTEXT paragraphs; **AutoCAD SHX text** recovered as real text placed on its
  letters (the strokes kept on a hidden layer); TrueType text drawn as outlines replaced by
  the real text.
- Layers from the PDF (OCG) or by style / colour; AutoCAD Color Index or true colour; white
  masks, white lines and page backgrounds left out; raster images placed and oriented
  exactly.
- Scale read on the sheet ("Echelle : 1/100", "SCALE 1:50", "2.5:1000" → 1:400), per-sheet
  scale for mixed sets, calibration on two points.
- **Convert only a selected area** of the sheet.
- Scanned drawings: line and circle tracing and OCR with **three engines** — *Fast —
  Tesseract*, *Accurate — RapidOCR* (PaddleOCR's PP-OCR models, default), *Maximum —
  PaddleOCR* (larger PP-OCR models); English, French, Arabic.

### Output
- DXF R12 → R2018, one file or one file per sheet, conversion log next to the drawing.
- **Native DWG** (AutoCAD 2000 format) written by the bundled GNU LibreDWG converter and
  read back to check every entity and block reference. No separate installation.

### Interface
- Qt 6 interface, dark and light themes, English and French, crisp at every display
  scaling; four-step workflow *Open → Check the scale → Convert → Review and save*.
- Source PDF viewer (sharp at any zoom) with Measure, Calibrate and Select-area tools and
  object snap END / MID / INT / CEN.
- Review before saving: DXF preview as CAD software reads it (fast on 40 000-entity sheets),
  **overlay check** with the PDF underneath, layer table (keep / hide, rename, recolour),
  detailed report.
- Settings panel with every option, built-in and user presets; folder batch; recent files;
  drag & drop; keyboard shortcuts.
- Fast start: the window opens in about half a second, libraries load in the background.

### Tools and distribution
- Command line (`ConvertCAD-cli`, `python -m convertcad --cli`): every option, DWG output,
  area, OCR engine, presets, batch, JSON report, exit codes.
- Windows: portable zip and installer (Inno Setup, no admin rights needed); Linux:
  tar.gz, AppImage and .deb. Every download includes the DWG converter and the OCR engines
  and models (Windows: Tesseract too).
- 115 automated tests; GitHub Actions for tests on Windows and Linux and for building and
  publishing the downloads; optional code signing.
