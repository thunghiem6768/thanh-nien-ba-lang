# Nâng cấp V1455

1. Sao lưu thư mục dữ liệu đang vận hành (`server/data/`) và giữ riêng khóa `BALANG_DATA_KEY`, cấu hình Passkey/HTTPS và các biến môi trường.
2. Giải nén gói V1455 vào thư mục triển khai mới hoặc thay mã nguồn theo quy trình hiện có. Không xóa hoặc thay thế `server/data/`.
3. Giữ cấu hình tên miền `WEBAUTHN_RP_ID`, `WEBAUTHN_ORIGIN`, `BALANG_ALLOWED_ORIGIN` và khóa mã hóa như phiên bản hiện tại.
4. Trong thư mục dự án chạy `npm install`, rồi `npm run check`, sau đó khởi động lại dịch vụ theo quy trình hosting.
5. Đăng nhập bằng tài khoản Bí thư, vào Tùy chỉnh nhận diện website, chọn Logo Chi đoàn và nhập Tên hiển thị. Lưu xong đăng xuất rồi mở lại màn hình đăng nhập để xác nhận logo + tên.
6. Vào Sao lưu & phục hồi để bật Chế độ dữ liệu thử nghiệm trước khi tạo dữ liệu giả. Khi dọn, xem bảng đếm và nhập đúng cụm xác nhận.

## Bảo toàn dữ liệu
- Gói ZIP không chứa `server/data/`, dữ liệu thực hoặc khóa bí mật.
- Không xóa các tệp môi trường hiện có. Không tạo kho dữ liệu mới trên thư mục cũ khi không thể giải mã dữ liệu.
- Dọn dữ liệu thử nghiệm chỉ xóa các bản ghi có dấu thử nghiệm và dữ liệu dẫn xuất liên kết; tài khoản, Passkey, cấu hình, sao lưu và nhật ký kiểm toán được giữ nguyên.
