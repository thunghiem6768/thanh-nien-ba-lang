# Kiểm tra V1458

## Đã kiểm tra tĩnh
- `server/server.js` không bị thay đổi so với V1457.
- Các script JavaScript trong `index.html` được tách và kiểm tra cú pháp bằng Node.js.
- Nút demo `Đặt lại MK` được thay trong HTML bằng `Cấp mã Passkey` và `Đặt lại Passkey` ở cả bảng và thẻ điện thoại (hai bố cục dùng chung điểm neo `resetAccountPassword`).
- Các handler mới gọi lại quy trình Passkey V1457 và API máy chủ hiện có; không tạo API thay thế.
- Service Worker dùng cache name `balang-v1458-ui`.

## Cần kiểm thử sau khi triển khai
1. Mở trang bằng tài khoản Bí thư và tải lại ứng dụng/PWA sau khi Service Worker V1458 kích hoạt.
2. Trên điện thoại, mở **Tài khoản & phân quyền**; xác nhận mỗi thẻ tài khoản có **Cấp mã Passkey** và **Đặt lại Passkey** (nút đặt lại bị khóa đối với tài khoản Bí thư đang sử dụng).
3. Trên máy tính, xác nhận bảng tài khoản có hai thao tác tương tự.
4. Dùng tài khoản thử nghiệm để kiểm tra cấp mã và đăng ký Passkey.
5. Trên tài khoản thử nghiệm khác, kiểm tra đặt lại: Passkey cũ và phiên cũ bị thu hồi, mã mới đăng ký thành công.
6. Xác nhận nút đổi/đặt mật khẩu đăng nhập vẫn hoạt động độc lập, không bị thay đổi.

**Giới hạn:** Kiểm tra tĩnh không thay thế kiểm thử thực tế trên máy chủ, trình duyệt và thiết bị Android/iOS. Sao lưu `server/data` và tệp khóa/môi trường trước khi triển khai.
