# Maclean-Office
Maclean office, Office app like libre and microsoft office Agvpl 3 licensed with multifile management See the readme and attached PDF and example files. 

<img width="1254" height="1254" alt="1000081413" src="https://github.com/user-attachments/assets/8eafa909-bff3-4079-84ef-3dd338120363" />


Maclean Office

Your Office On Your Phone.

A private, local-first, open-source office suite for Android.

Version: 0.0.23
Version Code: 23
Platform: Android
License: GNU Affero General Public License v3 (AGPLv3)
Developer: Maclean Of Duart Enterprises Corp.

---

Overview

Maclean Office is an Android productivity application designed to provide document creation, editing, viewing, conversion, and management in one integrated workspace.

The application supports word processing, spreadsheets, presentations, PDF documents, and CAD drawings, alongside common text and structured-data formats.

Designed for local operation, Maclean Office does not require an internet connection, cloud account, subscription, or external document-processing service.

Core Principles

- Private: Documents are processed locally.
- No Tracking: No advertising, analytics, or tracking services.
- Open Source: Source code available under AGPLv3.
- Offline: Document processing without network access.
- Customizable: Appearance, colors, fonts, and editing preferences.
- Integrated: Multiple document systems within one application.
- Device Storage: Access and save documents on the Android device.

Supported File Formats

Category| Formats
Word Processing| ODT, DOCX, TXT
Spreadsheets| ODS, XLSX, CSV
Presentations| ODP, PPTX
PDF| PDF
CAD Drawings| DXF
Structured Documents| JSON, XML
Web/Text Documents| HTML, Markdown

Maclean Office provides local viewing, editing, or conversion operations for these formats. The extent of formatting preservation and editing capability varies by format.

<img width="1672" height="941" alt="1000081474" src="https://github.com/user-attachments/assets/26ad5f34-e49d-4922-8668-f212085e3d26" />


---

1. Document Editor

The Writer-style document editor provides a mobile workspace for creating and modifying text documents.

Text Editing and Formatting

- Create, open, edit, and save documents.
- Bold, italic, and underline.
- Font family selection.
- Text color selection.
- Text highlighting and fill colors.
- Page background colors.
- Left, center, and right alignment.
- Insert text and document elements.
- Undo and redo.
- Search within documents.
- Word count.
- Page setup.
- Document review tools.
- Local comments.
- Session-based track changes and revision history.

Rich Text Formatting

Text formatting can be applied to selected content or configured at the insertion point for newly entered text.

The current implementation includes caret-level formatting for:

- Bold
- Italic
- Underline
- Font family
- Text color

Formatting changes are designed to preserve previously entered text rather than restyling the entire document.

DOCX and ODT serialization includes support for retaining common text formatting, including color, fonts, bold, italic, and underline.

Document Navigation

- Vertical swipe navigation between pages.
- Previous and next page controls.
- Jump directly to a page number.
- Separate View and Edit modes.
- Zoom controls.
- Paginated reading surfaces.

<img width="1080" height="2400" alt="1000082389" src="https://github.com/user-attachments/assets/5793479d-ef7d-4a1c-98df-07323b6d46fd" />


---

2. Spreadsheet Editor

Maclean Office includes a spreadsheet workspace for creating, viewing, and editing tabular information.

Spreadsheet Features

- Editable spreadsheet cells.
- Scrollable grid.
- Formula input bar.
- Cell references.
- Basic formula calculation.
- Row duplication.
- Data sorting.
- Manual recalculation.
- Currency and percentage display.
- Cell alignment.
- Bold formatting.
- Text and cell fill colors.
- Spreadsheet background and grid-line colors.
- Cell boundary visibility.
- Spreadsheet export.

Formula Support

The local formula engine supports arithmetic operations, cell references, ranges, and functions including:

"SUM", "AVERAGE", "MIN", "MAX", "COUNT"

Circular-reference protection is included.

Cell Borders

Spreadsheet cells support configurable borders, including:

- All borders
- No borders
- Bottom border
- Left and right borders
- Outer table borders
- Horizontal row borders

Spreadsheet-to-PDF export supports table rendering, column sizing, header rows, landscape pages for wide tables, and pagination.

Limitation: Complete Excel formula compatibility, advanced charting, and full desktop spreadsheet fidelity are not yet implemented.

<img width="1080" height="2400" alt="1000082393" src="https://github.com/user-attachments/assets/26912b86-882d-4226-aefc-365b486041a5" />


---

3. Presentation Editor

Maclean Office includes an integrated presentation workspace for ODP and PPTX files.

Presentation Features

- Create and open presentations.
- Edit slide text.
- Add slides.
- Navigate between slides.
- View slide thumbnails.
- Apply text formatting.
- Modify text colors and fonts.
- Save presentation documents.
- Export presentation content.
- View slides using swipe navigation.
- Jump to specific slide numbers.

The application includes package-preservation functionality intended to retain existing presentation resources and relationships when updating supported content.

Advanced animation, transitions, embedded-object editing, and complete PowerPoint layout fidelity remain areas for future development.

---

4. PDF Tools

Maclean Office provides a local PDF viewer and document utility workspace.

Viewing and Navigation

- Open PDF documents.
- Render individual pages.
- Pinch to zoom.
- Pan around pages.
- Vertical page swiping.
- Optional horizontal reader-style swiping.
- Previous and next page navigation.
- Search by page number.
- Persistent local PDF bookmarks.
- Extract embedded text.

PDF Operations

- Merge PDF files.
- Split documents.
- Delete pages.
- Rotate pages.
- Reorder pages.
- Export individual pages.
- Compress PDF documents.
- Apply watermarks.
- Add page notes.
- Add text signatures.
- Create PDFs from text.
- Convert supported documents to PDF.
- Display PDF document information.

Offline OCR

Maclean Office includes the open-source Tesseract4Android OCR runtime.

Bundled recognition models:

- English
- Russian

OCR runs locally and can assist with extracting text from scanned PDF pages.

Important: Some appearance-changing PDF operations use rasterized rendering. Full vector-preserving PDF object editing is not yet implemented.

<img width="1080" height="2400" alt="1000082397" src="https://github.com/user-attachments/assets/552809fd-9926-461f-8aee-981284edc7e2" />


---

5. CAD Drawing Editor

Maclean Office includes an integrated DXF CAD workspace.

Supported CAD Entities

- LINE
- CIRCLE
- ARC
- LWPOLYLINE
- TEXT
- MTEXT

Drawing Tools

- Select entities.
- Draw lines.
- Draw circles.
- Create arcs.
- Create polylines.
- Insert text.
- Move entities.
- Copy entities.
- Rotate entities.
- Scale entities.
- Delete entities.
- Measure geometry.
- Undo and redo.
- Pan and zoom.
- Fit drawing to screen.
- Grid display.
- Snap controls.
- Layer listing.
- Entity properties.
- Entity and line colors.
- Closed-polyline fill colors.
- Drawing background colors.

DXF Saving and Export

The DXF writer includes structural validation, entity-count checks, CAD header information, drawing extents, and read-back validation.

Arcs use a three-point drawing workflow to allow practical control of their radius.

DXF drawings can also be exported as visually rendered PDF documents rather than raw DXF text.

Limitation: Full DWG editing, advanced CAD entity coverage, and complete compatibility with professional CAD software are not guaranteed.

<img width="1080" height="2400" alt="1000082395" src="https://github.com/user-attachments/assets/52080b6e-f1e3-4fa8-a233-ddd6877235c4" />


---

6. File Conversion

The application includes a standalone local conversion workflow.

Conversion Process

1. Open the conversion tool from the sidebar or home toolbar.
2. Select the desired output format.
3. Search for an existing document or browse device storage.
4. Select the source file.
5. Convert and save the resulting document.

Conversion Features

- Search local files.
- Choose files using the Android document picker.
- Convert without opening the document editor.
- Export supported documents to PDF.
- Convert PDF text to editable documents.
- Use offline OCR for scanned PDFs.
- Render DXF drawings to PDF.
- Preserve the original document while exporting a separate copy.

Available output options include PDF, ODT, ODS, ODP, DOCX, XLSX, PPTX, TXT, CSV, and HTML.

Conversion fidelity depends on the source and destination formats. Complex layouts and unsupported features may not transfer completely.

---

7. Document Management

The home screen provides a unified document library.

Library Features

- Recent documents.
- Search documents by name.
- Filter by document category.
- List and grid views.
- Open local documents.
- Create new files.
- Access supported device folders.
- Open supported documents from other Android applications.
- Share documents.
- Remove items from recent files.

Device Storage

When Android's All files access permission is enabled, newly created documents can be saved to:

"Documents/Maclean Office"

The application also supports Android's Storage Access Framework for selecting files and folders.

Previously created private documents can be migrated to public storage when the required access is available.

A cached library snapshot helps display recent files without waiting for a full device-storage scan.

Sharing

Share / Send is available from three locations:

1. Document overflow menu on the home screen.
2. Document View menu.
3. Document Edit menu.

Files are shared using a private Android content provider with temporary recipient access.

<img width="1080" height="2400" alt="1000081476" src="https://github.com/user-attachments/assets/4a4ea15d-3b83-4ef6-96dd-940def00caf5" />

---

8. Appearance and Customization

Maclean Office includes customizable interface and document appearance controls.

Application Appearance

- Dark mode.
- Light mode.
- Material-style appearance option.
- Full-spectrum accent-color wheel.
- Hue and saturation selection.
- Brightness adjustment.
- Pastel color options.

Document Colors

The color controls can be used for supported text, highlights, page backgrounds, spreadsheet cells, grid lines, CAD entities, drawing backgrounds, and PDF canvas backgrounds.

The available controls depend on the active document editor.

---

9. Privacy and Security

Maclean Office is designed around local document processing.

The supplied Android manifest does not request the "INTERNET" permission.

The application does not require:

- A cloud account.
- Online document conversion.
- Advertising services.
- Analytics services.
- Tracking SDKs.
- Google account authentication.

Documents are processed using local application components and Android storage facilities.

Storage permissions: The application requests storage-related permissions, including "MANAGE_EXTERNAL_STORAGE". On supported Android versions, broad storage access must be authorized separately through Android's Special app access settings.

---

10. Recent Development Updates

Version 0.0.23 — Fix 16

Corrected the text-formatting regression that caused previously entered text to change when selecting a new font or color.

Changes include:

- Removed whole-editor text-color and typeface changes from the Writer insertion-formatting path.
- Introduced caret-level insertion formatting.
- Preserved previously entered text formatting.
- Updated rich-text serialization to avoid applying current formatting defaults to older text.

Version 0.0.22 — Fix 15

Expanded insertion-point formatting:

- Bold while typing.
- Italic while typing.
- Underline while typing.
- Font selection combined with bold and italic.
- Formatting support in editable presentation text.
- DOCX/ODT formatting persistence.
- Rich-text PDF export improvements.

Earlier Improvements

- Swipeable document navigation and PDF bookmarks.
- Faster return from documents to the home library.
- Updated Maclean Office application icon.
- Document and spreadsheet color controls.
- Device-storage integration.
- Presentation slide creation.
- Spreadsheet formulas and formatting.
- DXF structural validation.
- PDF editing safeguards.
- Document package-preservation improvements.
- Automated regression tests.

---

11. Installation

Maclean Office is distributed as an Android APK.

To install:

1. Obtain the signed APK from the project's release distribution.
2. Allow installation from the selected source in Android settings if required.
3. Install Maclean Office.
4. Open the application.
5. Configure document storage and appearance preferences.

Broad file access is optional for workflows using Android's document picker, but is needed for the application's full shared-storage scanning functionality.

12. Building from Source

The source distribution contains a native Java Android application and a direct APK build script.

Requirements

- Android SDK
- Java Development Kit
- Android build tools
- "javac"
- "aapt2"
- "d8"
- "zipalign"
- "apksigner"

Build Command

./build-apk.sh

The supplied build script uses the Android SDK tools directly.

For release signing, place an authorized signing keystore at:

signature/release.keystore

Do not commit private signing keys or passwords to a public repository.

Source Structure

Maclean-Office/
├── AndroidManifest.xml
├── README.md
├── LICENSE-CODE.txt
├── RELEASE-NOTES.txt
├── build-apk.sh
├── src/
│   └── com/macleanofduartenterprises/office/
│       ├── MainActivity.java
│       ├── PagedTextView.java
│       ├── PagedViewContainer.java
│       ├── PdfDocumentView.java
│       ├── PdfTools.java
│       ├── DxfEditorView.java
│       ├── DxfView.java
│       ├── DxfRoundTripValidator.java
│       ├── SpreadsheetFormulaEngine.java
│       ├── OfficePackageRoundTrip.java
│       └── ShareFileProvider.java
├── res/
├── assets/
├── third_party/
├── docs/
└── tests/

13. Testing

The source includes host-side regression tests for document-processing components.

Run:

./tests/run-regression-tests.sh

Regression coverage includes:

- Document package preservation.
- Rich-text formatting properties.
- Spreadsheet formulas.
- DXF structural validation.
- Supported round-trip serialization operations.

Passing these tests does not establish full compatibility with every external office or CAD application.

---

14. Known Limitations and Future Development

Maclean Office remains a lightweight Android office implementation rather than a complete desktop-equivalent document engine.

Future priorities include:

- Improved DOCX, XLSX, PPTX, and OpenDocument layout fidelity.
- Broader spreadsheet formula support.
- Advanced spreadsheet charts.
- Additional presentation editing capabilities.
- More comprehensive CAD entity support.
- Full vector-preserving PDF editing.
- Expanded document round-trip compatibility testing.
- Improved performance on large documents.
- Further interface and accessibility improvements.

Planned Desktop Platforms

Future Maclean Office editions are planned for:

- Windows
- Ubuntu
- Debian

These desktop versions are not included in the current Android source distribution.

---

15. Open-Source License

Maclean Office is distributed under the GNU Affero General Public License, Version 3 (AGPLv3).

See "LICENSE-CODE.txt" for the supplied license text.

The application includes third-party open-source components, including Tesseract4Android and English/Russian OCR models. Their respective licensing information is provided in the source distribution.

Third-party components retain their own applicable licenses.

16. Developer

Maclean Of Duart Enterprises Corp.

Website: https://macleanofduartenterprises.com

Maclean Office is developed as a privacy-focused, locally operated productivity application with an emphasis on open-source software, practical document management, and user control.

---

Maclean Office — Your Office On Your Phone.

Private • Local-First • No Tracking • Open Source
