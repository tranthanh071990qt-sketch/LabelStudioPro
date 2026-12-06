# Phase 7.2.3 – Image Crop & Transform

- Bổ sung cắt ảnh theo bốn cạnh bằng tỷ lệ phần trăm.
- Bổ sung lật ảnh ngang và lật ảnh dọc.
- Kiểm tra dữ liệu crop: mỗi cạnh 0–99%, tổng hai cạnh đối diện phải nhỏ hơn 100%.
- Giữ ảnh gốc Base64 trong tài liệu; chỉ biến đổi raster đầu ra.
- Dùng chung đường xử lý ảnh cho canvas preview, DPI preview, export và render in.
- Lưu thuộc tính crop/flip trong tài liệu và bảo toàn khi copy/paste liên cửa sổ.
- Bổ sung bản dịch tiếng Việt, Anh, Hoa phồn thể, Hoa giản thể, Nhật và Hàn.
- Nâng AssemblyVersion/FileVersion và Inno Setup AppVersion lên 0.7.3.

Chưa thay thế kiểm thử build Windows x86/x64 và in thật.
