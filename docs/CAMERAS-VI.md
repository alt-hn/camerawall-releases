# Thêm camera vào CameraWall

[Cài đầu ghi](USB-CREATOR-VI.md) · [Thêm camera](CAMERAS-VI.md) · [Ghép đôi iPhone và xem lại](IPHONE-VI.md)

Ảnh chụp dùng dữ liệu mẫu. Khung đỏ đánh dấu nút hoặc ô cần thao tác. Bấm ảnh để xem lớn.

Chọn ONVIF hoặc RTSP thủ công rồi lưu và kiểm tra ghi hình. Hai mục cuối dành cho camera dùng chung tài khoản hoặc còn IP xuất xưởng.

## Tìm và thêm camera bằng ONVIF

Cấp nguồn cho camera và kết nối cùng mạng với đầu ghi. Bật ONVIF trong cài đặt của camera. Một số mẫu cần tạo tài khoản ONVIF riêng có quyền xem video.

### 1. Trên màn hình nhỏ, nhấn Menu

Mở địa chỉ đầu ghi trong trình duyệt. Nếu không thấy thanh bên, nhấn Menu. Nếu đã thấy thanh bên trên máy tính, chuyển sang bước tiếp theo.

![Trên màn hình nhỏ, nhấn Menu](guide/menu-vi.webp)

### 2. Mở mục Camera

Trên trang quản trị đầu ghi, chọn Camera ở thanh bên trái.

![Mở mục Camera](guide/nav-vi.webp)

### 3. Bấm Quét lại

Đợi quét xong. Camera có thể đã được thêm bằng tài khoản đã lưu. Nếu thẻ camera có nút Sửa, kiểm tra trạng thái ghi hình để tránh thêm trùng.

![Bấm Quét lại](guide/scan-vi.webp)

### 4. Chọn đúng camera

Đối chiếu địa chỉ IP rồi bấm Thiết lập camera trên thẻ tương ứng. Nếu biết IP mà không thấy thẻ, bấm Thêm camera rồi giữ lựa chọn ONVIF.

![Chọn đúng camera](guide/found-vi.webp)

### 5. Nhập tài khoản của camera

Đặt tên dễ nhận biết, kiểm tra IP camera rồi nhập tài khoản và mật khẩu ONVIF của chính camera. Giữ kín mật khẩu quản trị đầu ghi.

![Nhập tài khoản của camera](guide/onvif-vi.webp)

### 6. Kiểm tra luồng hình

Bấm Kiểm tra kết nối. Nếu có danh sách kênh, chọn kênh cần ghi. Chờ dòng Đã xác minh luồng video ở luồng chính. Nếu lỗi, kiểm tra IP, tài khoản và quyền xem video.

![Kiểm tra luồng hình](guide/test-vi.webp)

Nếu kiểm tra thành công, bỏ qua RTSP thủ công và đến mục Lưu camera bên dưới.

## Thêm camera bằng địa chỉ RTSP

Dùng cách này nếu đã có đường dẫn luồng hình hoặc camera không hỗ trợ ONVIF. Lấy đường dẫn đầy đủ trong cài đặt camera hoặc tài liệu đúng model của hãng.

### 1. Chọn Camera → Thêm camera

Bấm Thêm camera ở thanh công cụ phía trên. Đặt tên theo vị trí lắp để dễ tìm khi xem lại.

![Chọn Camera → Thêm camera](guide/add-vi.webp)

### 2. Chọn Địa chỉ RTSP thủ công

Trong Cách kết nối, chọn Địa chỉ RTSP thủ công. Dán đường dẫn bắt đầu bằng rtsp:// vào ô Địa chỉ RTSP luồng chính. Nếu chỉ có một luồng, để trống luồng phụ. Đường dẫn trong ảnh chỉ là ví dụ.

![Chọn Địa chỉ RTSP thủ công](guide/manual-vi.webp)

### 3. Bấm Kiểm tra kết nối

Chờ luồng chính được xác minh. Nếu lỗi, kiểm tra cổng RTSP, đường dẫn và thông tin đăng nhập. Chỉ có kết quả thứ hai nếu bạn nhập luồng phụ. Không chia sẻ đường dẫn chứa mật khẩu.

![Bấm Kiểm tra kết nối](guide/test-vi.webp)

## Lưu camera và kiểm tra ghi hình

Dùng các bước này sau khi kiểm tra kết nối ONVIF hoặc RTSP thủ công.

### 1. Bật ghi hình

Trong Ghi hình và nhận diện, tích Bật ghi hình. Chọn Luồng chính để ghi ở độ phân giải gốc. Nếu chỉ cần xem trực tiếp, có thể bỏ tích.

![Bật ghi hình](guide/record-vi.webp)

### 2. Bấm Lưu camera

Bấm nút ở góc dưới bên phải. Nếu nút bị mờ, kiểm tra địa chỉ luồng chính hoặc bấm Kiểm tra kết nối lại với ONVIF.

![Bấm Lưu camera](guide/save-vi.webp)

### 3. Kiểm tra thẻ camera

Kiểm tra cả Ghi hình: Bật và trạng thái Đang ghi hình. Đợi có bản ghi rồi mở Xem lại và phát thử một đoạn để chắc chắn đã lưu được hình.

![Kiểm tra thẻ camera](guide/saved-vi.webp)

## Quét nhiều camera cùng tài khoản ONVIF

Dùng khi muốn thêm cùng lúc nhiều camera. Quét riêng từng nhóm có thông tin đăng nhập khác nhau.

### 1. Mở Tài khoản camera và tùy chọn

Cuộn xuống cuối mục Camera, mở phần này rồi nhập tên đăng nhập và mật khẩu ONVIF dùng chung. Có thể chỉ định địa chỉ thiết bị ONVIF nếu cần.

![Mở Tài khoản camera và tùy chọn](guide/options-vi.webp)

### 2. Chọn chế độ ghi rồi bấm Lưu và quét

Tích ghi hình liên tục cho camera mới nếu cần. Để Chế độ tự động tắt nếu chỉ quét một lần. Bật khi muốn đầu ghi tiếp tục tìm thiết bị mới. Kiểm tra từng thẻ sau khi quét.

![Chọn chế độ ghi rồi bấm Lưu và quét](guide/batch-vi.webp)

## Thiết lập camera còn dùng IP xuất xưởng

Dành cho camera Hikvision và XMEye tương thích trên cùng mạng Ethernet. Thay đổi cấu hình có thể làm gián đoạn kết nối cũ. Chỉ thực hiện khi bạn có quyền quản trị camera.

### 1. Mở Quét và tự động thiết lập

Trong mục Camera, dùng nút này nếu IP mặc định của camera khác lớp mạng hoặc camera cần kích hoạt.

![Mở Quét và tự động thiết lập](guide/auto-vi.webp)

### 2. Chọn cổng mạng Ethernet

Chọn cổng của đầu ghi nối với mạng camera rồi bấm Quét camera. Bước quét chưa thay đổi cài đặt thiết bị.

![Chọn cổng mạng Ethernet](guide/network-vi.webp)

### 3. Đối chiếu địa chỉ MAC

So sánh model và địa chỉ MAC với tem trên camera. Bấm Thiết lập bên cạnh thiết bị khớp.

![Đối chiếu địa chỉ MAC](guide/device-vi.webp)

### 4. Kiểm tra IP đề xuất

Chọn IP chưa sử dụng, cùng lớp mạng với đầu ghi và ngoài dải DHCP của router. Kiểm tra cổng mặc định và tên camera.

![Kiểm tra IP đề xuất](guide/address-vi.webp)

### 5. Nhập thông tin đăng nhập camera

Nhập mật khẩu hiện tại hoặc đặt và xác nhận mật khẩu mới nếu cần kích hoạt. Chọn có ghi hình hay không rồi bấm Khởi tạo, cấu hình và thêm.

![Nhập thông tin đăng nhập camera](guide/init-vi.webp)

### 6. Kiểm tra lần cuối trước khi áp dụng

Kiểm tra MAC, IP cũ và IP mới. Thao tác Xác nhận thiết lập tự động có thể đổi cấu hình mạng hoặc mật khẩu. Giữ cửa sổ mở trong lúc đầu ghi kiểm tra video. Chờ báo thành công rồi kiểm tra thẻ camera.

![Kiểm tra lần cuối trước khi áp dụng](guide/confirm-vi.webp)

[Cài đầu ghi](USB-CREATOR-VI.md) · [Thêm camera](CAMERAS-VI.md) · [Ghép đôi iPhone và xem lại](IPHONE-VI.md)
