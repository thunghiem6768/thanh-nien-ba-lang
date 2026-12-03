# Báo cáo kiểm thử V1452

## Kiểm thử tự động trong Chromium

- Điện thoại mô phỏng 390 × 844: đạt.
- Điện thoại mô phỏng 360 × 800: đạt; radio/checkbox có chiều rộng cố định 20 px, nằm trước vùng văn bản; văn bản xuống dòng và không tràn màn hình.
- Máy tính mô phỏng 1280 × 800: nút menu điện thoại được ẩn.
- Không phát hiện lỗi JavaScript runtime trong các phiên mô phỏng.

## Điều hướng

- Chỉ có một nút menu `#v1452MenuToggle`; nút topbar `#v1448MenuToggle` đã được loại khỏi DOM.
- Bấm nút mở sidebar, bật backdrop; bấm backdrop đóng sidebar.
- Không còn backdrop cũ `#v1448SidebarBackdrop` gây chồng lớp.
- Các mục con dùng căn trái và `justify-content:flex-start`.

## Bài thi

- Đã gọi đúng hàm đang hoạt động `window.v128TakeExam()` với bài thi thử có câu hỏi một lựa chọn và nhiều lựa chọn.
- Mỗi đáp án hiển thị theo hai cột: nút radio/checkbox và nội dung.
- Chọn đáp án vẫn giữ nguyên `name`/`value`; FormData lần lượt trả về `a1`, `['b1','b2']` như dữ liệu thử.
- Không thay đổi hàm chấm điểm hoặc cấu trúc lưu kết quả.

## Kiểm tra cú pháp

- `node --check server/server.js`: đạt.
- 109 đoạn JavaScript nhúng trong `index.html`: không có lỗi cú pháp.
- Đã xác nhận stylesheet/script V1452 nằm ở HTML trang chính; đoạn CSS chèn nhầm vào mẫu `exportDoc()` của V1451 đã được gỡ bỏ.

> Các kiểm thử giao diện chạy trên Chromium mô phỏng, không phải kiểm thử trực tiếp trên điện thoại thật hoặc môi trường hosting production.
