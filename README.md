# V1454 — Sửa menu, icon quản trị và chế độ máy tính trên điện thoại

- Nhận diện thiết bị cảm ứng màn hình nhỏ bằng khả năng cảm ứng và kích thước màn hình vật lý; không phụ thuộc riêng vào `innerWidth` do Chrome Desktop site thay đổi.
- Ép giao diện điện thoại về bố cục chạm nhất quán khi bật “Trang web cho máy tính”: menu dạng drawer, nội dung và thanh đầu trang rộng theo màn hình, chọn mục điều hướng vẫn hiển thị nội dung.
- Loại bỏ mũi tên CSS bị vẽ hai lớp; chỉ còn một chevron, xoay theo `aria-expanded`.
- Đổi biểu tượng nhóm “Quản trị & bảo mật” sang biểu tượng ổ khóa đơn, tránh hình bánh răng/người gây cảm giác chồng biểu tượng.
- Giữ nguyên route, phân quyền, dữ liệu nghiệp vụ, chấm bài và toàn bộ backend bảo mật.
- Service worker đổi cache key sang `balang-v1454-ui`.

# V1451 — Điều chỉnh giao diện điện thoại

- Gỡ nút menu V67 cũ bị chồng lấp; chỉ giữ nút V1448 gắn với trạng thái mở/đóng drawer hiện tại.
- Căn trái đồng nhất mọi mục con ở tất cả nhóm điều hướng.
- Trắc nghiệm hiển thị mỗi đáp án thành một hàng chọn: radio trái, nội dung phải, văn bản dài tự xuống dòng và hàng có vùng chạm rộng.
- Service worker đổi cache key sang `balang-v1451-ui` để trình duyệt nhận bản giao diện mới.
- Không đổi cấu trúc dữ liệu, quyền truy cập, route hoặc logic chấm điểm.

# WEBSITE CHI ĐOÀN THÔN BA LĂNG — V1457 (nền bảo mật V1450)

V1450 bổ sung xác thực Passkey/WebAuthn bắt buộc, xác minh người dùng trên thiết bị, mã kích hoạt một lần do Bí thư cấp, thời hạn phiên 30 phút không hoạt động và mã hóa AES-256-GCM cho kho dữ liệu, tệp đính kèm và bản sao lưu bằng khóa tách riêng. Các chức năng nghiệp vụ, mã trang và phân quyền của V1449 được giữ làm nền.

## 1. Bảo vệ đăng nhập

Luồng đăng nhập: **Tên đăng nhập + mật khẩu → Passkey → cấp phiên**. Máy chủ chỉ cấp phiên sau khi xác minh chữ ký WebAuthn hợp lệ và `userVerification=required`. Thiết bị xác thực bằng vân tay, khuôn mặt hoặc PIN. Website không nhận và không lưu dữ liệu vân tay/khuôn mặt.

- Mọi tài khoản đều phải có Passkey mới được đăng nhập.
- Tài khoản mới được đăng ký Passkey bằng mã kích hoạt dùng một lần, hết hạn sau 60 phút.
- Bí thư chỉ cấp mã sau khi đã xác minh đúng người nhận. Không gửi mã vào nhóm chat công khai.
- Mỗi tài khoản được đăng ký tối đa 5 Passkey để có thiết bị dự phòng.
- Đặt lại Passkey sẽ thu hồi các Passkey cũ và các phiên đang đăng nhập.
- Quên mật khẩu có thể dùng mã khôi phục, nhưng thao tác đó **không bỏ qua Passkey**.
- Quy tắc khóa mật khẩu 5–3–2 được giữ nguyên cho tài khoản thông thường. Ngoại lệ bảo toàn quản trị: nếu đây là tài khoản Bí thư duy nhất còn hoạt động, sau chuỗi 5–3–2 sẽ áp dụng khóa tạm 10 phút lặp lại thay vì khóa vĩnh viễn. Máy chủ cũng chặn thao tác hạ vai trò, ngừng hoạt động hoặc xóa tài khoản Bí thư cuối cùng; cần bổ nhiệm và xác minh Bí thư thay thế trước. Xác minh Passkey có giới hạn chống thử sai riêng.

### Thiết lập Passkey đầu tiên sau khi nâng cấp V1449

Do V1449 chưa lưu khóa Passkey, hãy cấp mã cho tài khoản Bí thư đầu tiên trực tiếp trên máy chủ. Chạy tại thư mục dự án, dùng đúng thư mục dữ liệu đang vận hành:

```bash
# BALANG_DATA_KEY phải được nạp bảo mật vào môi trường shell nếu store đã mã hóa
DATA_DIR=/duong-dan/server/data node server/server.js passkey-code TEN_DANG_NHAP_BI_THU
```

Trên Windows PowerShell:

```powershell
$env:DATA_DIR = "D:\duong-dan\server\data"
# BALANG_DATA_KEY phải được nạp bảo mật vào môi trường PowerShell nếu store đã mã hóa
node server/server.js passkey-code TEN_DANG_NHAP_BI_THU
```

Nếu kho dữ liệu đã mã hóa, lệnh cấp/đặt lại mã phải chạy trong shell có `BALANG_DATA_KEY` được nạp từ kho bí mật của máy chủ; không ghi giá trị khóa trực tiếp vào lịch sử dòng lệnh. Mã chỉ hiển thị một lần, hết hạn sau 60 phút. Trên trang đăng nhập, chọn **Tôi đã được Bí thư cấp mã kích hoạt Passkey**, nhập tên đăng nhập, mật khẩu và mã vừa cấp, rồi hoàn tất xác minh trên thiết bị. Sau khi Bí thư vào được hệ thống, có thể dùng hai thao tác **Cấp mã Passkey** và **Đặt lại Passkey** cho tài khoản khác trong mục **Tài khoản & phân quyền**. Đặt lại sẽ thu hồi Passkey cũ, các phiên đăng nhập và mã kích hoạt cũ của tài khoản đích; mã mới chỉ hiển thị một lần. Tài khoản Bí thư đang sử dụng không thể tự thu hồi Passkey bằng giao diện.

Nếu người dùng mất thiết bị Passkey, Bí thư cần xác minh lại người đó rồi dùng nút **Đặt lại Passkey** trong trang tài khoản. Nếu chính tài khoản Bí thư mất toàn bộ Passkey, người quản trị máy chủ chạy:

```bash
DATA_DIR=/duong-dan/server/data node server/server.js passkey-reset-code TEN_DANG_NHAP_BI_THU
```

Lệnh `passkey-reset-code` thu hồi Passkey cũ và mọi phiên của tài khoản đó trước khi tạo mã mới. Lệnh phải chạy với đúng `DATA_DIR` và `BALANG_DATA_KEY` của hệ thống đang dùng; giữ lại lịch sử kiểm toán.

## 2. Cấu hình HTTPS và WebAuthn

Yêu cầu **Node.js 22 trở lên** và HTTPS ở môi trường thật. WebAuthn không được bật trên trang HTTP thông thường hoặc domain không đúng. Đặt biến môi trường trên máy chủ:

```bash
NODE_ENV=production
BALANG_DATA_KEY=<khóa lấy từ lệnh generate-key, lưu trong secret manager>
WEBAUTHN_RP_ID=ten-mien-cua-ban.vn
WEBAUTHN_ORIGIN=https://ten-mien-cua-ban.vn
BALANG_ALLOWED_ORIGIN=https://ten-mien-cua-ban.vn
PORT=8787
```

`WEBAUTHN_RP_ID` chỉ là tên miền, không có `https://`, cổng hoặc đường dẫn. `WEBAUTHN_ORIGIN` phải là origin chính xác, ví dụ `https://ten-mien-cua-ban.vn`, không thêm `/`. Reverse proxy phải chuyển tiếp HTTPS đến Node.js và cần cấu hình đúng host. Không đặt `WEBAUTHN_ORIGIN` thành URL preview hoặc domain khác.

Cài thư viện và khởi động:

```bash
npm install
npm start
```

WebAuthn challenge và giới hạn yêu cầu hiện lưu trong bộ nhớ tiến trình. Triển khai phiên bản này bằng **một tiến trình Node.js duy nhất**; không chạy cluster/replica sau load balancer nếu chưa chuyển challenge, rate-limit và session store sang kho dùng chung có khóa. Khi cần mở rộng nhiều máy chủ, phải triển khai kho chia sẻ trước.

Kiểm tra cú pháp máy chủ:

```bash
npm run check
```

CORS được giới hạn theo `BALANG_ALLOWED_ORIGIN`; mặc định dùng `WEBAUTHN_ORIGIN`. Mọi POST ở production phải có `Origin` khớp chính xác origin đã cấu hình. Khuyến nghị phục vụ giao diện và API cùng một origin để cookie hoạt động an toàn, không dùng wildcard `*`.

## 3. Mã hóa dữ liệu và quản lý khóa riêng biệt

V1450 dùng AES-256-GCM để mã hóa toàn bộ `server/data/store.json`, các tệp lớn trong `server/data/files/`, các bản sao lưu dữ liệu và bản sao lưu tệp trong `server/data/backups/`. Mỗi lần ghi tạo nonce ngẫu nhiên riêng; thẻ xác thực GCM giúp phát hiện dữ liệu bị sửa. Khi mở dữ liệu mã hóa mà không có khóa đúng, máy chủ dừng và không tự tạo kho dữ liệu trống.

Tạo khóa 256-bit một lần trên máy chủ hoặc máy quản trị tin cậy:

```bash
node server/server.js generate-key
```

Lệnh in ra `BALANG_DATA_KEY=...`. Hãy lưu giá trị này vào **kho bí mật/secret environment của nhà cung cấp hosting**, không ghi vào mã nguồn, thư mục `server/data/`, tệp ZIP hoặc bản sao lưu. Sao lưu khóa riêng ở một nơi an toàn khác; dữ liệu và khóa không được nằm cùng một nơi. Nếu mất khóa, dữ liệu đã mã hóa không thể khôi phục.

Môi trường `NODE_ENV=production` bắt buộc phải có `BALANG_DATA_KEY`. Khóa chấp nhận 32 byte dạng base64url (giá trị lệnh `generate-key`) hoặc 64 ký tự hex. Không thay khóa đang sử dụng khi chưa có quy trình giải mã và mã hóa lại toàn bộ dữ liệu.

Khi nâng cấp V1449 lên V1450, sau khi đã sao lưu ngoại tuyến thư mục `server/data/`, cấu hình `BALANG_DATA_KEY` rồi khởi động V1450/V1451. Nếu phát hiện kho dữ liệu cũ chưa mã hóa, máy chủ sẽ tạo một bản sao trước di trú đã mã hóa, sau đó mã hóa kho dữ liệu, tệp đính kèm và các bản sao lưu hiện có. Việc di trú không xóa dữ liệu nghiệp vụ. Không xóa bản sao lưu cũ bên ngoài trước khi kiểm tra giải mã, hình ảnh và tệp đính kèm trên hệ thống mới.

## 4. Phiên đăng nhập và cookie bảo mật

- ID phiên chỉ được gửi bằng cookie do máy chủ cấp; máy chủ bỏ qua `token` trong JSON body.
- Cookie production tên `__Host-balang_session`, có `Secure`, `HttpOnly`, `Path=/`, `SameSite=Strict`, không có `Domain`. Máy chủ production gửi HSTS để trình duyệt ưu tiên HTTPS. Ở môi trường phát triển HTTP dùng cookie `balang_session` không có `Secure`; không dùng cấu hình phát triển này trên Internet.
- JavaScript không thể đọc ID phiên qua `document.cookie` và không lưu bearer token trong `localStorage`/`sessionStorage`.
- Các yêu cầu POST production phải gửi đúng `Origin`; CORS chỉ cho phép origin đã cấu hình.
- Hãy bật HTTPS cho toàn bộ website qua reverse proxy/hosting trước khi công khai. Node.js production cũng gửi HSTS (`max-age=31536000`); reverse proxy phải chuyển tiếp đúng host và không được hạ cấp truy cập công khai về HTTP.
- Tự hết hạn sau 30 phút không có thao tác người dùng.
- Giới hạn thời gian tuyệt đối 12 giờ.
- Poll nền để đồng bộ dữ liệu không làm mới thời gian hoạt động; chỉ tương tác thực tế của người dùng mới gia hạn thời gian hoạt động.
- Các phiên cũ V1449 không có bằng chứng Passkey sẽ bị từ chối và cần đăng nhập lại.
- Đổi mật khẩu sẽ thu hồi những phiên khác của cùng tài khoản.

## 5. Nâng cấp và bảo toàn dữ liệu

1. Dừng máy chủ cũ.
2. Sao lưu toàn bộ thư mục `server/data/` (gồm `store.json`, `backups/`, `files/`) ra nơi an toàn.
3. Thay mã nguồn bằng V1454 (đã bao gồm nền bảo mật V1450 và các sửa giao diện V1451–V1454).
4. Khôi phục nguyên thư mục `server/data/` vào vị trí cũ; **không ghi đè bằng thư mục data trống trong gói ZIP**.
5. Tạo khóa bằng `node server/server.js generate-key`, đưa `BALANG_DATA_KEY` vào secret environment riêng; cấu hình HTTPS, `WEBAUTHN_RP_ID`, `WEBAUTHN_ORIGIN`, `BALANG_ALLOWED_ORIGIN`.
6. Cài dependencies (`npm install`), khởi động máy chủ, tạo Passkey cho Bí thư bằng lệnh ở mục 1. Sau khi nâng cấp, toàn bộ phiên V1449 buộc đăng nhập lại bằng Passkey.
7. Kiểm tra đăng nhập tài khoản Bí thư, cấp Passkey cho một tài khoản thử nghiệm, xác minh khóa 5–3–2 và timeout 30 phút trước khi thông báo cho toàn Chi đoàn.

Không xóa bản sao lưu V1449 cho đến khi kiểm tra dữ liệu và đăng nhập thành công.

## 6. Phạm vi và lưu ý

V1450 nâng work factor PBKDF2 lên 600.000 vòng cho mật khẩu mới hoặc được đặt lại/đổi mới; tài khoản cũ vẫn dùng đúng số vòng được lưu để tránh buộc đổi mật khẩu đồng loạt. Passkey xác minh thiết bị xác thực đã đăng ký và yêu cầu xác minh người dùng cục bộ bằng PIN/sinh trắc học; đây không phải kiểm tra giấy tờ pháp lý. Vì vậy Bí thư phải đối chiếu người thật trước khi cấp mã liên kết Passkey, đồng thời không để người khác dùng chung thiết bị hoặc PIN. Passkey, cookie phiên, HTTPS và mã hóa dữ liệu là các lớp độc lập, cần cùng được bật trong môi trường production.

## 7. Giao diện V1451

Các thay đổi giao diện của V1451 không cần di trú dữ liệu: nút menu nổi V67 lỗi thời đã được loại bỏ, nút menu V1448 được giữ lại làm điều khiển duy nhất cho thanh điều hướng điện thoại; các mục con được căn trái thống nhất; lựa chọn bài thi hiển thị radio bên trái và nội dung bên phải. Service worker dùng cache `balang-v1451-ui`. Sau khi triển khai, hãy tải lại ứng dụng hoặc xóa cache/PWA cũ để thấy giao diện mới.


## V1452 – Sửa menu và giao diện bài thi

Xem `CHANGELOG_V1452.md`. Khi cập nhật, sao lưu `server/data/` và giữ nguyên các biến môi trường/khóa bảo mật hiện có. Service Worker dùng cache `balang-v1452-ui`.


## V1453 – Khắc phục thu gọn/mở rộng thanh điều hướng

V1453 sửa xung đột độ ưu tiên CSS trong V1452 khiến toàn bộ danh sách mục con vẫn hiện dù nhóm đã có lớp `is-collapsed`. Bản này bổ sung selector có độ ưu tiên cao hơn cho trạng thái đóng; thao tác mở một nhóm/đóng nhóm đó vẫn theo cơ chế accordion. Xem `CHANGELOG_V1453.md` và `TEST_V1453.md`.

Khi nâng cấp chỉ thay mã nguồn và Service Worker; sao lưu `server/data/` trước, giữ nguyên `BALANG_DATA_KEY`, `WEBAUTHN_RP_ID`, `WEBAUTHN_ORIGIN`, `BALANG_ALLOWED_ORIGIN` và các biến môi trường khác. Cache mới là `balang-v1454-ui`. Sau khi triển khai, tải lại ứng dụng hoặc đóng/mở lại PWA để nhận bản cập nhật.


## V1454 – Sửa menu và chế độ máy tính trên điện thoại

V1454 sửa biểu tượng menu bị vẽ chồng, thay icon nhóm Quản trị bằng ổ khóa đơn, giữ trạng thái accordion sau khi thu gọn và nhận diện điện thoại ngay cả khi Chrome bật “Trang web cho máy tính”. Mô phỏng Chromium xác nhận trang hiển thị, drawer mở được, chọn trang Đoàn viên chuyển đúng nội dung và drawer tự đóng. Xem `CHANGELOG_V1454.md` và `TEST_V1454.md`.

Khi nâng cấp, sao lưu `server/data/`, thay mã nguồn bằng V1454 nhưng giữ nguyên kho dữ liệu và các biến môi trường/khóa bảo mật đang dùng. Không khởi tạo lại dữ liệu. Service Worker dùng cache `balang-v1454-ui`; sau triển khai hãy tải lại trang/PWA hoặc xóa cache website cũ nếu giao diện chưa cập nhật.


## 9. Logo màn hình đăng nhập và dọn dữ liệu thử nghiệm (V1455)

### Tùy chỉnh nhận diện
- Trong “Tùy chỉnh nhận diện website”, chỉ còn **Logo Chi đoàn** và **Tên hiển thị**. Trường “Ảnh lá cây / hình trang chủ” đã bỏ.
- Logo và tên hiển thị được dùng cạnh nhau trên màn hình đăng nhập. Trong bản demo cục bộ, chúng đọc từ dữ liệu trên thiết bị. Trên máy chủ dùng chung, Bí thư lưu sẽ đồng bộ `settings`; màn hình đăng nhập lấy đúng hai giá trị này từ API công khai `publicBrand`. API không trả các cấu hình `settings` khác.
- Logo lớn có thể được máy chủ tách thành tệp `drive:<id>`; `publicBrand` chỉ giải mã tệp logo đã cấu hình và chỉ trả nếu đúng định dạng ảnh cho phép.
- Sau khi cập nhật logo/tên trên máy chủ, đăng xuất rồi mở lại trang đăng nhập để kiểm tra. Với PWA, tải lại trang sau khi Service Worker nhận cache `balang-v1455-ui`.

### Quy trình nhập dữ liệu thử và xóa về sau
1. Trước khi nhập dữ liệu giả, đăng nhập bằng tài khoản Bí thư và mở **Quản trị & bảo mật → Sao lưu & phục hồi**.
2. Bấm **Bật chế độ thử nghiệm**. Hệ thống lưu mốc ID hiện có của thiết bị/trình duyệt và hiển thị nhãn đỏ “ĐANG BẬT CHẾ ĐỘ THỬ NGHIỆM”.
3. Tạo dữ liệu cần thử như đoàn viên, hoạt động, nhiệm vụ, tin tức, tư liệu, bài thi… Các bản ghi mới lưu từ thiết bị đó được gắn `isTestData: true`. Hãy bật chế độ trên từng thiết bị nếu bạn tạo dữ liệu thử từ nhiều thiết bị.
4. Khi thử xong, bấm **Kiểm tra / dọn dữ liệu thử nghiệm**. Xem kỹ bảng đếm; hệ thống sẽ liệt kê nhóm dữ liệu và số bản ghi dự kiến xóa.
5. Chỉ tiếp tục khi chắc chắn đó là dữ liệu thử; nhập chính xác `XOA DU LIEU THU NGHIEM`. Máy chủ tự tạo bản sao lưu mã hóa trước khi xóa; bản demo cục bộ tải tệp JSON trước khi xóa.

**Các dữ liệu được bảo vệ:** tài khoản đăng nhập (kể cả tài khoản tạo để thử), Passkey, cấu hình và phân quyền, bản sao lưu, nhật ký kiểm toán. Tài khoản thử phải xóa riêng trong **Tài khoản & phân quyền** sau khi xác minh không còn là tài khoản cần dùng. Không có thao tác nào xóa toàn bộ kho dữ liệu.

**Giới hạn nhận diện:** chỉ các bản ghi mới tạo khi chế độ thử nghiệm đang bật, bản ghi có `isDemo: true`, hoặc ID mang dấu `DEMO`/`TEST` được hệ thống tự nhận diện. Dữ liệu nhập trước khi bật chế độ mà không có các dấu này sẽ không tự động bị xóa, vì hệ thống không thể phân biệt an toàn với hồ sơ thật. Hãy sao lưu và rà soát thủ công trước khi xóa nhóm dữ liệu cũ.


## V1456 – Ảnh nền đăng nhập riêng cho điện thoại

V1456 bổ sung ảnh nền dọc cho màn hình đăng nhập điện thoại; màn hình máy tính tiếp tục sử dụng ảnh nền ngang hiện tại. Khi xoay điện thoại hoặc thay đổi kích thước trình duyệt, nền được chọn lại tự động. Ảnh nền điện thoại đã được thêm vào Service Worker với cache `balang-v1456-ui`. Xem `CHANGELOG_V1456.md` và `TEST_V1456.md`.

Khi cập nhật, sao lưu `server/data/` trước; chỉ thay mã nguồn và Service Worker, giữ nguyên kho dữ liệu, `BALANG_DATA_KEY`, `WEBAUTHN_RP_ID`, `WEBAUTHN_ORIGIN`, `BALANG_ALLOWED_ORIGIN` và các biến môi trường đang dùng. Không khởi tạo lại dữ liệu hoặc thay khóa mã hóa. Sau khi triển khai, tải lại trang/PWA hoặc đóng mở lại ứng dụng để nhận cache mới.
