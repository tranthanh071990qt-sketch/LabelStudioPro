# Changelog – Phase 5.1 (v0.5.1)

## Added
- TSC TSPL/TSPL2 generator using binary `BITMAP` payload.
- TSC raster profiles: 203 dpi = 8 dots/mm; 300 dpi TE300 coordinate pitch = 11.8 dots/mm with integer truncation.
- Preset profiles: TC200/210, TC300/310, TE200/210, TE300/310, TX300 and TTP-345.
- GAP, BLINE and CONTINUOUS media mode handling.
- Optional DENSITY override 0–15; default is to preserve printer setting.
- GAPDETECT / BLINEDETECT media calibration command with operator confirmation.
- TSC LAN status polling via ESC ! ?.
- TSPL export, USB RAW / TCP RAW transport, batch print and exact binary-payload reprint.
- TSC-specific preview density and PNG DPI metadata.
- TE300 selected as the startup profile; USB Windows RAW queue selected as the default transport.
- TE300 USB 2.0 interface warning; LAN RAW requires an external print server/USB-Ethernet bridge.
- TSPL jobs now emit SIZE/GAP/BLINE in explicit dot units to keep the label page, sensor values and BITMAP payload aligned.
- Build/test scripts updated for TE300 100 × 50 mm = 1180 × 590 dots (148 bytes per row; 87,320 bitmap bytes).

## Important
- Build and physical printer acceptance have not been performed in this Linux environment.
- This TE300-focused update uses the 11.8 dots/mm TSPL coordinate pitch; its print dimensions must still be measured on the actual printer before production.
- TSC speed, cutter and peeler commands are intentionally not emitted because model/options vary.
