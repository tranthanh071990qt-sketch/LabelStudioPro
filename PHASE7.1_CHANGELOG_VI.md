# Label Studio Pro Universal Edition – Phase 7.1

## Graphics & Text Engine

### Nội dung triển khai
- Mở rộng `LabelObject` theo hướng tương thích ngược với `.lspx` cũ: màu chữ, màu nền chữ, bật/tắt nền chữ, Paragraph (nullable để giữ mặc định wrap của tài liệu cũ), AutoFit, chế độ dithering ảnh và ngưỡng ảnh.
- Text renderer: màu chữ, nền chữ tùy chọn (đen/trắng hoặc màu HEX khác), Paragraph/wrap, No-wrap, AutoFit theo hướng tự thu nhỏ cỡ chữ để vừa khung, font Windows cài đặt và fallback Segoe UI.
- Canvas preview cập nhật màu chữ/nền, paragraph, auto-fit gần đúng và ảnh raster đơn sắc theo cấu hình.
- Shapes: Rectangle, Ellipse, Line có thể chỉnh Fill, Stroke và Stroke width (mm) trên panel thuộc tính.
- Inverse: vùng hình chữ nhật đảo đen/trắng theo vùng pixel bên dưới; hỗ trợ góc xoay bằng phép biến đổi vùng pixel.
- Image processing: Threshold, Floyd–Steinberg, Atkinson, Ordered dithering và None/threshold cơ bản; xử lý ở kích thước raster đích để tránh tạo bitmap trung gian lớn theo độ phân giải ảnh nguồn.
- Bổ sung nhãn giao diện cho 6 ngôn ngữ hiện có.
- Thêm `Validate-Phase71-Static.ps1` và gọi kiểm tra tĩnh trước khi Build x86/x64.
- Giữ nguyên Barcode renderer, ZPL `^GFA`, TSPL `BITMAP`, transport, batch print và các tích hợp hiện hữu.

### Giới hạn / điều cần nghiệm thu
- AutoFit hiện tự giảm cỡ chữ đến khi vừa khung, không tự phóng to chữ nhỏ.
- Font được raster hóa bằng font Windows; chưa phát lệnh native font trực tiếp cho firmware máy in.
- Inverse là thao tác đảo pixel trong vùng hình chữ nhật đã xoay, được áp dụng như lớp overlay sau các đối tượng thường; cần nghiệm thu thứ tự lớp khi có nhiều vùng Inverse chồng lấp.
- Dithering là ảnh đơn sắc cho máy in nhiệt; độ đậm và chi tiết cuối cùng còn phụ thuộc DPI, tốc độ, darkness và đầu in.
- Chưa có MSBuild/Inno Setup trong môi trường đóng gói hiện tại. Người dùng cần build Release x86/x64 trên Windows và kiểm thử in thực tế.

## Kiểm thử bắt buộc
1. Mở file `.lspx` tạo từ Phase 7.0.2; xác nhận nội dung và vị trí không đổi.
2. Text đen nền trắng; text trắng nền đen; đổi màu HEX.
3. Văn bản nhiều dòng, xuống dòng, wrap và no-wrap.
4. AutoFit với nội dung dài; xác nhận chữ thu nhỏ nhưng không tràn khung.
5. Font Segoe UI, Arial và font Unicode đang cài trên Windows; kiểm tra tiếng Việt và ký tự CJK nếu có font phù hợp.
6. Rectangle, Ellipse, Line; đổi màu Fill/Stroke và Stroke width.
7. Inverse trên vùng có chữ, hình và barcode; thử xoay 0/90/180 độ.
8. Cùng một ảnh thử Threshold, Floyd–Steinberg, Atkinson, Ordered; so sánh PNG preview và bản in.
9. Build Release x86/x64; cài Setup; in Zebra ZT510 và TSC TE300.
10. So sánh barcode, QR, nội dung batch print và lệnh ZPL/TSPL với bản 7.0.2.
