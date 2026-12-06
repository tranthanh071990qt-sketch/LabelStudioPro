# Label Studio Pro Universal v0.7.5.0 — Barcode Font Manager

## Included in this source update
- Settings now opens Barcode Font Manager.
- Import local TTF/OTF files and ZIP packages containing TTF/OTF files.
- ZIP entries are reduced to safe file names before writing to the private application font folder.
- Font metadata is read using WPF GlyphTypeface where possible.
- A local XML registry stores font file, family name, and a user-selected symbology mapping.
- Font Manager labels and the nine Ribbon tabs have translations in en-US, vi-VN, zh-TW, zh-CN, ja-JP, and ko-KR.
- The workspace version and installer metadata are updated to 0.7.5.0.
- Build pipeline includes a static validator for the Font Manager.

## Important implementation boundary
The current Font Manager is a private font-library/import and mapping-management feature. The mapping is metadata and does not yet replace the ZXing encoder or automatically apply an imported font to barcode rasterization/printing. A font package needs its matching encoder and verified character map before it can produce a standards-compliant symbol. Do not select an arbitrary font as a substitute for EAN/UPC, Code 128, QR, or DataMatrix encoders. Existing ZXing rendering remains the standards-based rendering path.

## Imported font packages
The source does not bundle the user's four uploaded font packages. Users import their own files through Settings > Barcode Font Manager. This avoids redistributing third-party fonts without confirming their license grants.

IDAutomation states that barcode fonts generally require a two-step process: install the font and use a font encoder; Code 39 and Codabar are exceptions to the general encoder requirement. See:
- https://www.idautomation.com/barcode-fonts/installation-procedures/
- https://support.idautomation.com/Barcode-Learning/What-does-encode-mean/_1999

IDAutomation's licensing page also distinguishes redistribution and developer-licensed embedding/integration. Confirm the license for each font and encoder before shipping them inside a commercial installer:
- https://www.idautomation.com/licensing/software-license/

## Build on Windows
Run:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
.\tools\Build-And-Verify-Phase6.ps1 -Configuration Release
.\tools\Build-Installers.ps1 -Configuration Release
```

Windows x86/x64 compilation and runtime validation have not been performed in this authoring environment.
