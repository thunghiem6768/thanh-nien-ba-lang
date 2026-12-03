# Kiểm tra V1454

## Kiểm tra mã nguồn
- Node.js syntax check cho `server/server.js`.
- Kiểm tra cú pháp tất cả inline script trong `index.html`.
- Kiểm tra ZIP bằng `unzip -t`.

## Kiểm tra giao diện mục tiêu
1. Điện thoại ở chế độ trang di động: drawer ẩn ban đầu; nút menu mở drawer; nền tối phía sau; nút đóng hoặc chọn route đóng drawer.
2. Điện thoại bật Chrome “Trang web cho máy tính”: lớp `balang-touch-small` phải được gắn khi phát hiện màn hình cảm ứng nhỏ; `.layout` full-width; `.main` margin 0; drawer hiển thị khi mở; nội dung trang không bị đẩy khỏi màn hình.
3. Nhóm menu: mỗi header có đúng một chevron; đóng là `display:none`; mở là `display:flex`; `aria-expanded` đồng bộ.
4. Nhóm “Quản trị & bảo mật”: dùng một icon ổ khóa, chỉ một SVG bên trong `.nav-group-icon`.
5. Đã chạy mô phỏng Chromium với user-agent desktop và kích thước màn hình vật lý nhỏ; cả trường hợp `maxTouchPoints=0` và `maxTouchPoints=5` đều nhận diện `balang-touch-small`, nội dung trang có phần tử thực, topbar hiển thị và không phát sinh lỗi JavaScript.
6. Đã mở drawer, đóng nhóm đang mở, gọi lại hàm đồng bộ phân quyền và xác nhận nhóm vẫn đóng; mở nhóm khác thì nhóm trước đóng; điều hướng tới trang Đoàn viên mở đúng nhóm chứa trang đó.
7. Đã xác nhận icon nhóm Quản trị chỉ có một SVG khóa và chevron cũ `::before`/`::after` không còn được vẽ.
8. Đã chụp kiểm tra giao diện mô phỏng; chưa kiểm thử trực tiếp trên điện thoại Android của người dùng.

## Giới hạn kiểm thử
- Kiểm thử trình duyệt mô phỏng không thay thế việc xác nhận trên điện thoại Android thật.
- Tính năng desktop-site được ưu tiên giữ giao diện chạm ổn định trên điện thoại; nó không ép hiển thị desktop thu nhỏ/khó đọc trên màn hình vật lý nhỏ.
