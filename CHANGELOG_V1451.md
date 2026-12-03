# V1451 — Sửa giao diện điện thoại và khả năng đọc bài thi

## Thay đổi
- Gỡ nút điều hướng nổi V67 đã lỗi thời và bị chồng lên nút menu mới; giữ duy nhất nút menu V1448 đang điều khiển đúng drawer hiện tại.
- Gỡ khoảng đệm trái 54px cũ dành cho nút nổi đã xóa.
- Căn trái đồng bộ toàn bộ mục con trong mọi nhóm điều hướng; biểu tượng và nhãn có cột cố định, nhãn tự xuống dòng.
- Chuẩn hóa phương án trắc nghiệm thành các hàng chọn toàn chiều rộng: radio nằm bên trái, nội dung nằm bên phải, văn bản dài tự xuống dòng; trạng thái đã chọn và focus dễ nhận biết.
- Không thay đổi route, quyền truy cập, quy tắc chấm điểm hoặc cấu trúc dữ liệu.

## Nâng cấp
- Thay mã nguồn V1450 bằng mã nguồn V1451 sau khi sao lưu.
- Giữ nguyên `server/data/` và biến môi trường/khóa bảo mật hiện tại; không thay thư mục dữ liệu bằng thư mục trống trong gói.
- Xóa cache trình duyệt/PWA hoặc tải lại cứng sau khi cập nhật để nhận CSS và JavaScript mới.
