# Label Studio Pro Universal v0.7.4.4 – Barcode Standards Correction

## Scope
- Keeps the v0.7.4.2 workspace/toolbox and the existing ZXing.Net 0.16.11 dependency.
- Makes barcode format normalization explicit (EAN-13/EAN13, UPC-A/UPCA, QR Code/QRCODE, etc.).
- Verifies that each supported symbology is mapped to its own ZXing `BarcodeFormat`.
- Passes the selected enum directly to `BarcodeWriter.Format`; unknown formats throw instead of silently falling back to Code 128.
- Uses symbology-specific human-readable digit grouping for EAN-13, EAN-8, UPC-A and UPC-E.
- Updates application/assembly/installer version to 0.7.4.4.
- Updates the workspace static validator and adds `Validate-Barcode-Phase743-Static.ps1`, called by the existing build script.

## Supported encoder mappings
CODE_128, CODE_39, CODE_93, EAN_8, EAN_13, UPC_A, UPC_E, ITF, CODABAR,
QR_CODE, DATA_MATRIX, PDF_417 and AZTEC.

GS1 remains limited to the existing GS1-128 and GS1 DataMatrix paths. This update does not claim GS1 DataBar, MSI Plessey or Composite support.

## Important
Static source checks and XAML XML parsing were performed in the current environment. A Windows WPF x86/x64 build, barcode scanner verification, and physical printer verification have NOT been performed here.

## Windows build
From the extracted project root in PowerShell:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
.\tools\Build-And-Verify-Phase6.ps1 -Configuration Release
.\tools\Build-Installers.ps1 -Configuration Release
```

## Acceptance test matrix
1. EAN-13: 5901234123457
2. EAN-8: 96385074
3. UPC-A: 036000291452
4. UPC-E: 04252614
5. Code 39: ABC-1234
6. Code 128: LSP-TEST-123
7. QR Code: https://example.com
8. Data Matrix: LSP-DM-001
9. PDF417: LSP-PDF417-001
10. Aztec: LSP-AZTEC-001
11. ITF: 1234567890
12. Codabar: A123456B

For every item, verify: displayed symbology, decoded value using a scanner/app, saved/reopened document, PNG/export output and one physical print. Do not accept visual appearance alone.
