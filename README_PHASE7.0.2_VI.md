# Label Studio Pro Universal Edition – Phase 7.0.2

Bản cập nhật nâng cao thao tác biên tập đối tượng sau Phase 7.0.1.

## Build trên Windows
Mở PowerShell tại thư mục gốc dự án:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File ".\tools\Build-And-Verify-Phase6.ps1" -Configuration Release
powershell -NoProfile -ExecutionPolicy Bypass -File ".\tools\Build-Installers.ps1" -Configuration Release
```

Giữ lại bản cài Phase 7.0.1 để có thể quay lui. Cài bản mới trên máy thử nghiệm trước khi triển khai rộng.

## Các nút mới trên thanh công cụ
- Distribute H / Distribute V
- Front / Back
- Lock / Unlock
- Show / Hide
- Copy Format / Apply Format
- Snap Grid / Snap Objects

## Phím và thao tác
- Kéo Rotate handle quanh tâm đối tượng để xoay; Shift bắt góc 15 độ.
- Kéo các handle resize khi nhiều đối tượng đang chọn để scale theo khung bao chung.
- Snap Grid mặc định bật, lưới 1 mm.
- Snap Objects mặc định bật, bắt cạnh đối tượng khác trong dung sai 1.2 mm.

Xem `PHASE7.0.2_CHANGELOG_VI.md` để biết giới hạn và checklist nghiệm thu.
