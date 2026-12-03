# BẮT ĐẦU TỪ ĐÂY — WEBSITE THANH NIÊN BA LĂNG V1458

## 1. Điều cần biết trước khi triển khai

Gói V1458 này là ứng dụng **Node.js**, không phải dự án Google Apps Script. Không dán toàn bộ `index.html` hoặc `server/server.js` vào tệp `Code.gs`.

Website hiện sử dụng:
- `index.html`: giao diện.
- `server/server.js`: máy chủ xử lý đăng nhập, Passkey, phân quyền, dữ liệu và API.
- `server/data/`: nơi máy chủ tạo kho dữ liệu JSON đã mã hóa và các thư mục sao lưu/tệp tải lên khi chạy.
- `assets/`, `icons/`, `sw.js`, `manifest.webmanifest`: tài nguyên giao diện và PWA.
- `package.json`: khai báo Node.js và thư viện Passkey.

**GitHub chỉ lưu mã nguồn.** Website phải được chạy trên một dịch vụ hosting hỗ trợ Node.js và lưu trữ đĩa bền vững.

## 2. Đưa mã nguồn lên GitHub

1. Mở GitHub và đăng nhập.
2. Chọn **New repository**.
3. Đặt tên gợi ý: `thanh-nien-ba-lang`.
4. Chọn **Private** để hạn chế công khai mã nguồn nội bộ.
5. Tạo repository.
6. Giải nén gói ZIP này trên máy tính.
7. Mở repository vừa tạo, chọn **Add file → Upload files**.
8. Mở thư mục đã giải nén và tải **các tệp, thư mục bên trong** lên repository. Không tải nguyên một thư mục bọc bên ngoài khiến `package.json` bị nằm sâu một cấp.
9. Kiểm tra ở trang đầu repository phải nhìn thấy `package.json`, `index.html`, `server/`, `assets/` và `icons/`.
10. Chọn **Commit changes**.

Không tải lên `server/data/`, `.env`, khóa mã hóa, mã khôi phục, mã Passkey hoặc dữ liệu đoàn viên thật. Tệp `.gitignore` trong gói đã khai báo các mục riêng tư thường gặp; vẫn phải kiểm tra trước khi đưa tệp lên GitHub.

## 3. Chạy website trên hosting

V1458 cần dịch vụ hosting chạy Node.js 22 trở lên, HTTPS và ổ đĩa bền vững. Hướng dẫn này dùng Render làm ví dụ vì có thể kết nối trực tiếp repository GitHub.

Trong Render:
1. Chọn **New → Web Service**.
2. Kết nối GitHub và chọn repository `thanh-nien-ba-lang`.
3. Chọn runtime **Node**.
4. Build Command: `npm install`.
5. Start Command: `npm start`.
6. Không tăng số instance; ứng dụng hiện dùng bộ nhớ tiến trình cho WebAuthn challenge và giới hạn yêu cầu.
7. Gắn Persistent Disk cho dịch vụ, đặt Mount Path là `/var/data`.
8. Không dùng gói hosting miễn phí cho dữ liệu thật: hệ thống tệp mặc định của dịch vụ là tạm thời, còn Persistent Disk cần dịch vụ trả phí. Nếu không có ổ đĩa bền vững, dữ liệu có thể mất sau khi khởi động lại hoặc triển khai lại.

Sau khi tạo dịch vụ, Render cấp một tên miền dạng `ten-dich-vu.onrender.com`. Hãy dùng đúng tên miền mà Render hiển thị trong cấu hình dưới đây.

## 4. Cấu hình biến môi trường bảo mật

Trong Render, mở dịch vụ → **Environment** và thêm các biến:

| Key | Value |
|---|---|
| `NODE_ENV` | `production` |
| `DATA_DIR` | `/var/data` |
| `WEBAUTHN_RP_ID` | Tên miền, ví dụ `ten-dich-vu.onrender.com` — không có `https://` |
| `WEBAUTHN_ORIGIN` | Origin HTTPS đầy đủ, ví dụ `https://ten-dich-vu.onrender.com` |
| `BALANG_ALLOWED_ORIGIN` | Giống hệt `WEBAUTHN_ORIGIN` |
| `BALANG_DATA_KEY` | Khóa AES-256 được tạo riêng theo hướng dẫn dưới đây |

### Tạo khóa mã hóa trên Windows PowerShell

Mở PowerShell trên máy tính, dán nguyên khối lệnh sau và nhấn Enter:

```powershell
$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes)
$rng.Dispose()
$key = [Convert]::ToBase64String($bytes).TrimEnd('=').Replace('+','-').Replace('/','_')
$key
```

PowerShell sẽ in ra một chuỗi dài. Sao chép chuỗi đó và dán làm giá trị của `BALANG_DATA_KEY` trên Render.

**Cực kỳ quan trọng:** khóa này không được đưa lên GitHub, không gửi vào nhóm chat và không đặt chung trong thư mục dữ liệu. Hãy lưu một bản an toàn riêng. Nếu mất khóa, dữ liệu đã mã hóa không thể giải mã. Không tự ý tạo khóa mới sau khi website đã có dữ liệu.

Lưu biến môi trường và triển khai lại dịch vụ.

## 5. Thiết lập tài khoản Bí thư đầu tiên

Khi máy chủ khởi động lần đầu, mã thiết lập ban đầu được in trong **Logs** của dịch vụ. Mở website, dùng mã đó tại màn hình thiết lập để tạo tài khoản Bí thư.

Hệ thống tiếp tục yêu cầu đăng ký Passkey trên thiết bị. Hãy lưu mã khôi phục được hiển thị trong quá trình thiết lập ở nơi an toàn. Không chia sẻ mã thiết lập, mã khôi phục hoặc mã kích hoạt Passkey.

Không công khai đường dẫn cho đoàn viên sử dụng trước khi Bí thư đăng nhập và kiểm tra các chức năng quản trị cơ bản.

## 6. Các điểm kiểm tra trước khi dùng dữ liệu thật

- Mở được website bằng HTTPS.
- Đăng ký và đăng nhập Passkey thành công trên thiết bị thật.
- Đăng xuất và đăng nhập lại thành công.
- Tạo một bản ghi thử, khởi động lại dịch vụ và xác nhận bản ghi vẫn còn.
- Kiểm tra sao lưu và khả năng phục hồi trước khi nhập dữ liệu thật.
- Kiểm tra phân quyền bằng tài khoản thử của từng vai trò.
- Chỉ sau khi hoàn tất mới tổ chức nhập dữ liệu đoàn viên thật.

## 7. Phạm vi và giới hạn của bản này

- Gói hiện lưu dữ liệu bằng kho JSON mã hóa trên ổ đĩa hosting; chưa chuyển cơ sở dữ liệu sang Google Sheets hoặc tệp sang Google Drive.
- Không thể chạy nguyên trạng trong Google Apps Script vì mã máy chủ dùng Node.js, `node:http`, `node:fs`, `node:crypto` và thư viện `@simplewebauthn/server`.
- Đổi tên miền sau khi đăng ký Passkey có thể khiến Passkey đã đăng ký không còn dùng được trên tên miền mới. Nên chốt tên miền trước khi tạo tài khoản thật.
- Kiểm tra cục bộ đã xác nhận máy chủ phản hồi `/healthz`, API `status`, giao diện được phục vụ ở chế độ máy chủ và 113 đoạn JavaScript nhúng không có lỗi cú pháp. Chưa thay thế cho kiểm thử Passkey, phân quyền, sao lưu và phục hồi trên hosting thật.

## 8. Tài liệu chính thức

- Render Web Services: https://render.com/docs/web-services
- Render Persistent Disks: https://render.com/docs/disks
- Render Environment Variables: https://render.com/docs/configure-environment-variables
- Render Node.js Version: https://render.com/docs/node-version
