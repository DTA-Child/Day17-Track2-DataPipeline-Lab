# Bonus Challenge — Day 17: Từ PDF lộn xộn đến dữ liệu có cấu trúc

## Bài toán và ràng buộc thực tế

Chúng tôi vận hành một kho thiết bị mạng tại Việt Nam. Mỗi quý, hơn 40 nhà cung cấp gửi lại báo giá và hợp đồng dưới dạng PDF — tổng cộng hơn 10.000 tệp. Mục tiêu là tự động trích xuất SKU, thông số kỹ thuật, số lượng và đơn giá để nạp vào cơ sở dữ liệu tồn kho.

Bốn ràng buộc định hình thiết kế:

1. **Thời gian ra thị trường**: cần chạy được trong vài tuần, không phải vài tháng.
2. **Mức nhiễu cao**: mỗi nhà cung cấp có bố cục bảng riêng, có file kỹ thuật số, có file ảnh quét, dấu tiếng Việt, thuật ngữ riêng.
3. **Chất lượng cấp kho**: sai SKU = sai tồn kho = mất tiền thật. Cần đường dẫn cách ly + đánh giá thủ công.
4. **Khung chi phí**: Vision API chiếm ~80% chi phí, nên cache idempotent là bắt buộc.

## Năm câu hỏi mở và quyết định

### Q1. Nguồn & hình thức: OCR truyền thống hay Vision LLM?

**Quyết định**: Dùng Vision LLM (GPT-4o / Document AI) để chuyển PDF thành Markdown.

**Đánh đổi**: OCR truyền thống như Tesseract + pdfminer + regex rẻ và nhanh, nhưng phá hỏng cấu trúc bảng, xáo trộn cột SKU và giá, và thất bại trên ảnh quét chất lượng thấp. Vision LLM đắt hơn (~$0.01–0.03/trang) và chậm hơn, nhưng bảo toàn bảng Markdown, đọc được ảnh quét, xử lý tốt tiếng Việt. **Tại sao X hơn Y**: vì đầu ra cấp kho hàng không chấp nhận lỗi cấu trúc; rác đầu vào → rác đầu ra, chi phí sửa sau cao hơn nhiều so với chi phí OCR.

### Q2. Hợp đồng & chất lượng: JSON trực tiếp hay Markdown trung gian?

**Quyết định**: Dùng Markdown làm tầng trung gian giữa PDF và JSON.

**Đánh đổi**: PDF → JSON trực tiếp ít giai đoạn hơn, nhưng khó debug và khó cache. Markdown là điểm kiểm tra đọc được bởi con người, cho phép cache theo hash (trích xuất lại JSON từ MD miễn phí khi schema thay đổi), và tái sử dụng cho RAG. **Tại sao X hơn Y**: vì schema SKU sẽ tiến hóa; có tầng MD trung gian giúp đổ dữ liệu (backfill) mà không phải trả lại phí Vision API.

### Q3. Chi phí & vận hành: cache như thế nào?

**Quyết định**: Cache OCR theo `sha256(pdf_bytes)`.

**Đánh đổi**: tốn thêm lưu trữ (~5% tổng chi phí), nhưng mỗi lần chạy lại hoặc thay đổi schema đều miễn phí ở bước OCR. Không cache thì mỗi lần chỉnh schema phải OCR lại 10.000 tệp → hóa đơn tăng gấp nhiều lần. **Tại sao X hơn Y**: vì 80% chi phí nằm ở Vision API; cache chuyển nút thắt từ tiền sang tốc độ phát triển.

### Q4. Bối cảnh Việt Nam: chuẩn hóa thuật ngữ như thế nào?

**Quyết định**: Kết hợp từ điển bí danh do bộ phận mua sắm duy trì + LLM khớp mờ + cách ly khi độ tin cậy thấp.

**Đánh đổi**: cần duy trì từ điển YAML, nhưng ngăn được một linh kiện bị nhập dưới 5 tên khác nhau ("Cáp quang singlemode 4 core", "Cap quang 4FO SM", v.v.) đầu độc cơ sở dữ liệu. **Tại sao X hơn Y**: vì tiếng Việt có dấu, viết tắt, và thuật ngữ nhà cung cấp không thống nhất; chỉ dựa vào LLM thì mơ hồ, chỉ dựa vào regex thì không đủ.

### Q5. Ngữ nghĩa thất bại: tự chạy agent cục bộ hay thuê API?

**Quyết định**: Thuê Vision LLM qua API.

**Phương án bị bác bỏ**: Tự huấn luyện và chạy agent OCR + trích xuất cục bộ (LayoutLMv3 / Donut / Surya fine-tuned trên dữ liệu riêng).

**Lý do bác bỏ**:
1. Cần nhiều tháng gán nhãn trước khi có sản phẩm khả dụng.
2. Chất lượng trần thấp hơn trên tiếng Việt và bảng phức tạp, trong khi yêu cầu ≥99%.
3. GPU thuê cố định 24/7, dù tuần này không có PDF.

**Mở lại quyết định khi**: chi phí API > ½ lương một kỹ sư FTE, hoặc nhà cung cấp ổn định đủ để fine-tune trong phạm vi giới hạn.

## Kiến trúc

```
┌─────────────────┐     sha256     ┌─────────────────────┐
│  PDF Bronze     │ ─────────────▶ │  Vision LLM OCR     │
│  (S3, encrypted)│                │  → Markdown         │
└─────────────────┘                └──────────┬──────────┘
                                              │ hash-cache
                                              ▼
                                     ┌─────────────────────┐
                                     │  LLM Extract        │
                                     │  → JSON (Pydantic)  │
                                     └──────────┬──────────┘
                                                ▼
                                     ┌─────────────────────┐
                                     │  Pandera Gate       │
                                     │  clean / quarantine │
                                     └──────────┬──────────┘
                                                ▼
                                     ┌─────────────────────┐
                                     │  Gold               │
                                     │  postgres.inventory │
                                     │  duckdb.price_hist  │
                                     └─────────────────────┘
```

Pipeline chạy theo lô hàng đêm. Bronze lưu PDF gốc bất biến, mã hóa theo PDPL. Silver gồm ba giai đoạn idempotent: OCR → trích xuất JSON → kiểm duyệt. Gold gồm cơ sở dữ liệu tồn kho và bảng lịch sử giá. Tỷ lệ cách ly > 5% sẽ gửi cảnh báo.

## Nhận thức về bối cảnh Việt Nam

Ngoài từ điển bí danh, chúng tôi tuân thủ PDPL (Luật 91/2025): PDF gốc được mã hóa khi lưu trữ, thông tin cá nhân của nhà cung cấp được loại bỏ trước khi vào cơ sở dữ liệu phân tích. Điều này khác biệt so với bài blog tiếng Anh, nơi thường bỏ qua yếu tố pháp lý địa phương.

## Tổng kết đánh đổi

| Câu hỏi | Chọn | Từ bỏ | Tại sao X hơn Y |
|---|---|---|---|
| Engine OCR | Vision LLM → MD | Tesseract/regex | Bảo toàn cấu trúc bảng |
| Tầng trung gian | Markdown | PDF → JSON trực tiếp | Debug, cache, tái sử dụng |
| Chi phí | Hash-cache | Không cache | OCR lại là nút thắt chi phí |
| Chuẩn hóa VN | Alias dict + fuzzy | Chỉ regex / chỉ LLM | Ngăn trùng lặp SKU |
| Nhánh bị bác bỏ | API | Agent cục bộ | Nhanh hơn, chất lượng cao hơn |

Kết luận: bài toán thực sự không phải là chọn công nghệ hay nhất, mà là chọn công nghệ phù hợp nhất dưới ràng buộc thời gian, chi phí, chất lượng và bối cảnh pháp lý Việt Nam.
