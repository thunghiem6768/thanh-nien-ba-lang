# V1455 – Logo đăng nhập và dọn dữ liệu thử nghiệm an toàn

## 1. Tùy chỉnh nhận diện website
- Bỏ trường “Ảnh lá cây / hình trang chủ” khỏi hộp thoại. Không còn áp dụng `leafData` lên hình trang chủ; dữ liệu `leafData` cũ được loại bỏ khi lưu nhận diện lần tiếp theo.
- Chỉ giữ “Logo Chi đoàn” và “Tên hiển thị”.
- Màn hình đăng nhập dùng logo + tên thương hiệu bên cạnh nhau.
- Với máy chủ dùng chung, thêm API công khai `publicBrand` chỉ trả về hai trường được phép công khai là `logoData` và `brandName`; không trả toàn bộ `settings`. API giải mã có giới hạn logo bị máy chủ offload thành `drive:<id>`, để logo lớn vẫn xuất hiện ở màn hình đăng nhập. Sau khi Bí thư lưu nhận diện, giao diện chờ đồng bộ trước khi đóng hộp thoại.
- Bản demo cục bộ cũng dùng logo/tên từ `db.settings`.

## 2. Chế độ dữ liệu thử nghiệm
- Thêm bật/tắt “Chế độ dữ liệu thử nghiệm” trong Sao lưu & phục hồi. Khi bật, các bản ghi mới phát sinh trên thiết bị đó được đánh dấu `isTestData: true`.
- Có bảng xem trước số lượng trước khi dọn. Xác nhận bắt buộc bằng cụm `XOA DU LIEU THU NGHIEM`.
- Ở máy chủ: chỉ Bí thư được dọn; máy chủ tự tạo bản sao lưu mã hóa trước khi xóa; xóa dữ liệu được đánh dấu `isTestData`, `isDemo` hoặc mã ID có DEMO/TEST cùng các bản ghi dẫn xuất an toàn; xóa tệp tách rời chỉ khi không còn tham chiếu; ghi nhật ký kiểm toán.
- Giữ nguyên tài khoản (kể cả tài khoản thử), xác thực/Passkey, cấu hình, nhật ký kiểm toán và bản sao lưu. Tài khoản thử xóa riêng trong Tài khoản & phân quyền sau khi xác minh. Không có chức năng “xóa toàn bộ kho dữ liệu”.
- Bản demo cục bộ: tải bản sao lưu JSON trước khi dọn. Chế độ đánh dấu là theo thiết bị/trình duyệt; bật trên từng thiết bị trước khi thử.

## Bảo toàn
- Không thay đổi phân quyền nghiệp vụ, Passkey, khóa đăng nhập 5–3–2, thời hạn phiên, mã hóa AES-256-GCM, dữ liệu thật không được đánh dấu thử nghiệm hoặc logic nghiệp vụ khác.
- Service Worker đổi cache sang `balang-v1455-ui`.

## Kiểm thử bổ sung trong lần hoàn thiện gói
- Đã kiểm tra trực tiếp endpoint `publicBrand` với logo đã offload thành `drive:<id>`; chỉ trả `brandName` và `logoData`.
- Đã kiểm thử `testDataPreview`/`purgeTestData` trên kho tạm: 7 bản ghi gồm hoạt động, buổi, điểm danh, thông báo và lượt đọc được dọn; bản ghi thật và tài khoản Bí thư còn nguyên; tạo backup trước khi xóa; tệp mồ côi được xóa; audit log được ghi.
- Đã kiểm thử chế độ cục bộ bằng bộ mô phỏng: bản ghi mới được đánh dấu, bản sao lưu JSON được gọi trước khi dọn, dữ liệu thật giữ nguyên.
- Đã xác nhận script công cụ dữ liệu thử nghiệm nằm ở phạm vi thực thi chính của trang, không nằm trong mẫu HTML xuất văn bản.
