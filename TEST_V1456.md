# Kiểm tra V1456

1. Kiểm tra cấu trúc và cú pháp các script inline trong `index.html`.
2. Kiểm tra cú pháp Node.js của `server/server.js`.
3. Kiểm tra Service Worker có cache ảnh nền điện thoại và dùng cache key `balang-v1456-ui`.
4. Kiểm tra mã đăng nhập chọn ảnh dọc khi màn hình điện thoại/viewport nhỏ; chọn lại khi resize.
5. Kiểm tra gói ZIP bằng `unzip -t`.

Lưu ý: đây là kiểm tra mã nguồn tĩnh và đóng gói. Cần kiểm tra giao diện thực tế trên điện thoại và máy tính sau khi triển khai lên đúng domain HTTPS.
