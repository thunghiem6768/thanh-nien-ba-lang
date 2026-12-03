# V1453 – Sửa lỗi thu gọn thanh điều hướng

## Nguyên nhân
- Ở V1452, quy tắc căn trái của `.nav-group-items` dùng `display:flex!important` với độ ưu tiên selector cao hơn quy tắc `.nav-group.is-collapsed .nav-group-items`.
- JavaScript vẫn cập nhật lớp `is-collapsed` và `aria-expanded`, nhưng CSS tiếp tục hiển thị danh sách con. Vì vậy các nhóm trông như luôn mở và không thể thu gọn.

## Sửa đổi
- Bổ sung selector có độ ưu tiên cao hơn cho `.nav-group.is-collapsed > .nav-group-items`, buộc danh sách con ẩn đúng khi nhóm đóng.
- Nhóm đang mở vẫn dùng bố cục flex dọc, căn trái như yêu cầu giao diện trước đó.
- Không thay đổi danh sách chức năng, route, phân quyền hoặc dữ liệu nghiệp vụ.
- Giữ nguyên cơ chế accordion: mở một nhóm sẽ thu gọn nhóm còn lại; nhấn lại nhóm đang mở sẽ thu gọn nhóm đó.
- Đổi cache Service Worker sang `balang-v1453-ui` để tránh dùng CSS cũ.
