# V1458 – Hoàn thiện nút quản lý Passkey trên máy tính và điện thoại

## Giao diện quản lý tài khoản
- Thay nút cũ **Đặt lại MK** (hàm demo chỉ cập nhật dữ liệu giao diện) bằng hai nút chuyên biệt **Cấp mã Passkey** và **Đặt lại Passkey**.
- Áp dụng cho cả bảng máy tính và thẻ tài khoản trên điện thoại; dùng nút cũ làm điểm neo để tránh phụ thuộc cấu trúc DOM của từng bố cục.
- Giữ nguyên thao tác đổi/đặt mật khẩu đăng nhập; phân biệt rõ mật khẩu đăng nhập với Passkey.
- Với tài khoản Bí thư đang đăng nhập, vẫn có thể cấp mã để thêm thiết bị; giao diện không cho tự thu hồi Passkey của chính tài khoản đó. Máy chủ tiếp tục kiểm tra vai trò và chặn tự thu hồi.
- Thêm hướng dẫn ngắn để Bí thư phân biệt hai thao tác Passkey.

## Bảo mật và dữ liệu
- Giữ nguyên API `passkeyEnrollIssue`, xác minh WebAuthn, nhật ký kiểm toán và thời hạn mã kích hoạt một lần 60 phút.
- **Cấp mã Passkey** không thu hồi Passkey hiện có. **Đặt lại Passkey** thu hồi Passkey cũ, mã đăng ký cũ và các phiên đăng nhập của tài khoản đích, sau đó cấp mã mới.
- Không thay đổi ID tài khoản, hồ sơ đoàn viên, chức vụ, phân quyền hoặc dữ liệu nghiệp vụ.
- Cập nhật tên cache Service Worker sang V1458 để tránh tiếp tục dùng cache giao diện cũ.
