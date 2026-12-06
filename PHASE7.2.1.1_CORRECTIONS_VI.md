# Label Studio Pro Universal Edition – Phase 7.2.1.1
## Bản sửa theo kết quả kiểm thử thực tế

### 1. Sửa nhập chữ trên nền đen (Inverse)
- Đối tượng `Inverse` có thể nhập/sửa nội dung trong ô `Content / value`.
- Canvas hiển thị chữ màu trắng trên nền đen.
- Bộ render raster đảo vùng trước, sau đó vẽ chữ trắng để chữ không bị đảo mất tương phản.
- Thuộc tính font, cỡ chữ, đậm/nghiêng/gạch chân, căn lề và xuống dòng được sử dụng cho nội dung Inverse.
- Không thay đổi schema `LabelObject` và không thêm DataMember, nhằm giữ tương thích file tem cũ.

### 2. Mở nhiều tài liệu bằng nhiều cửa sổ
- `New` tạo cửa sổ MainWindow mới với tài liệu trắng, không thay thế tài liệu đang mở.
- `Open` tải tài liệu được chọn vào cửa sổ mới, giữ nguyên các cửa sổ/tài liệu đang làm việc.
- Mỗi cửa sổ có document, đường dẫn Save, Undo và Redo độc lập.
- Đóng một cửa sổ không đóng các cửa sổ khác; ứng dụng kết thúc khi đóng cửa sổ cuối cùng theo cơ chế WPF mặc định.

### 3. Clipboard đối tượng dùng chung giữa cửa sổ
- Đối tượng được Copy lưu vào clipboard dùng chung trong tiến trình ứng dụng.
- Paste ở cửa sổ khác tạo đối tượng mới với ID mới, lệch vị trí 3 mm để dễ nhận biết.
- Clone giữ nội dung, ảnh Base64, font, màu, barcode settings, kích thước, vị trí tương đối, góc xoay và các thuộc tính hiện có.
- Phím tắt Ctrl+C / Ctrl+V tiếp tục hoạt động khi focus không nằm trong TextBox; có thể dùng nút Copy/Paste trên ribbon.

### 4. Kiểm tra đã thực hiện trong môi trường tạo source
- XAML `MainWindow.xaml` và `App.xaml` parse XML thành công.
- Kiểm tra cân bằng dấu ngoặc cơ bản cho hai file C# đã sửa.
- Chưa chạy MSBuild/WPF vì môi trường tạo source không có MSBuild Windows/.NET Framework 4.8 targeting pack.

### 5. Kiểm thử bắt buộc trên Windows
1. Chọn Insert > Inverse B/W; chọn đối tượng; nhập chữ trong `Content / value`; Apply; xác nhận chữ trắng trên nền đen.
2. Xuất PNG và in preview; xác nhận chữ vẫn trắng/nổi bật trên vùng đen.
3. Mở một file tem đang thiết kế; nhấn File > New; xác nhận cửa sổ mới xuất hiện và cửa sổ cũ còn nguyên.
4. Ở cửa sổ A, chọn một đối tượng Text/Barcode/Image/Inverse và Copy; chuyển sang cửa sổ B và Paste.
5. Xác nhận nội dung/ảnh/định dạng được giữ, đối tượng mới di chuyển độc lập và Save mỗi cửa sổ ra file riêng.
6. Mở thêm file bằng Open; xác nhận nó xuất hiện ở cửa sổ thứ ba mà không thay đổi hai cửa sổ trước.

**Trạng thái:** Source patch đã được áp dụng; cần build và kiểm thử trên Windows trước khi nghiệm thu.
