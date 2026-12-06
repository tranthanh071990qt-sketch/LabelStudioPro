# Changelog – Phase 3 / v0.3.0

## Added

- ZXing.Net 0.16.11 package reference.
- Barcode catalog: Code 128, Code 39, Code 93, EAN-8, EAN-13, UPC-A, UPC-E, ITF, Codabar, QR Code, Data Matrix, PDF417 and Aztec.
- GS1 human-readable AI parser for a practical set of common AIs, including FNC1/group-separator preparation for GS1-128 and GS1 DataMatrix.
- Retail barcode validation for EAN-8/EAN-13/UPC-A and UPC-E (including UPC-E expansion/check digit); HRI check digit calculation when omitted.
- Windows installed-font selector, Unicode Vietnamese text rendering, bold/italic/underline and text alignment.
- Full-label binary monochrome raster renderer with a shared preview/ZPL threshold and mm-to-dot conversion at 203/300/600 dpi.
- Chunked ZPL `^GFA` output so each graphic block stays below the configured 90,000-byte raw block target.
- Full-resolution DPI Preview and PNG export.
- Phase 2 `.lspx` compatibility mapping for older barcode object kinds.

## Changed

- ZPL output now uses a full-label raster rather than native Zebra text/barcode fields. This supports arbitrary Windows fonts and a broader barcode set but increases ZPL payload size.
- Printer transport now sends ASCII ZPL (graphic payload is hex).
- Sample label now includes Vietnamese text and generic barcode object properties.

## Not completed / not verified

- No build/run on Windows in the source-generation environment.
- No physical ZT510 / ZT610 print test, barcode scanner verification, barcode verifier test, or measurement report.
- No full GS1 AI catalog/official certification.
- No automatic media calibration, printhead status, darkness/speed tuning or Z64 compression.
- No TSC transport yet.

## Verification kit – 2026-11-28

- Added Windows PowerShell automation to restore NuGet and build Release x86 and x64.
- Added sample LSPX validation, DPI conversion smoke checks and PE architecture validation.
- Added Windows build/instruction guide and ZT510 203 dpi acceptance form.
- Static checks in the current Linux environment passed for project/XAML XML, project file references, XAML event handlers, sample label bounds and DPI conversion.
- Windows compilation and physical printer acceptance remain pending; no EXE or hardware pass is claimed.
