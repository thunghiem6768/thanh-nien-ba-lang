# V1456 – Ảnh nền đăng nhập riêng cho điện thoại

## Thay đổi
- Bổ sung `assets/balang-login-background-mobile.png` từ ảnh nền dọc do người dùng cung cấp.
- Màn hình đăng nhập tự chọn ảnh nền dọc trên điện thoại và giữ nguyên `assets/balang-login-background.jpg` trên máy tính.
- Khi xoay màn hình hoặc thay đổi kích thước cửa sổ, ảnh nền được chọn lại theo thiết bị.
- Service Worker thêm ảnh nền điện thoại vào danh sách cache ngoại tuyến và đổi cache key sang `balang-v1456-ui`.

## Bảo toàn
- Không thay đổi luồng mật khẩu + Passkey/WebAuthn, dữ liệu, tài khoản, phân quyền hoặc nghiệp vụ.
- Không thay đổi ảnh nền máy tính, ảnh bảo trì hoặc ảnh chặn truy cập.
