# V1450 — Bảo mật đăng nhập và dữ liệu

## Thay đổi
- Bắt buộc đăng nhập bằng mật khẩu và Passkey/WebAuthn; máy chủ xác minh challenge, origin, RP ID, chữ ký và yêu cầu user verification trước khi cấp phiên.
- Mã kích hoạt Passkey dùng một lần, hết hạn 60 phút; Bí thư phải xác nhận đã trực tiếp đối chiếu người nhận.
- Cookie phiên HttpOnly; môi trường production dùng cookie `__Host-` có Secure, SameSite=Strict và không có Domain; bật HSTS. Máy chủ chỉ nhận phiên qua cookie, không nhận bearer token trong JSON body.
- Production giới hạn Origin chính xác; CORS không dùng wildcard; cookie luôn SameSite=Strict và máy chủ gửi HSTS.
- Hết hạn phiên sau 30 phút không hoạt động và tối đa 12 giờ tuyệt đối; polling nền không gia hạn phiên.
- Giữ nguyên quy tắc khóa mật khẩu 5–3–2; bổ sung giới hạn riêng cho xác minh Passkey. Bảo vệ Bí thư cuối cùng khỏi việc tự khóa vĩnh viễn, đồng thời chặn hạ quyền/ngừng hoạt động/xóa tài khoản Bí thư cuối cùng.
- Mã hóa AES-256-GCM kho JSON, tệp đính kèm và bản sao lưu bằng `BALANG_DATA_KEY` giữ ngoài mã nguồn/dữ liệu. Giới hạn số WebAuthn challenge chờ xử lý để bảo vệ bộ nhớ khi bị gửi nhiều yêu cầu.
- PBKDF2-SHA256 600.000 vòng cho mật khẩu thiết lập mới, đổi hoặc đặt lại; tiếp tục đọc thông tin xác thực cũ theo số vòng đã lưu.

## Triển khai
- Xem `README.md` để cấu hình HTTPS, WebAuthn, CORS, cookie, khóa mã hóa, nâng cấp dữ liệu và bootstrap Passkey.
- Sao lưu thư mục `server/data/` trước khi nâng cấp; không thay bằng thư mục `data` trống trong gói mã nguồn.
