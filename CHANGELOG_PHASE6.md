# Changelog v0.6.0 – Phase 6

- Added TIPTOP ERP Oracle integration window.
- Added Oracle ODP.NET Managed Driver 23.26.400.
- Added endpoint/service-name profile (DWIN suggested default; verify with DBA), credential input held in memory only.
- Added schema discovery using ALL_OBJECTS and ALL_TAB_COLUMNS.
- Added SELECT/WITH-only query guard, bind parameter parser/validation, 1..5000 row cap.
- Added Oracle read-only transaction for schema and data queries.
- Added standard label-field SQL aliases and direct handoff to Batch Print.
- Added UTF-8 CSV export for query output.
- Added local synchronization audit with SQL SHA-256 only; no password/raw SQL/record content.
- Kept Zebra ZPL II and TSC TSPL/TSPL2 printing pipeline unchanged.
- No write-back to ERP, inventory, WIP, production orders or TIPTOP documents.

Build/integration test status: static source prepared; Windows MSBuild, live DWIN query and physical printer validation remain pending.
