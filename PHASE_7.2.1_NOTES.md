# Label Studio Pro Universal Edition — Phase 7.2.1

## Implemented in this source package

1. Windows Explorer image drag-and-drop onto the design canvas (PNG/JPG/JPEG/BMP/GIF; up to 20 files per drop).
2. Shared image-import path for the Insert Image dialog and Explorer drop, with file-size (8 MB) and dimension (10,000 × 10,000 px) validation.
3. Initial image dimensions are calculated from the source aspect ratio and constrained to the label bounds.
4. Added Rounded Rectangle to the Insert ribbon, WPF canvas preview, printer raster renderer, and renderer document validation.
5. Existing serialized LabelObject fields and image Base64 storage were not changed; existing document compatibility is preserved by additive object-kind support.

## Not claimed / deferred

- No Windows MSBuild compile or physical printer test was run in this environment.
- Crop UI, brightness/contrast controls, image aspect-lock while resizing, and advanced crop handles remain future Phase 7.2.x work.
- Existing thermal dithering behavior was intentionally left unchanged.

## Windows verification

Run from the extracted project root in Windows PowerShell:

```powershell
.\tools\Build-And-Verify-Phase6.ps1 -Configuration Release
.\tools\Build-Installers.ps1 -Configuration Release
```

Then verify:
- Drag one PNG and one JPG from Explorer onto the canvas; each should appear as a separate image object.
- Drag multiple supported image files onto the canvas.
- Confirm unsupported files are rejected and an image larger than 8 MB is skipped with a status message.
- Insert a Rounded Rect from the Insert tab; verify selection, resize, save/reopen, PNG export, and a safe printer test on a non-production label.
- Open a pre-7.2.1 `.lspx` template and confirm its objects render as before.


## Follow-up patch 7.2.1.1
See `PHASE7.2.1.1_CORRECTIONS_VI.md` for the user-test corrections: editable white text on Inverse black regions, independent New/Open document windows, and a process-wide shared object clipboard.
