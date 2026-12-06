# Label Studio Pro Universal Edition – Phase 7.0.1

## Phạm vi
Bản cập nhật tiếp theo sau Phase 7.0 đã được người dùng build, cài đặt và xác nhận in thành công. Mục tiêu là hoàn thiện thao tác chỉnh sửa nhiều đối tượng và quản lý đối tượng trên canvas.

## Thay đổi mã nguồn
- Thêm `GroupId` tùy chọn vào `LabelObject`; tương thích dữ liệu cũ do trường mới không bắt buộc.
- Thêm Object Explorer ở panel bên phải; chọn nhiều đối tượng và đồng bộ lựa chọn với canvas.
- Ctrl/Shift + click đối tượng để thêm/bỏ khỏi vùng chọn.
- Kéo một đối tượng trong vùng chọn để di chuyển các đối tượng đã chọn cùng nhau.
- Group/Ungroup; khi chọn một thành viên nhóm, các thành viên cùng nhóm được chọn.
- Align Left/Center/Right và Top/Middle/Bottom cho từ hai đối tượng trở lên.
- Thêm tay nắm Rotate phía trên đối tượng; kéo ngang để xoay tinh chỉnh (2 độ/DIP). Thuộc tính Rotation tiếp tục được lưu trong tài liệu.
- Ctrl + con lăn chuột để zoom canvas; con lăn thông thường vẫn dành cho cuộn vùng làm việc.
- Phím tắt Ctrl+G Group, Ctrl+Shift+G Ungroup.

## Giới hạn cần nghiệm thu
- Xoay bằng tay nắm hiện dùng thao tác kéo ngang để thay đổi góc, chưa phải điều khiển góc theo quỹ đạo con trỏ.
- Resize vùng nhiều lựa chọn chưa hỗ trợ; resize áp dụng cho một đối tượng.
- Align không tự phân bố khoảng cách (Distribute).
- Group là nhóm logic lưu bằng GroupId; chưa có container hiển thị riêng hoặc thao tác khóa/ẩn nhóm.
- Chưa chạy được MSBuild/Inno Setup trong môi trường tạo gói. Phải build x86/x64 trên máy Windows của dự án trước khi phát hành.

## Kiểm thử đề nghị
1. Build Release x86 và x64.
2. Mở file .lspx tạo từ Phase 7.0.
3. Tạo 3 đối tượng, Ctrl+click chọn nhiều, kéo cùng nhau.
4. Group, bỏ chọn, chọn lại một thành viên và xác nhận cả nhóm được chọn; Ungroup.
5. Kiểm tra đủ 6 lệnh Align.
6. Xoay bằng tay nắm và bằng trường Rotation; lưu, đóng, mở lại.
7. Ctrl+wheel zoom; wheel thường cuộn.
8. In thử Zebra ZT510 và TSC TE300; so sánh với bản Phase 7.0.
