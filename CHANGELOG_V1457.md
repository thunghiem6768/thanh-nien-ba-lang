# V1457 – Bổ sung mục cấp mã và đặt lại Passkey

## Thay đổi giao diện
- Bổ sung hai thao tác trong **Tài khoản & phân quyền** dành riêng cho Bí thư: **Cấp mã Passkey** và **Đặt lại Passkey**.
- Hiển thị nhất quán trên bảng tài khoản máy tính và thẻ tài khoản điện thoại.
- Có hướng dẫn phân biệt cấp mã lần đầu/thêm thiết bị với đặt lại khi mất thiết bị.
- Tài khoản Bí thư đang đăng nhập không có nút tự thu hồi Passkey; thao tác tự khôi phục tài khoản Bí thư tiếp tục thực hiện tại máy chủ.
- Mã kích hoạt hiển thị trong cửa sổ riêng, có nút sao chép, thời hạn và cảnh báo chỉ dùng một lần.

## Thay đổi máy chủ
- Đặt lại Passkey sẽ thu hồi toàn bộ Passkey cũ, mọi phiên đăng nhập của tài khoản đích, các mã kích hoạt cũ còn hạn và challenge đăng ký phụ thuộc các mã đó.
- Xóa trạng thái khóa do xác minh Passkey sai sau khi Bí thư đã xác minh trực tiếp danh tính.
- Nhật ký kiểm toán ghi nhận đúng tài khoản Bí thư thực hiện thao tác thay vì chỉ ghi chung là Hệ thống.
- Quy trình vẫn sử dụng WebAuthn; website không nhận hoặc lưu PIN, vân tay hay dữ liệu khuôn mặt.

## Bảo toàn
- Không thay đổi ID tài khoản, mật khẩu, hồ sơ đoàn viên, chức vụ, phân quyền hoặc dữ liệu nghiệp vụ.
- Không xóa tài khoản và không tự đăng ký Passkey thay cho người dùng.
- Nền ảnh đăng nhập riêng cho điện thoại V1456 được giữ nguyên.
