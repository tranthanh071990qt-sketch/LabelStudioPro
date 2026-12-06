# Changelog – Phase 4 / v0.4.0

## Added

- Excel `.xlsx` import using .NET ZIP/Open XML and XML parsing; no Microsoft Excel automation/deployment is required.
- CSV/TXT import with UTF-8 (and Windows default encoding fallback), automatic comma/semicolon/tab delimiter detection, quoted fields and escaped quotes.
- First-row headers, duplicate-header validation, blank-row skipping and common Excel date-style normalization for 1900/1904 date systems.
- Template placeholders in text and barcode values: `{FIELD_NAME}`, `{SERIAL}`, `{ROW}`, `{TODAY}` and `{TODAY:format}`.
- Automatic column matching plus editable field-to-source-column mapping.
- Configurable serial generator: prefix, start, step and zero-padding digits; source serial option when generation is disabled.
- Preflight validation for missing/blank placeholders, serial settings, duplicate serials within a batch and serials already reserved/submitted for the same template in local history.
- Per-row preview at the currently selected printer DPI.
- Batch print with selected rows or all valid rows, copies per row, progress, cancellation after the current send and stop-on-send-failure behavior.
- Persistent local print history and exact ZPL payload archive for reprint.
- Reprint creates a new audit record, shows the current destination, serializes reprint actions, and blocks reprint when the active DPI differs from the archived job DPI.
- Local history folder is `%LOCALAPPDATA%\LabelStudioPro\PrintHistory`.

## Operational semantics

- `Submitted` means the payload was handed to the Windows RAW spooler or TCP socket. It is not a physical-printer acknowledgement.
- If a send fails, the current batch stops to avoid uncontrolled continuation.
- ZPL archives contain the rasterized label content; protect the local history folder according to factory IT policy.

## Not included in Phase 4

- Legacy `.xls` BIFF import.
- Direct Oracle/TIPTOP integration.
- Printer-side per-label acknowledgement, automatic media status, or count reconciliation.
- TSC TSPL/TSPL2 output.
