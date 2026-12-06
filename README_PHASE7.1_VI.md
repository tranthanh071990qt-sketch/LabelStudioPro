# Label Studio Pro Universal Edition – Phase 7.1

**Phase:** Graphics & Text Engine  
**Nền tảng:** Windows WPF / .NET Framework 4.8  
**Build:** x86 và x64  

## Build

Giải nén vào thư mục mới, ví dụ `C:\LabelStudioPro_Universal_Phase7_1`, sau đó mở PowerShell:

```powershell
Set-Location "C:\LabelStudioPro_Universal_Phase7_1"
powershell -NoProfile -ExecutionPolicy Bypass -File ".\tools\Build-And-Verify-Phase6.ps1" -Configuration Release
powershell -NoProfile -ExecutionPolicy Bypass -File ".\tools\Build-Installers.ps1" -Configuration Release
```

Lệnh Build đầu tiên tự chạy `tools\Validate-Phase71-Static.ps1` trước khi restore và build.

## Các mục mới

- Text: foreground, background on/off, Paragraph/wrap, no-wrap, Auto-fit shrink-to-fit.
- Font: danh sách font cài trong Windows, Segoe UI làm font mặc định/fallback.
- Shapes: Rectangle, Ellipse, Line với Fill, Stroke, Stroke width.
- Inverse: đảo pixel đen/trắng trong vùng hình chữ nhật có thể xoay.
- Image: Threshold, Floyd–Steinberg, Atkinson, Ordered dithering.
- Localization: bổ sung nhãn Phase 7.1 cho English, Vietnamese, Traditional Chinese, Simplified Chinese, Japanese và Korean.

## Ghi chú an toàn

Không cài đè bản đang chạy. Giữ lại bộ cài Phase 7.0.2 để rollback. Chỉ phát hành Phase 7.1 sau khi Build x86/x64 và in thử Zebra ZT510 / TSC TE300.

Chi tiết và giới hạn: xem `PHASE7.1_CHANGELOG_VI.md`.
