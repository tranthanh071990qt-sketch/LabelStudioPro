# Label Studio Pro Universal Edition – Phase 7.3.1

## Mục tiêu
Tinh chỉnh workspace theo giao diện tham khảo: thanh thao tác nhanh, vùng thiết kế trung tâm, Toolbox bên trái, Properties và Layers bên phải. Không hiển thị tên Phase trong giao diện; chỉ hiển thị số phiên bản.

## Thay đổi
- Bổ sung workspace toolbar riêng bên dưới Ribbon: Canvas, bật/tắt Rulers, bật/tắt Grid, Fit, Zoom −/+, phần trăm zoom và DPI Preview.
- Rulers có thể ẩn/hiện độc lập, không tác động đến kích thước tài liệu hoặc dữ liệu in.
- Grid là lớp nền hiển thị trên DesignCanvas, không tham gia render/in.
- Fit tự tính zoom theo kích thước vùng nhìn hiện tại, giới hạn trong khoảng 25%–300%.
- Chuyển Layers/Object Explorer xuống dưới Properties theo bố cục tham khảo; vẫn hỗ trợ chọn nhiều lớp.
- Loại bỏ mọi nhãn Phase khỏi status/footer của cửa sổ chính. Footer chỉ hiển thị `v0.7.4.1`.
- Đổi tên hàm khởi tạo điều khiển cũ `InitializePhase3Controls` thành `InitializeEditorControls`.
- Cập nhật AssemblyVersion, AssemblyFileVersion và phiên bản Inno Setup thành 0.7.4.1.
- Bổ sung `Validate-Phase731-Static.ps1` vào pipeline build.

## Phạm vi không thay đổi
- Không thay đổi định dạng tài liệu, dữ liệu GS1, mã vạch, raster renderer, giao thức ZPL/TSPL hoặc lịch sử in.
- Không thay đổi hành vi in. Grid chỉ là nền hiển thị trên canvas.

## Kiểm thử cần thực hiện trên Windows
1. Build Release x86 và x64.
2. Mở ứng dụng: footer phải chỉ hiển thị `v0.7.4.1`, không hiển thị Phase.
3. Bật/tắt Rulers và xác nhận canvas không đổi kích thước tem.
4. Bật/tắt Grid và xác nhận lưới không xuất hiện trong DPI Preview, PNG export hoặc bản in.
5. Nhấn Fit với tem ngang, tem dọc và tem kích thước lớn; kiểm tra không bị cắt khỏi vùng nhìn.
6. Kiểm tra Layers ở dưới Properties, chọn nhiều lớp, ẩn/hiện/khóa đối tượng như trước.
7. In một tem test để xác nhận không thay đổi dữ liệu đầu ra.

> Chưa có kết quả build Windows trong gói source này. Cần build và kiểm thử trên máy Windows trước khi nghiệm thu.
