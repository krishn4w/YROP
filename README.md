# YROP

![YROP — Your files, one workspace](art/workspace.svg)

**Your files, one workspace.**

A native Android workspace to read, edit, create, and play. Start in Browse or Recent, open a local file, and pick up where you left off. No account, ads, cloud dependency, or AI features in this build.

[Releases](https://github.com/Krishn4w/YROP/releases) · [Feature guide](docs/FEATURES.md) · [Report a bug](https://github.com/Krishn4w/YROP/issues)

## What you can do

| Workspace | Start here |
| --- | --- |
| **Files** | Browse a folder or opt into shared storage, star files, or return to something from Recent. Open PDFs from Android’s **Open with** menu. |
| **Photo Studio** | Adjust light and color, crop freeform, work in layers, or turn a freehand lasso selection into a reusable transparent sticker. |
| **PDF Reader** | Scroll pages continuously, bookmark a page, mark it with your own pen or highlighter settings, and export a separate copy. |
| **Documents, Sheets & Slides** | Make an editable Word copy, inspect saved workbook values and supported charts, or present a local PPTX. |
| **Creative tools** | Draw with colored ink, build a collage, play a local video, jot down a Quick Note, or resize and convert with Quick Tools. |

YROP keeps the chrome black and white and leaves color to the work: your photo, pen, highlighter, or slide. Editing and exports run locally.

## Android prerelease

| | |
| --- | --- |
| Version | 1.0.0-rc1 |
| Minimum Android | Android 10 |
| Package | `com.krishn4w.yrop` |
| Status | Owner-tested release candidate; publication pending |

The source tree, original artwork, screenshots and signed APK are awaiting upload. When available, the signed APK and its SHA-256 checksum will be in [Releases](https://github.com/Krishn4w/YROP/releases). The GitHub-generated source ZIP is not an installer.

## What this candidate doesn’t do

- Office previews are not a pixel-perfect Office renderer. Sheets are read-only and use saved values; they do not recalculate formulas. Editable DOCX copies do not preserve all tables and images.
- Annotated PDF export produces image-based pages. Editable PDF-to-Word depends on available text and the Android version; there is no OCR.
- Video playback uses compatible local files and device codecs. No streaming or picture-in-picture in this build.

## About the project

I’m **Yash Raj** ([Krishn4w](https://github.com/Krishn4w)). I built YROP because opening, annotating, and exporting a file on my phone shouldn’t mean bouncing between apps. If something breaks, please include your Android version, the file format, and the steps to reproduce it. Use a sample file without personal data.
