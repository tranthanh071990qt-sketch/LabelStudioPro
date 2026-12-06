# Phase 7.3 – Barcode Symbology & GS1 Workflow Expansion

## Định dạng mã vạch
Giữ 13 encoder đã có trong ZXing.Net 0.16.11: CODE_128, CODE_39, CODE_93, EAN_8, EAN_13, UPC_A, UPC_E, ITF, CODABAR, QR_CODE, DATA_MATRIX, PDF_417, AZTEC. Không đưa các chuẩn chỉ đọc hoặc encoder chưa xác minh vào danh sách phát hành.

## GS1 Workflow
- Mở Properties của đối tượng Barcode và nhấn GS1 Wizard.
- Nhập chuỗi AI theo dạng (01)...(17)...(10)...
- Chọn Validate để xem AI, giá trị và kiểu độ dài.
- Chọn Use GS1 Data để áp dụng.
- GS1 mode chỉ chấp nhận CODE_128 (GS1-128) và DATA_MATRIX (GS1 DataMatrix).
- FNC1 được tự động mã hóa trong payload theo quy tắc encoder hiện tại.

## Nhóm AI bổ sung
Bổ sung AI cho mã logistic/đơn vị thương mại, lô và serial, ngày, thông tin quốc gia, thủy sản/sản xuất, số lượng, giá, định danh sản phẩm/đơn vị logistic, IBAN/thanh toán và URL; gồm các họ 310n/320n, 392n/393n.

## Kiểm thử bắt buộc
1. Build x86 và x64.
2. Thử từng định dạng trong danh mục 13 loại; quét lại bằng scanner hoặc decoder độc lập.
3. Thử GS1-128: (01)09506000134352(17)271231(10)LOT-A12.
4. Thử GS1 DataMatrix với cùng dữ liệu.
5. Thử AI biến độ dài theo sau bởi AI khác để xác nhận FNC1 separator.
6. Thử check digit sai, độ dài sai, AI không hỗ trợ, ký tự không hợp lệ.
7. Thử chọn QR_CODE rồi bật GS1; ứng dụng phải từ chối và hướng dẫn chọn CODE_128 hoặc DATA_MATRIX.
8. In thật và quét bằng thiết bị đọc mã tại nhà máy; xác nhận quiet zone, X-dimension, chiều cao mã, độ tương phản.

Lưu ý: AI catalog là tập con có chủ đích, không phải toàn bộ GS1 General Specifications. Không tuyên bố hỗ trợ GS1 DataBar/Composite/MaxiCode trong build này.
