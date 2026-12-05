# YROP 1.0.0-rc1 • feature and limitations matrix

The interface uses black surfaces and white controls. Color is retained where it carries meaning: logos, actual ink swatches, photos, and document/media content. Existing tools are grouped by workflow rather than removed to simplify a screen.

| Area | Included | Limits to disclose |
|---|---|---|
| Browse, Recent and Settings | Permission-aware in-app file list, search in the displayed folder, supported extensions, folders, recent files, favorites and sorting. Settings controls the source, sort and recent card. | Not a recursive device-wide search. Android 10 uses a folder grant. Separate app installs do not share local state. |
| Photos | Crop and freeform proportions, rotate/flip, scale/export, manual tone/color/detail controls, curves, crop-aware filter previews, watermark/frames, lasso and shapes, wand, layers, text and fonts, pen/highlight-style markup, signature and transparent sticker gallery. | Manual editing only. No AI features or other apps’ proprietary effects. Presets and tabs apply to the current local draft. |
| PDFs | Continuous full-width pages, zoom, page picker and bookmarks, pen/highlighter styles, eraser, undo/redo, toggling marks, PDF Open with, original or annotated copy export, original share. | Ink stays in app until explicitly exported. Annotated exports are image-based and support at most 80 pages; original files are unchanged. Password/encryption and malformed input may fail with Android’s renderer. |
| Documents | DOCX formatting preview, text fallback, editable copies, local drafting, text formatting and DOCX/PDF exports. Editable plain text for supported text formats. | Reflow is not Word print layout. Editable Word copies keep supported text formatting; tables become text and images are not included. Not a full DOCX round-trip editor. |
| Spreadsheets | Workbook/worksheet navigation, saved values and formulas, saved cell styling and dimensions, merged ranges, supported charts, readable values fallback. CSV/TSV also open in text view. | Read-only; it does not recalculate formulas. Unsupported spreadsheet features may differ and large ranges are bounded. |
| Slides | Native PPTX preview, current slide, thumbnails, swipe/navigation, presentation mode and text fallback. | This is not PowerPoint’s renderer: unsupported effects, animation, fonts, and layouts can differ. |
| Drawing | Freehand and diagram tools, visible named ink swatches, object/style editing, undo/redo, local draft and PNG/SVG output. | Local editable draft, not a general vector-document importer. |
| Video | Local playback and resume, captions/audio where available, seek gestures, lock, framing, speed, fullscreen, A–B looping, sleep timer, and time jump. | Device codec and container support varies. No network playback, separate subtitle file import, or picture-in-picture in this candidate. |
| Collage | Visual layout chooser, photo slots, add/replace/reorder, frame controls, per-photo fit/fill, local draft and PNG export. | Local source permissions must remain valid to restore referenced photos. |
| Quick Tools | Image resize, extract PDF pages, smaller image-based PDF, Word↔PDF, new document and Quick Notes shortcuts. | PDF→Word editable extraction depends on Android version and available text; scanned pages stay images. Not OCR. |
| Quick Notes | Create, edit, search, retain and export local notes, with an explicit delete confirmation. | No web/cloud sync. Back up notes as text before replacing an install. |

## Files and privacy

The app does not request Internet access. Android 11+ offers optional special shared-storage access for read-only browsing of supported files; YROP skips hidden and private Android paths. Choose a folder instead if you want to limit access. Files are not changed by browsing or opening them. Export creates a separately chosen destination. Original and edited files are not sent anywhere automatically.
