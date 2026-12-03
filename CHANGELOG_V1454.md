# V1454 – Khắc phục menu và chế độ máy tính trên điện thoại

## 1. Mũi tên menu bị chồng
- Phiên bản trước đồng thời dùng pseudo-element `::before` và đường viền của chính `.nav-group-arrow` để vẽ chevron.
- V1454 vô hiệu hóa pseudo-element cũ; giữ một chevron bằng border, xoay theo `aria-expanded`.

## 2. Icon nhóm Quản trị & bảo mật
- Thay biểu tượng bánh răng có tâm tròn dễ bị hiểu thành icon người/bánh răng chồng nhau bằng biểu tượng ổ khóa đơn nhất.
- Không thay đổi tên nhóm, trang con hoặc quyền.

## 3. Chế độ “Trang web cho máy tính” trên điện thoại
- Chrome Desktop site có thể làm `innerWidth` rộng hơn màn hình vật lý; các media query cũ vì vậy áp dụng lẫn lộn layout desktop/tablet và drawer di động.
- Thêm nhận diện thiết bị cảm ứng/màn hình nhỏ ở đầu trang bằng `navigator.maxTouchPoints`, `ontouchstart`, `pointer:coarse` và chiều rộng màn hình vật lý.
- Khi phát hiện điện thoại, ép bố cục touch nhất quán dù trình duyệt đang yêu cầu trang máy tính: nội dung full-width, sidebar dạng drawer, nút mở menu, overlay, căn lại thanh đầu trang; khi chọn mục, drawer đóng và route giữ nguyên xử lý cũ.
- Nếu Desktop site khôi phục vị trí cuộn cũ, đưa trang về đầu khi tải lại để không tạo vùng trắng trước nội dung.

## Bảo toàn
- Không thay đổi cấu trúc dữ liệu, máy chủ, xác thực Passkey, khóa 5–3–2, thời hạn phiên, mã hóa, phân quyền, route, nghiệp vụ hoặc logic bài thi.
- Đổi cache Service Worker sang `balang-v1454-ui`.
