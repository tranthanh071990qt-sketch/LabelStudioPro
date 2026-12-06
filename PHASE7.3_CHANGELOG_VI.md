# Label Studio Pro Universal Edition – Phase 7.3

## Barcode Symbology & GS1 Workflow Expansion

- Giữ nguyên 13 định dạng ZXing hiện có: Code 128/39/93, EAN-8/13, UPC-A/E, ITF, Codabar, QR Code, Data Matrix, PDF417 và Aztec.
- Bổ sung GS1 AI phổ biến cho logistics, truy xuất lô, sản xuất, thủy sản, định danh đơn vị logistic và thanh toán.
- Hỗ trợ họ AI đo lường 310n/320n, giá 392n/393n với kiểm tra độ dài và ký tự số.
- Bổ sung GS1 Wizard để nhập chuỗi AI có ngoặc, kiểm tra và xem danh sách AI trước khi áp dụng.
- Giữ cơ chế FNC1: Code 128 dùng ký hiệu FNC1 của ZXing; Data Matrix dùng ASCII GS (29).
- Renderer tiếp tục chỉ cho phép GS1-128 (CODE_128) và GS1 DataMatrix (DATA_MATRIX) trong GS1 mode.

## Giới hạn và lưu ý

- Danh mục AI là tập con thực dụng cho sản xuất/logistics, không thay thế GS1 General Specifications. Kiểm tra cấu hình AI/định dạng bắt buộc theo đối tác GS1 trước khi phát hành nhãn.
- Không tuyên bố hỗ trợ GS1 DataBar, Composite, MaxiCode hoặc mọi AI GS1; ZXing.Net 0.16.11 hiện là encoder đang dùng.
- Bắt buộc kiểm thử đọc mã bằng máy quét thực tế, xác nhận FNC1, check digit, quiet zone, kích thước X-dimension và bản in trên từng DPI trước nghiệm thu.

- Nâng AssemblyVersion/FileVersion và Inno Setup AppVersion lên 0.7.4.
- Thêm static validator Phase 7.3 vào pipeline build x86/x64.
