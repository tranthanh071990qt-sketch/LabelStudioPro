# Label Studio Pro Universal Edition – Phase 7.0.2

## Phạm vi
Tiếp nối Phase 7.0.1 đã được người dùng xác nhận build, cài đặt và in thành công. Bản này tập trung vào thao tác chỉnh sửa đối tượng nâng cao, quản lý thứ tự/lớp và căn chỉnh chính xác.

## Thay đổi
- Rotate handle chuyển sang tính góc theo vị trí con trỏ quanh tâm đối tượng; giữ Shift để bắt góc 15°.
- Resize vùng chọn nhiều đối tượng theo khung bao chung; tỷ lệ vị trí/kích thước được áp dụng đồng bộ.
- Distribute Horizontal / Vertical: phân bố đều khoảng cách giữa ít nhất 3 đối tượng, giữ nguyên hai đầu.
- Bring to Front / Send to Back thay đổi thứ tự lớp trong Canvas và thứ tự render.
- Lock / Unlock: khóa đối tượng khỏi thao tác chọn/kéo trực tiếp trên Canvas; vẫn quản lý được từ Object Explorer.
- Show / Hide: ẩn/hiện đối tượng trên Canvas và trong bản render/in; đối tượng ẩn vẫn còn trong tài liệu và Object Explorer để có thể bật lại.
- Format Painter: sao chép kiểu chữ/căn lề/màu nền/viền/độ dày nét từ một đối tượng và áp dụng cho các đối tượng đã chọn.
- Snap to Grid: bắt vị trí theo lưới 1 mm khi kéo.
- Snap to Objects: bắt cạnh/trục gần nhau khi kéo đối tượng.
- Bổ sung IsLocked và IsHidden vào LabelObject dưới dạng DataMember tùy chọn; file .lspx cũ vẫn có giá trị mặc định false.

## Lưu ý kỹ thuật
- Resize nhóm sử dụng khung bao trục X/Y; với đối tượng đã xoay, thao tác resize theo khung bao có thể không tương đương biến đổi vector theo hệ tọa độ cục bộ. Cần nghiệm thu bằng các mẫu tem có đối tượng xoay.
- Rotate handle áp dụng cho một đối tượng tại một thời điểm; xoay nhóm nhiều đối tượng quanh tâm nhóm chưa triển khai.
- Snap to Objects hiện bắt theo cạnh trái/phải và trên/dưới, dung sai 1.2 mm; chưa có đường guide thông minh hiển thị trực quan.
- Format Painter sao chép các thuộc tính định dạng chung; không sao chép dữ liệu barcode, nội dung text, ảnh, tọa độ, kích thước hoặc góc xoay.
- Lock là khóa thao tác trực tiếp trên Canvas; quản trị đối tượng vẫn có thể chọn trong Object Explorer và mở khóa.
- Hidden không xóa dữ liệu. Hidden objects được bỏ qua trong raster render/print.

## Kiểm thử bắt buộc trên Windows
1. Build Release x86 và x64; tạo hai bộ Setup.
2. Mở file .lspx cũ và lưu lại; xác nhận không mất dữ liệu.
3. Chọn 3 đối tượng và resize bằng từng tay nắm; xác nhận tương quan vị trí/kích thước.
4. Rotate handle theo quỹ đạo con trỏ; giữ Shift để snap 15°; lưu/mở lại.
5. Distribute H/V với 3 hoặc nhiều đối tượng; xác nhận khoảng cách đều.
6. Bring Front / Send Back; xác nhận thứ tự chồng lấp và thứ tự in.
7. Lock đối tượng; thử kéo trên Canvas; mở khóa từ Object Explorer.
8. Hide đối tượng; xác nhận không xuất hiện trong preview/in; Show lại.
9. Copy Format và Apply Format cho Text/Shape; xác nhận nội dung không đổi.
10. Kiểm tra Snap Grid và Snap Objects; thử tắt/bật từng chế độ.
11. In đối chiếu Zebra ZT510 USB và TSC TE300 USB với file mẫu Phase 7.0.1.

## Trạng thái xác minh
Mã nguồn được cập nhật và kiểm tra cấu trúc tĩnh trong môi trường đóng gói. Chưa chạy MSBuild/Inno Setup Windows tại đây. Chỉ xác nhận hoàn tất sau khi người dùng build và kiểm thử trên Windows.
