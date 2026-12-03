# Báo cáo kiểm thử V1453

## Kiểm thử trạng thái nhóm menu trên Chromium
- Trạng thái khởi tạo: nhóm hiện hành mở, các nhóm khác thu gọn.
- Bấm nhóm đang mở: danh sách con chuyển sang `display:none`, `visibility:hidden`, `aria-expanded=false`.
- Bấm một nhóm đang đóng: nhóm đó mở, các nhóm khác đóng.
- Bấm lại nhóm vừa mở: nhóm thu gọn trở lại.
- Kiểm tra trên viewport 360×800 và 390×844.

## Bảo toàn
- Không sửa dữ liệu, backend, route, quyền hạn, xác thực Passkey hoặc logic bài thi.
- Chỉ thay đổi CSS điều khiển trạng thái ẩn/hiện danh sách con và số phiên bản cache.

> Kiểm thử mô phỏng Chromium; vẫn cần xác nhận trên điện thoại thật sau khi thay gói và tải lại website.
