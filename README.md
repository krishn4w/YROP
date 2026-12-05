<div align="center">
<img src="art/yrop-logo-small.png" width="88" alt="YROP logo" />
<img src="art/workspace.svg" width="100%" alt="YROP — Your files. Your workspace." />
<p><strong>Native Android · Offline-first · Android 10+</strong></p>
<p><a href="#workspace">Explore features</a> · <a href="#on-device">Screenshots</a> · <a href="docs/FEATURES.md">Documentation</a> · <a href="https://github.com/Krishn4w/YROP/releases">Releases</a></p>
</div>

## One app. Your everyday workspace.

YROP brings photo editing, PDF markup, office documents, spreadsheets, presentations, drawing, video playback, collage, conversions, notes and local file browsing into one native Android workspace. Black-and-white controls keep attention on your content.

## On device

<div align="center">
<table>
<tr>
<td align="center" width="33%"><img src="art/screenshots/home-preview.webp" width="176" alt="Home dashboard" /><br/><strong>Workspace</strong></td>
<td align="center" width="33%"><img src="art/screenshots/photo-editor.webp" width="144" alt="Photo editing controls" /><br/><strong>Photo editor</strong></td>
<td align="center" width="33%"><img src="art/screenshots/drawing-preview.webp" width="176" alt="Drawing canvas" /><br/><strong>Drawing</strong></td>
</tr>
<tr>
<td align="center"><img src="art/screenshots/quick-tools.webp" width="144" alt="Quick Tools menu" /><br/><strong>Quick Tools</strong></td>
<td align="center" colspan="2"><img src="art/screenshots/pen-style.webp" width="176" alt="Pen colors, width, opacity and live preview" /><br/><strong>PDF pen customization</strong></td>
</tr>
</table>
<table>
<tr><td align="center"><img src="art/screenshots/pdf-navigation.webp" width="176" alt="PDF page navigation" /><br/><strong>PDF navigation</strong></td><td align="center"><img src="art/screenshots/video-controls.webp" width="176" alt="Video transport and playback controls" /><br/><strong>Video playback</strong></td></tr>
<tr><td colspan="2" align="center"><img src="art/screenshots/pdf-ink.webp" width="176" alt="PDF annotation controls" /><br/><strong>PDF annotation dock</strong></td></tr>
</table>
<sub>Eight owner-provided screenshot views, resized or cropped to focus on the interface. Private filenames and personal media are omitted where applicable. No simulated app screens.</sub>
</div>

## Workspace

[Files](#01--file-workspace) · [Photo editor](#02--photo-editor) · [PDF reader](#03--pdf-reader--annotations) · [Documents](#04--documents) · [Spreadsheets](#05--spreadsheets) · [Slides](#06--slides) · [Drawing](#07--drawing--diagrams) · [Video](#08--video-player) · [Collage](#09--collage) · [Quick Tools](#10--quick-tools) · [Notes](#11--quick-notes)

### 01 — File workspace

Browse local folders, choose device storage access, return to recent files, mark favorites and sort by the available criteria. Search tools and the currently displayed device folder. Open supported PDFs directly through Android's **Open with** menu.

### 02 — Photo editor

| Toolset | Controls |
| :--- | :--- |
| Geometry | Free edit, aspect ratio, straighten, horizontal and vertical perspective adjustments, distort, exact size, flip, rotate |
| Light | Exposure, brightness, contrast, lightness, highlights, shadows, white and black point |
| Color | Saturation, vibrance, warmth, tint |
| Detail | Fade, grain, noise, vignette, curves |
| Filters | Popular, film, classic and favorites, with crop-aware previews |
| Markup | Pen, lasso, mosaic, eraser, shapes, text, signature |
| Composition | Layers, pixel selection, manual cutouts, transparent sticker creation and thumbnail gallery |
| Watermarks | Custom, credit, date, match-day, score, team and frame templates |
| Export | Resize, compare, reset, undo/redo and Save copy |

Create a sticker using the lasso and reuse it from the local sticker gallery. No generative AI or cloud processing is needed.

### 03 — PDF reader & annotations

Continuous full-width pages, zoom, a page picker, bookmarks and original-file sharing. Enter annotation mode for pen, highlighter, eraser, undo/redo and mark visibility. Customize ink color, width and opacity with a live stroke preview.

Save a separate annotated copy without modifying the source. Annotated exports are image-based and bounded to 80 pages.

### 04 — Documents

Open DOCX previews or supported plain text. Create documents and editable copies, select and format text, adjust font and size, bold, italic, underline and alignment, then export DOCX or PDF. Supported text formatting is retained in editable copies; tables and images are not fully round-tripped.

### 05 — Spreadsheets

Browse worksheets, jump to a cell, inspect saved values and formulas, copy values, and view supported charts, cell styles and merged ranges. CSV/TSV can also be viewed as text. The workbook viewer is read-only and does not recalculate formulas.

### 06 — Slides

Open local PPTX presentations, navigate with previous/next, swipe, use the thumbnail browser, enter presentation mode and access a text fallback where needed. Original-file sharing is available. Complex PowerPoint effects and layouts may differ.

### 07 — Drawing & diagrams

A white paper canvas with named ink swatches, adjustable stroke size, freehand and diagram tools, object and canvas controls, undo/redo, local editable drafts and PNG/SVG export.

### 08 — Video player

Local video playback with resume, timeline scrubbing, skip gestures, captions and audio tracks where available, playback speed, framing, fullscreen, lock, time jump, A–B looping and sleep timer. Device codecs determine supported formats.

### 09 — Collage

Choose from visual layouts, fill empty photo slots, add or replace images, reorder, adjust each cell's fit/fill and framing, and export a PNG composition. Local drafts retain photo references when permissions remain valid.

### 10 — Quick Tools

| Action | Output |
| :--- | :--- |
| Resize image | Exact dimensions or preserved aspect ratio |
| Extract PDF pages | Selected page range as an image-based copy |
| Smaller PDF copy | Lower-resolution, image-based PDF |
| Word to PDF | Reflowed PDF from DOCX |
| PDF to Word | DOCX from available text or page images |
| New document | Create a local document |
| Quick Notes | Write or export a note |

PDF-to-Word text extraction depends on Android version and available text; this candidate does not perform OCR.

### 11 — Quick Notes

Create, edit, search and preview local notes. Changes can be saved automatically or explicitly, exported as TXT, and deleted after confirmation. No cloud sync.

**[Explore the complete feature guide](docs/FEATURES.md) · [See every UI option](docs/OPTION-MAP.md)**

## Android release

| | |
|---|---|
| Version | 1.0.0-rc1 |
| Android | 10+ (API 29) |
| Package | `com.krishn4w.yrop` |
| Testing | Owner-confirmed physical-device test |
| Availability | Signed APK and complete source upload pending |

[View releases](https://github.com/Krishn4w/YROP/releases). The signed APK and checksum will appear there when published.

## Local by design

No AI dependency or account required for included tools. Office previews are not full-fidelity Office editors; spreadsheet values are not recalculated. Annotated PDF exports are image-based. See the [complete feature and limitations guide](docs/FEATURES.md).

## Developer

**Yash Raj · [@Krishn4w](https://github.com/Krishn4w)**

[Report an issue](https://github.com/Krishn4w/YROP/issues) with Android version, format and reproduction steps using non-personal sample files.
