# Maclean Office

**Your Office On Your Phone and Desktop.**

Maclean Office is a private, local-first office and document-management suite developed by Maclean Of Duart Enterprises Corp. It brings word processing, spreadsheets, presentations, PDF tools, CAD drawing, eReader tools, conversion, and local file management into one application family.

The Android edition is the primary mobile implementation. The Ubuntu/Debian edition is a native Python desktop implementation aligned with the Android workflows and feature families. The two editions share the same local-first purpose, but they use platform-appropriate storage, controls, rendering, and packaging.

![Maclean Office](https://github.com/user-attachments/assets/8eafa909-bff3-4079-84ef-3dd338120363)

## Release status

| Edition | Current source version | Status |
| --- | --- | --- |
| Android | 0.1.0, version code 100 | Working mobile release |
| Ubuntu/Debian | 0.1.0-beta | Operational desktop beta; active compatibility and fidelity fixes continue |

The Debian beta launches, scans local folders, opens supported files, provides integrated editing tools, saves locally, and exports documents. It is usable now, but it is not described as finished feature-for-feature parity with the Android edition. Complex document layouts, embedded objects, large spreadsheets, PDF renderer differences, and some CAD interactions remain under active improvement.

## Project principles

- Local-first document processing.
- No advertising or analytics framework in the supplied application sources.
- No cloud office account or subscription requirement.
- No LibreOffice installation or external office-suite handoff.
- Open-source code released under the GNU Affero General Public License v3.
- Documents remain in user-selected device or computer storage.
- Platform-native controls: touch, swipe, and pinch on Android; mouse, keyboard, wheel, and click-drag controls on Ubuntu/Debian.

The Android manifest includes network access for explicitly requested website and OPDS/eBook catalogue operations. Core document editing, PDF processing, OCR, and CAD work are performed locally. The desktop package does not require Google services.

## Supported formats

| Category | Formats |
| --- | --- |
| Word processing and text | ODT, DOCX, TXT, Markdown, RTF, HTML, HTM |
| Spreadsheets | ODS, XLSX, CSV |
| Presentations | ODP, PPTX |
| PDF | PDF |
| CAD drawings | DXF |
| Structured data | JSON, XML |
| eBooks | EPUB, `.ebook`, MOBI, PRC/PalmDOC |
| Catalogue access | OPDS feeds |

The application can view, edit, save, export, or convert supported formats according to the capabilities of the active editor. Formatting preservation varies between formats, especially when a source file contains features that are outside the implemented subset.

## Local document library

Both editions provide a unified local document workspace rather than an app-only upload store.

Library functions include:

- recent-file access;
- local search;
- supported-format filtering;
- document-type categories for text, sheets, slides, PDF, and CAD;
- list and grid presentation on Android, with desktop library controls on Ubuntu/Debian;
- creation of new ODT, ODS, ODP, PDF, and DXF files;
- opening files through the platform file picker;
- configurable document folders;
- rename, forget/remove-from-recents, share, and save-to-storage actions;
- Android Storage Access Framework and optional All files access;
- Debian local folder scanning and a diagnostics page.

Android sharing is available from the library item menu, document View, and document Edit surfaces. The desktop edition saves to the selected local path and uses the normal Ubuntu/Debian file and application system.

## Document editor

The Writer-style editor supports ODT, DOCX, plain text, Markdown, RTF, HTML, JSON, and XML text-oriented workflows.

### Editing and formatting

- Bold, italic, underline, and strikethrough.
- Font family and font size.
- Text color and highlight/fill color.
- Superscript and subscript.
- Left, center, and right paragraph alignment.
- Bulleted and numbered list insertion.
- Search within the document.
- Undo and redo.
- Word and character count on Android.
- Page setup, margins, page breaks, and configurable page-break spacing.
- View/Edit mode and continuous document scrolling.
- Single-page, continuous-page, and multi-page reading modes on Android.
- One-pane or two-pane document reading preferences on the desktop beta.

### Insert and layout tools

- Images and photos.
- Editable tables.
- Text boxes.
- Headers and footers.
- Links, symbols, attachments, and page breaks in the desktop Insert menu.
- Click, touch, or drag-based object selection where supported by the active platform surface.
- Move and resize handles for inserted objects in the Android and desktop parity layers.
- Embedded image persistence and PDF export of inserted content.

The desktop editor also provides compact controls and keyboard shortcuts:

```text
Ctrl+B             Bold
Ctrl+I             Italic
Ctrl+U             Underline
Ctrl+T, then B     Bold
Ctrl+T, then I     Italic
Ctrl+T, then U     Underline
Ctrl+T, then S     Strikethrough
Ctrl+T, then P     Photo / image
Ctrl+T, then M     Text
Ctrl+T, then T     Table
Ctrl+T, then L     Link
Ctrl+T, then Y     Symbol
Ctrl+T, then A     Attachments
Ctrl+T, then D     Page break
```

ODT and DOCX saves use package-aware rewriting. The implementation attempts to update the editable content while retaining unrelated package entries such as styles, relationships, and embedded assets. This is preservation-oriented editing, not a promise of complete compatibility with every feature of every external office application.

## Spreadsheet editor

The spreadsheet workspace supports ODS, XLSX, and CSV files.

Features include:

- editable cells and formula input;
- multiple sheets/spreads;
- expanding rows and columns;
- click-hold-drag rectangular cell selection on Android and Debian;
- row and column resizing;
- bold, alignment, text color, fill color, borders, and cell formatting;
- normalized hexadecimal color input;
- two-tone alternating row or column patterns in the desktop parity layer;
- comments and inserted images where supported by the active format;
- currency, percentage, date, and time-oriented formatting;
- row duplication and data sorting on Android;
- page-layout preview and printable page borders;
- zoom controls and Ctrl+mouse-wheel zoom on the desktop;
- spreadsheet-to-PDF export.

The local formula engine supports arithmetic, cell references, ranges, circular-reference protection, and functions including `SUM`, `AVERAGE`, `MIN`, `MAX`, `COUNT`, `IF`, date/time helpers, address helpers, text functions, and common aggregate operations. Formula compatibility is not intended to equal the entire Excel or LibreOffice formula catalog.

## Presentation editor

The presentation workspace supports ODP and PPTX files.

- Create and add slides.
- Use a real 16:9 landscape slide canvas.
- Edit slide title and body text.
- Select slides using thumbnails.
- Insert images, text, and tables.
- Apply text formatting, colors, and backgrounds.
- Select, move, resize, duplicate, and delete presentation objects in the supported editor surface.
- Navigate slides in View mode with continuous scrolling, page controls, and zoom.
- Save ODP content directly and export supported presentation content.

Presentation animation, transitions, advanced embedded-object editing, and complete PowerPoint layout fidelity remain outside the current lightweight implementation.

## PDF viewer and tools

The Android PDF workspace uses the local Android PDF renderer. The Debian edition uses PyMuPDF when available and a bundled Poppler/Tk fallback when it is not.

Viewing and navigation include:

- page rendering;
- continuous scrolling;
- single-page and multi-page viewing modes;
- one-pane or two-pane adjacent-page display on the desktop beta;
- pinch zoom on Android and zoom controls/Ctrl+wheel on Debian;
- pan and page navigation;
- page-number search;
- local bookmarks;
- text extraction;
- page export to image formats.

PDF operations include:

- merge another PDF;
- split or export a page;
- rotate, delete, reorder, or move pages;
- compression/rasterized optimization;
- watermarking;
- page notes, text signatures, text annotations, highlights, and underlines;
- conversion between PDF and supported editable formats;
- PDF creation from text, marked text, tables, and rendered DXF drawings;
- offline OCR for current pages or all pages.

OCR uses local Tesseract resources. The Android source includes English and Russian trained data. The Debian package includes a native Tesseract executable and bundled language data.

Some appearance-changing PDF operations rasterize pages. Full vector-preserving editing of arbitrary PDF objects is not implemented.

## CAD and DXF editor

The CAD workspace edits DXF drawings locally.

Implemented drawing and editing tools include:

- entity selection and nearest-entity selection;
- line, circle, arc, and polyline drawing;
- text insertion;
- move, copy, rotate, scale, stretch, erase, and delete;
- measurement and entity properties;
- layers and layer visibility;
- grid and snap controls;
- pan, fit-to-extents, and zoom;
- undo and redo;
- DXF validation and read-back checks;
- save as DXF;
- export to PDF, PNG, and JPEG.

Full DWG editing, every professional CAD entity type, and complete compatibility with commercial CAD software are not claimed.

## eReader and OPDS

Both editions include a local eReader path for EPUB and common PalmDOC/MOBI files. Android and Debian include OPDS catalogue workflows with local saved books and catalogue configuration.

Default catalogue entries include Open Archive, Project Gutenberg, Wikisource, and O'Reilly. Catalogue search and downloads require network access and are separate from local document editing. Downloaded books can be retained in the local library.

## Conversion

The conversion workflow lets the user select a local source document, choose a supported destination, and save a separate result without overwriting the original by default.

Supported conversion paths vary by source and destination, but include:

- text and structured data to text-oriented office formats;
- supported documents to PDF;
- spreadsheet tables to PDF;
- PDF text/OCR output to editable text or document formats;
- DXF drawings to rendered PDF or image output;
- document exports to ODT, ODS, ODP, DOCX, XLSX, PPTX, TXT, CSV, HTML, or PDF where the active conversion path supports the target.

Conversion fidelity depends on the source format and may not preserve complex layouts, embedded objects, formulas, animations, or unsupported drawing entities.

## Settings and appearance

Android settings include:

- dark theme;
- Material-style layout and appearance;
- startup behavior;
- page-break visibility and spacing;
- PDF reader appearance;
- eReader and OPDS enablement/configuration;
- full-spectrum accent color wheel;
- document folder selection;
- Android application settings and storage access;
- supported formats, license notices, and desktop-edition information.

The Debian settings surface includes document-folder selection, theme and material controls, page-break spacing, ODT one-pane/two-pane view, and local-only scanning preferences.

## Debian package and dependencies

The Ubuntu/Debian package is currently built for `amd64` because it includes a native Tesseract executable. The package bundles the application-level Python format stack under `/opt/maclean-office/vendor`, including the source trees used for:

- `openpyxl` and `et_xmlfile`;
- `python-docx`;
- `python-pptx`;
- `pypdf`;
- `reportlab` and related pure-Python support modules.

APT supplies only the system components that must match the host installation:

- Python 3.10 or newer;
- Tkinter;
- Pillow;
- ezdxf;
- Poppler utilities.

LibreOffice, Google services, cloud conversion, and a separate office editor are not required.

Install the Debian package with:

```bash
sudo apt install ./maclean-office_0.1.0-beta_all.deb
```

Run the desktop source directly with:

```bash
python3 maclean_office.py
```

## Building Android

The supplied Android source uses the Android SDK tools directly.

Requirements:

- Android SDK platform 36;
- Android build-tools 35.0.0;
- JDK 17;
- the included Tesseract4Android AAR;
- a release keystore supplied through `MACLEAN_OFFICE_KEYSTORE`.

Build command:

```bash
MACLEAN_OFFICE_KEYSTORE=/absolute/path/to/release.keystore \
ANDROID_SDK_ROOT=/absolute/path/to/android-sdk \
JAVAC=/absolute/path/to/jdk17/bin/javac \
./build-apk.sh
```

The script compiles Java sources, links Android resources, converts classes to DEX, aligns the APK, signs it, and verifies the signed result.

## Source layout

Android source:

```text
AndroidManifest.xml
build-apk.sh
src/com/macleanofduartenterprises/office/
res/
assets/
third_party/tesseract4android/
LICENSE-CODE.txt
```

Ubuntu/Debian source:

```text
maclean_office.py       Application shell and local library
unified_features.py     Document, spreadsheet, presentation, and PDF features
parity_features.py      Android-aligned controls and advanced parity features
vendor/                 Bundled pure-Python format libraries
bin/tesseract            Bundled OCR executable
share/tessdata/         OCR language data
maclean-office.desktop  Ubuntu/Debian launcher entry
```

## Known limitations

Maclean Office is an integrated local office implementation, not a claim of complete LibreOffice, Microsoft Office, or professional CAD compatibility.

Current limitations include:

- complex ODT, DOCX, ODS, XLSX, ODP, and PPTX layouts may not round-trip perfectly;
- complex embedded objects, advanced styles, charts, animations, and unsupported package parts may require additional validation;
- the Debian beta still has active fixes for selection, drag/resize behavior, large-spreadsheet responsiveness, renderer differences, and CAD interaction edge cases;
- some PDF appearance edits are rasterized;
- formula and spreadsheet compatibility is a supported subset rather than full Excel compatibility;
- full vector PDF object editing and DWG editing are not implemented;
- the desktop release currently targets `amd64`.

These limitations are documented so the operational Debian beta is not confused with a finished desktop replacement for every professional office or CAD workflow.

## License

Maclean Office is released under the **GNU Affero General Public License v3 (AGPLv3)**. See `LICENSE-CODE.txt` for the supplied license text. Bundled third-party components retain their own applicable licenses and notices.

## Developer

Maclean Of Duart Enterprises Corp.

Website: <https://macleanofduartenterprises.com>

**Maclean Office — Private, local-first, open source.**
