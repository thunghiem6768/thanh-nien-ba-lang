# Kiểm tra V1457

## Kiểm tra tự động đã chạy
- `node --check server/server.js` – kiểm tra cú pháp máy chủ.
- Kiểm tra các script JavaScript nhúng trong `index.html` bằng `node --check` sau khi trích xuất từng khối script thuần.
- Kiểm tra cấu trúc ZIP và sự hiện diện của ảnh nền đăng nhập điện thoại V1456.
- Kiểm tra tĩnh: endpoint `passkeyEnrollIssue` được đăng ký trong HANDLERS và không nằm trong danh sách PUBLIC; backend vẫn yêu cầu phiên xác thực và vai trò Bí thư.
- Kiểm tra tĩnh: cả hai thao tác được thêm vào trang tài khoản dạng bảng và thẻ điện thoại; tài khoản đang đăng nhập không được tự thu hồi Passkey.

## Kiểm thử cần thực hiện sau khi triển khai
1. Đăng nhập bằng tài khoản Bí thư trên HTTPS, mở **Tài khoản & phân quyền**.
2. Trên một tài khoản đoàn viên thử nghiệm, bấm **Cấp mã Passkey**; xác nhận mã hiển thị, sao chép được và hết hạn sau 60 phút. Dùng mã để đăng ký Passkey.
3. Trên cùng tài khoản thử nghiệm, bấm **Đặt lại Passkey**; xác minh danh tính và xác nhận thu hồi. Kiểm tra thiết bị cũ không còn đăng nhập được và mã kích hoạt cũ không dùng được.
4. Dùng mã mới đăng ký lại trên thiết bị mới; xác minh đăng nhập thành công.
5. Kiểm tra nhật ký thao tác hiển thị đúng Bí thư thực hiện và đúng tài khoản đích.
6. Kiểm tra nút trên giao diện điện thoại; xác nhận thẻ tài khoản hiển thị đủ hai thao tác.
7. Kiểm tra riêng tình huống thao tác trên tài khoản Bí thư đang đăng nhập: giao diện không cho tự thu hồi.

**Lưu ý:** Kiểm tra cú pháp và kiểm tra tĩnh không thay thế kiểm thử WebAuthn trên thiết bị thật/trình duyệt thật. Không thực hiện thử trên tài khoản chính trước khi sao lưu dữ liệu máy chủ.
