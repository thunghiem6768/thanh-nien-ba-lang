# Kiểm tra V1455

## Kết quả kiểm tra
1. Cấu trúc hộp thoại nhận diện không còn trường ảnh lá cây.
2. Logo/tên hiển thị được xây trong header màn hình đăng nhập từ cấu hình đã lưu.
3. API công khai `publicBrand` chỉ trả `brandName` và `logoData`.
4. `testDataPreview` và `purgeTestData` chỉ dành cho Bí thư.
5. Purge yêu cầu cụm xác nhận đúng, tạo backup trước xóa, giữ accounts/audit/auditLog/backups và settings docs.
6. Dọn các bản ghi đánh dấu thử nghiệm và dữ liệu dẫn xuất (session/attendance/notification) trong phạm vi liên kết.
7. Tệp lưu ngoài chỉ xóa khi không còn tham chiếu trong store sau khi dọn.
8. Các script inline và Node.js server vượt kiểm tra cú pháp; ZIP vượt `unzip -t`.

## Cách sử dụng
- Trước khi nhập dữ liệu thử: vào Sao lưu & phục hồi → bật Chế độ dữ liệu thử nghiệm.
- Sau khi thử xong: chọn Kiểm tra / dọn dữ liệu thử nghiệm → xem bảng đếm → nhập `XOA DU LIEU THU NGHIEM`.
- Chế độ chỉ dọn bản ghi được gắn cờ hoặc dữ liệu demo cũ có nhận diện. Dữ liệu đã nhập trước khi bật chế độ mà không có cờ/ID demo sẽ không tự động bị xóa vì không thể phân biệt an toàn với dữ liệu thật.
- Accounts (kể cả tài khoản thử), nhật ký kiểm toán, sao lưu và settings được giữ lại có chủ đích. Tài khoản thử phải xóa riêng trong Tài khoản & phân quyền. Chế độ đánh dấu theo từng thiết bị/trình duyệt.

## Đã thực hiện trong lần đóng gói
- `node --check server/server.js`: đạt.
- 112 phần tử script inline thực tế: đạt kiểm tra cú pháp bằng HTML parser.
- Tích hợp API trên kho dữ liệu tạm: endpoint logo offload, xem trước dọn, xóa dữ liệu có liên kết, backup, giữ tài khoản và dữ liệu thật: đạt.
- Mô phỏng chế độ thử nghiệm cục bộ: đánh dấu hàng mới, xem trước, gọi backup JSON, xóa dữ liệu thử, giữ dữ liệu thật: đạt.
- Kiểm tra ZIP bằng `unzip -t`: thực hiện trước khi phát hành.
