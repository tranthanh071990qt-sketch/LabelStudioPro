# Label Studio Pro Universal Edition – Phase 7.2.3

## Mục tiêu
Cung cấp công cụ cắt và lật ảnh, bảo toàn ảnh gốc và dùng thống nhất trong preview/export/print.

## Cách sử dụng
1. Chọn đối tượng ảnh.
2. Trong Properties > Image Crop (%), nhập tỷ lệ cắt ở Left/Top/Right/Bottom.
3. Bật Flip horizontal hoặc Flip vertical nếu cần.
4. Nhấn Apply properties.
5. Mở DPI Preview hoặc Export PNG để kiểm tra raster.

Mỗi lề nhận giá trị 0–99%. Tổng Left+Right và Top+Bottom phải nhỏ hơn 100%. Ảnh gốc được giữ nguyên trong file label.

## Kiểm thử bắt buộc
- Crop từng cạnh riêng biệt và kết hợp nhiều cạnh.
- Kiểm tra trường hợp tổng lề đối diện bằng hoặc vượt 100% phải bị từ chối.
- Flip ngang, flip dọc, kết hợp cả hai.
- Lưu/đóng/mở lại file và kiểm tra crop/flip còn nguyên.
- Copy ảnh giữa hai cửa sổ, Paste, kiểm tra thuộc tính.
- So sánh canvas, DPI Preview, Export PNG và bản in thực tế.
- Build Setup x86/x64 và cài thử trên Windows.
