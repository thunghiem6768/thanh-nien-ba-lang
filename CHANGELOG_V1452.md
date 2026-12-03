# V1452 – Sửa menu điện thoại và giao diện bài thi

## Sửa lỗi gốc
- V1451 đã chèn nhầm CSS vào template `exportDoc()`, không phải stylesheet của trang. V1452 loại bỏ đoạn chèn nhầm và đặt CSS trong phần cuối HTML chính.
- Luồng bài thi đang dùng `v128TakeExam` phiên bản sau, tạo radio/checkbox bằng `inputHtml()` theo HTML cũ. V1452 chuẩn hóa trực tiếp modal được mở thực tế, không lệ thuộc biểu thức chính quy của phiên bản trước.

## Điều hướng điện thoại
- Xóa nút menu không dùng được ở topbar (`#v1448MenuToggle`).
- Tạo một nút cố định duy nhất `#v1452MenuToggle`, mở/đóng đúng sidebar V1448 và backdrop riêng.
- Giữ hỗ trợ đóng menu bằng chạm nền, chọn mục con và phím Escape.
- Căn trái các mục con đồng nhất trên mọi nhóm menu.

## Bài thi
- Chuẩn hóa các đáp án radio/checkbox thành thẻ lựa chọn: nút chọn ở cột trái, nội dung ở cột phải.
- Văn bản dài tự xuống dòng, không kéo giãn nút radio thành toàn bộ chiều rộng.
- Giữ nguyên `name`, `value`, `FormData`, công thức chấm điểm và dữ liệu câu hỏi.
- Có trạng thái đã chọn rõ ràng và vùng chạm lớn hơn trên điện thoại.

## Bảo toàn
- Kế thừa nguyên mã nguồn, server, quyền hạn và dữ liệu cấu hình từ V1451; không đưa dữ liệu đang vận hành hoặc khóa bí mật vào gói.
- Cache Service Worker đổi sang `balang-v1452-ui` để loại bản cache V1451.
