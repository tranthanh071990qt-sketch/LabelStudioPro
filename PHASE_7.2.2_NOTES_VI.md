# Label Studio Pro Universal Edition – Phase 7.2.2

## Thermal Image Processing – Xử lý ảnh cho máy in tem nhiệt

### Chức năng triển khai
- Brightness: điều chỉnh độ sáng từ -100 đến +100, mặc định 0.
- Contrast: điều chỉnh độ tương phản từ -100 đến +100, mặc định 0.
- Threshold: ngưỡng đen/trắng từ 0 đến 255, mặc định 160.
- Floyd–Steinberg error diffusion.
- Atkinson error diffusion.
- Ordered 4×4 dithering.
- Monochrome: chuyển đen/trắng theo ngưỡng đã chọn.
- Threshold và None: chuyển đen/trắng không khuếch tán lỗi, sử dụng ngưỡng cấu hình.
- Nút DPI Preview dựng toàn bộ tem bằng renderer ở đúng DPI của printer profile đang chọn. Trong Properties, khi chọn ảnh sẽ hiển thị thêm kích thước raster pixel dự kiến theo kích thước đối tượng và DPI.
- Lưu brightness/contrast vào tài liệu; giữ nguyên thiết lập khi copy/paste đối tượng giữa các cửa sổ.

### Tương thích
- Tài liệu cũ không có hai thuộc tính brightness/contrast sẽ dùng mặc định 0. Tài liệu cũ chưa lưu cờ cấu hình threshold sẽ giữ ngưỡng tương thích 160; tài liệu mới có thể đặt threshold đúng bằng 0.
- Dữ liệu ảnh gốc và thiết lập dithering/threshold cũ được giữ lại.
- Canvas thiết kế vẫn dùng 96 DIP để hiển thị trên Windows; nút DPI Preview và ảnh xuất/in được raster hóa theo DPI của printer profile. Thông tin DPI trong Properties là DPI đầu ra và kích thước pixel dự kiến.
- Giữ lại các chức năng nhiều cửa sổ, Copy/Paste liên cửa sổ, Inverse B/W và import ảnh từ Phase 7.2.1.1.

### Kiểm thử bắt buộc trên Windows
Source hiện được kiểm tra tĩnh; chưa có xác nhận build Windows. Cần build x86/x64, cài đặt, sau đó thử đủ các chế độ với ảnh grayscale, xuất PNG và in một tem duy nhất trên máy in nhiệt ở DPI đã chọn.
