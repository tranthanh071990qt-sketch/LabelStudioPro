# Label Studio Pro – Free Edition v0.6.0 (Phase 6)

Phần mềm Windows thiết kế tem nhãn barcode, hỗ trợ Zebra ZPL II, TSC TSPL/TSPL2, Excel/CSV batch printing và kết nối đọc dữ liệu TIPTOP ERP qua Oracle.

## Chức năng mới Phase 6

- Kết nối Oracle bằng ODP.NET Managed Driver.
- Endpoint mặc định gợi ý: port 1521, Service Name `DWIN` (cần DBA xác nhận DWIN là service hay SID).
- Test connection, duyệt schema owner / table / view / columns.
- Chạy SELECT/WITH với bind parameter, transaction `SET TRANSACTION READ ONLY`, giới hạn tối đa 5.000 dòng.
- Kết quả đưa thẳng sang Batch Print; không cần xuất CSV trung gian.
- Alias dữ liệu chuẩn: MATERIAL_CODE, MATERIAL_NAME, PRODUCT_CODE, LOT_NUMBER, PRODUCTION_ORDER, SERIAL_NUMBER, QUANTITY, PRODUCTION_DATE, EXPIRY_DATE, PROCESS_CODE, WAREHOUSE_CODE, LOCATION_CODE.
- Audit local không lưu password/raw SQL/record values.

## Build

Yêu cầu Visual Studio 2019/2022, .NET Framework 4.8 Developer Pack, NuGet restore.

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force
.\tools\Validate-Phase6-Static.ps1
.\tools\Build-And-Verify-Phase6.ps1
```

Build script tạo hai output Release x86 và Release x64 dưới `artifacts\Phase6`.

## Oracle / TIPTOP

Project dùng `Oracle.ManagedDataAccess` 23.26.400 (NuGet). Tài khoản kết nối cần được DBA cấp theo nguyên tắc least privilege: CREATE SESSION và SELECT trên các view/bảng được duyệt. Không dùng DBA/SYS cho ứng dụng vận hành.

Phase 6 không ghi dữ liệu ngược vào TIPTOP. Không cập nhật kho, WIP, lệnh sản xuất hoặc chứng từ. Kết nối chỉ đọc, theo yêu cầu; chưa có đồng bộ nền/lịch chạy tự động.

**Không hard-code tên bảng TIPTOP.** Database DWIN hiện chưa có data dictionary/schema trong gói dự án. Cần DBA xác nhận schema owner và column map thực tế trước khi cấu hình query. `samples/TIPTOP_QUERY_TEMPLATE.sql.template` là khung chứa placeholder, không chạy trực tiếp.

Đọc `docs/PHASE6_TIPTOP_CONNECTOR_GUIDE_VI.md` và `docs/PHASE6_DBA_DEPLOYMENT_CHECKLIST_VI.md` trước khi kết nối môi trường nhà máy.

## Phase 6.1 – Shared Database foundation (SQL Server)

Đã bổ sung bộ khung ASP.NET Core 8 API, SQL Server schema và HTTP client mẫu tại `server/`, `database/`, `client-shared/`. Đây là nền tảng triển khai thử nghiệm, chưa thay thế luồng PrintHistoryService đang lưu local JSON. Xem `docs/phase6.1/SHARED_DATABASE_DESIGN_VI.md` và `docs/phase6.1/DEPLOYMENT_CHECKLIST_VI.md` trước khi triển khai.


## Phase 2 – Localization & Modern UI (v0.7.1)

- Thêm lựa chọn 6 ngôn ngữ giao diện: en-US, vi-VN, zh-TW, zh-CN, ja-JP, ko-KR.
- Ngôn ngữ được lưu theo tài khoản Windows tại `%AppData%\LabelStudioPro\ui-language.txt`.
- Tài nguyên dịch nằm trong `src\LabelStudioPro\Localization\Strings.*.resx`; có thể bổ sung key mới theo cùng cấu trúc.
- Giao diện dùng Segoe UI và style điều khiển thống nhất.
- Build lại cả x86/x64 trên Windows trước khi phát hành; xem `docs\PHASE2_LOCALIZATION_MODERN_UI_VI.md`.
