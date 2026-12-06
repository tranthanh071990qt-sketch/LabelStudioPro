# Phase 7.3.2 – Barcode & Toolbox Refinement

## Thay đổi
- Bổ sung Toolbox 2 cột theo bố cục tham khảo: Text, Rich text, Barcode, QR Code, Image, Table; Rectangle, Rounded, Ellipse, Triangle, Diamond, Pentagon, Hexagon, Star, Arrow, Line.
- Bổ sung chọn Barcode Symbology ngay trong Toolbox trước khi chèn đối tượng.
- Thay đổi Symbology ở Properties được áp dụng ngay vào đối tượng đang chọn; không còn phụ thuộc riêng vào nút Apply để đổi loại mã.
- Renderer canvas và raster in dùng BarcodeFormat được lưu trong LabelObject; không tự thay thế định dạng được chọn bằng Code 128.
- Bổ sung hình học vector cho Triangle, Diamond, Pentagon, Hexagon, Star và Arrow trên canvas và raster.
- Bổ sung Rich Text (văn bản nhiều dòng) và Table cơ bản dạng 2 cột × 3 hàng, các ô là text có thể chỉnh sửa và các đường kẻ là đối tượng riêng.
- Version ứng dụng: 0.7.4.2; không hiển thị tên Phase trên giao diện.

## Barcode được mã hóa
ZXing.Net 0.16.11 được gọi với BarcodeFormat lấy trực tiếp từ catalog: CODE_128, CODE_39, CODE_93, EAN_8, EAN_13, UPC_A, UPC_E, ITF, CODABAR, QR_CODE, DATA_MATRIX, PDF_417, AZTEC.

GS1 hiện chỉ được bật cho GS1-128 và GS1 DataMatrix. GS1 DataBar và MSI Plessey chưa được khai báo là hỗ trợ vì chưa có encoder tương ứng trong catalog hiện tại; không được fallback sang Code 128.

## Kiểm thử cần chạy trên Windows
- Build x86/x64.
- Tạo từng symbology với payload hợp lệ; xác nhận preview khác nhau đúng loại.
- Scan bằng đầu đọc 1D/2D hoặc ứng dụng đọc mã; đối chiếu dữ liệu trả về.
- Xác nhận EAN/UPC check digit, ITF chẵn chữ số, Codabar start/stop, GS1 FNC1.
- In raster bằng Zebra ZT510 và TSC TE300; scan bản in thực tế.
- Kiểm tra toolbox, Table, Rich Text, sáu hình polygon, lưu/mở và Copy/Paste.

## Giới hạn xác minh
Source được kiểm tra cấu trúc và tĩnh trong môi trường này. Chưa thực hiện build Windows hoặc kiểm thử quét vật lý.
