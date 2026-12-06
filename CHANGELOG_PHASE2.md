# Phase 2 changelog – 0.2.0

## Added
- Zebra profile selection for ZT510 203/300 dpi and ZT610 300/600 dpi.
- USB transport through selected Windows printer queue using RAW print data and Winspool APIs.
- LAN transport using direct TCP RAW with configurable host/IP and port (default 9100).
- Queue/TCP connectivity checks.
- Basic ZPL II generator for text, Code 128 and QR Model 2.
- DPI-based mm-to-dot conversion, label-boundary validation and copy count.
- Print test label, print current label and export `.zpl`.

## Limitations
- Not compiled or physically tested in this build environment.
- ASCII-only Phase 2 payload; no Vietnamese/Unicode font rendering yet.
- No scanner validation, GS1 AI/FNC1 parser, full symbology catalog or media sensor calibration.
- ZPL job submission is not proof of successful physical printing.
