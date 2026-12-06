# Label Studio Pro Universal Edition — Phase 7.0

## Implemented in this source update

- Added shape objects: Rectangle, Ellipse and Line to the design toolbox.
- Added persisted object properties `Rotation`, `FillColor`, `StrokeColor`, and `StrokeWidth` to the document model. Existing `.lspx` JSON documents remain backward compatible because these are additive fields.
- Added rotation property editing (degrees) for selected objects and WPF canvas rotation preview.
- Added eight resize handles (corners and edge midpoints) for the selected object.
- Added zoom controls (25%–300%, 100% reset) and a zoom-aware design canvas.
- Added horizontal and vertical rulers with 5 mm minor and 10 mm labeled major ticks.
- Added canvas boundary warning for rotated objects that extend beyond the label.
- Added Undo/Redo document snapshots (up to 100 undo states), Ctrl+Z and Ctrl+Y.
- Added raster print rendering for Rectangle, Ellipse and Line, plus rotation of Text, Barcode, Image and Shape objects. This feeds the existing Zebra ZPL raster and TSC TSPL raster paths.

## Important scope notes

This is Phase 7.0 foundation work, not the complete ZebraDesigner feature set. The current update does not yet implement multi-select, group/ungroup, alignment/distribution, drag-to-rotate handle, layer/object explorer, snap-to-grid, or a complete bleed/safe-margin editor. The ruler is a first-pass millimeter ruler; its scroll-offset synchronization and print calibration need acceptance testing on Windows.

The eight resize handles currently resize the selected object's bounding box. Rotated-object resize behavior is approximate; rotate first, then verify dimensions and print output.

## Build and acceptance

1. Open `src/LabelStudioPro/LabelStudioPro.csproj` in Visual Studio Build Tools / Visual Studio.
2. Build Release x86 and Release x64 using the existing `tools/Build-And-Verify-Phase6.ps1` script.
3. Run `tools/Build-Installers.ps1 -Configuration Release` to produce both installers.
4. Test old `.lspx` files, new shape objects, resizing, rotation, Undo/Redo, rulers, zoom, PNG preview, Zebra ZT510 USB print, and TSC TE300 print.
5. Do not distribute this update until both architectures build on Windows and the rotated-object print tests pass.

## Compatibility and safety

- Target framework remains .NET Framework 4.8.
- Existing printer transports, printer language generators, database connector and batch-print workflows are retained.
- Existing document fields and object kinds are retained; new object properties are additive.
