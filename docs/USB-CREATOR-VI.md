# CameraWall USB Creator 2.0.22

[Cài đầu ghi](USB-CREATOR-VI.md) · [Thêm camera](CAMERAS-VI.md) · [Ghép đôi iPhone và xem lại](IPHONE-VI.md)

**Sao lưu cả hai ổ. Khi tạo bộ cài, USB sẽ bị xóa. Khi cài đầu ghi, ổ đích trên PC sẽ bị xóa. Ngắt các ổ chứa dữ liệu cần giữ trước khi khởi động. Auto là lựa chọn mặc định.**

Dùng PC riêng để thử nghiệm. Chưa xác minh toàn bộ quá trình cài offline trên máy thật.

[Tải USB Creator cho Mac hoặc Windows](https://github.com/alt-hn/camerawall-releases/releases/tag/creator-v2.0.22)

Trong Assets, chọn .zip universal cho macOS 13 trở lên hoặc .exe x64 cho Windows 10/11 có WebView2. Không cần tải thêm ISO.

Ảnh chụp dùng dữ liệu mẫu. Khung đỏ đánh dấu nút hoặc ô cần thao tác. Bấm ảnh để xem lớn.

## Tạo USB cài đặt trên Mac hoặc Windows

PC làm đầu ghi cần CPU Intel hoặc AMD x86-64, UEFI, RAM từ 2 GB và ổ đĩa từ 24 GiB. Chuẩn bị USB từ 4 GB, màn hình và bàn phím cho PC.

### 1. Chọn đúng USB

Dùng máy có Internet. Giải nén tệp .zip trên Mac hoặc mở tệp .exe trên Windows. Cắm USB, bấm Quét lại rồi đối chiếu tên và dung lượng trong ô USB đích.

![Chọn đúng USB](guide/usb-vi.webp)

### 2. Ghi bộ cài

Kiểm tra bản sao lưu trước khi bấm Xóa USB và tạo bộ cài. Toàn bộ dữ liệu trên USB đã chọn sẽ mất. Cấp quyền truy cập đúng ổ và giữ nguyên USB trong lúc tải, ghi và đọc lại.

![Ghi bộ cài](guide/erase-vi.webp)

### 3. Chờ thông báo checksum khớp

Nếu macOS hỏi khởi tạo ổ, chọn Ignore. Nếu Windows hỏi định dạng, chọn Cancel. Chỉ rút USB khi dòng trạng thái dưới cùng báo có thể tháo thiết bị.

![Chờ thông báo checksum khớp](guide/verified-vi.webp)

## Cài đầu ghi và đăng nhập

Các sơ đồ dưới đây dùng đúng nhãn tiếng Anh của bộ cài offline. Tên ổ và IP chỉ là ví dụ. Giữ nguồn điện ổn định. Có thể cài từ USB khi không có Internet.

### 1. Dùng phím mũi tên chọn Manual

Cắm USB vào PC dành làm đầu ghi. Bật máy và mở Boot Menu, chọn dòng UEFI của USB. Ngay khi thấy menu CameraWall, dùng phím mũi tên chọn Manual - choose disk / Disk options rồi nhấn Enter. Sau 5 giây, mặc định Auto sẽ chạy và có thể tự chọn ổ để xóa.

![Sơ đồ bộ cài. Dùng phím mũi tên chọn Manual](guide/boot-vi.webp)

### 2. Đối chiếu ổ đích

Đối chiếu model và dung lượng với ổ đã sao lưu rồi chọn dòng Ready của ổ đó. Nếu thiếu ổ, chọn Rescan disks. Chọn Cancel nếu chưa chắc chắn.

![Sơ đồ bộ cài. Đối chiếu ổ đích](guide/disk-vi.webp)

### 3. Chọn Install CameraWall

Kiểm tra lại tên ổ ở đầu màn hình. Chọn Install CameraWall để cài mới. Bỏ qua Clean disk và Format a partition vì đây là các lệnh xóa dữ liệu riêng.

![Sơ đồ bộ cài. Chọn Install CameraWall](guide/install-vi.webp)

### 4. Chỉ xác nhận khi đúng ổ

Confirm sẽ xóa toàn bộ ổ đã chọn, gồm hệ điều hành và tệp cũ. Nếu có sai khác, chọn Back. Chờ cài đặt hoàn tất rồi mới rút USB.

![Sơ đồ bộ cài. Chỉ xác nhận khi đúng ổ](guide/confirm-disk-vi.webp)

### 5. Tìm địa chỉ web và mật khẩu quản trị

Cắm dây mạng từ đầu ghi tới router rồi khởi động lại từ ổ vừa cài. Tìm dòng Boot check: PASS. Trên máy khác cùng mạng nội bộ tin cậy, mở địa chỉ sau CameraWall READY. Dùng mật khẩu ở dòng CameraWall initial web password. Dòng Linux user dành cho hệ điều hành.

![Sơ đồ bộ cài. Tìm địa chỉ web và mật khẩu quản trị](guide/ready-vi.webp)

### 6. Đăng nhập với vai trò Quản trị viên

Chọn Quản trị viên, nhập mật khẩu web rồi bấm Đăng nhập. Nếu trang không mở, kiểm tra dây mạng, địa chỉ IP trên PC và xem hai thiết bị đã cùng mạng chưa.

![Đăng nhập với vai trò Quản trị viên](guide/login-vi.webp)

**[Tiếp theo → Thêm camera](CAMERAS-VI.md)**

<!-- technical -->

<details>

<summary>Thông số kỹ thuật, tùy chọn ổ đĩa và khôi phục khi lỗi</summary>

USB Creator kiểm tra bản CameraWall công khai mới nhất trên GitHub mỗi lần tạo USB,
lấy backend và renderer HDMI cùng phiên bản rồi kiểm SHA-256. Cache chỉ được
dùng khi khớp gói đã chọn. Nếu không xác định được bản mới nhất, app dừng.
Sau khi cài, vào **Settings → Local display** và chọn **Hybrid** hoặc **Display**
để bật màn hình HDMI.

## Tạo USB

1. Mở app đúng hệ điều hành: Mac Apple Silicon, Mac Intel hoặc Windows x64.
   App Go biên dịch sẵn, không cần Python, Rufus hoặc Etcher.
   Mac cần macOS 13 trở lên; Windows 10/11 cần WebView2 runtime. Máy tạo USB cần Internet.
2. Cắm USB **tối thiểu 2 GiB thực** (khuyến nghị 4 GB trở lên), bấm **Quét lại**,
   chọn đúng tên và dung lượng. Ổ hệ thống/boot của máy tạo USB bị loại trừ.
3. Bấm **Xóa USB và tạo bộ cài**. Toàn bộ dữ liệu trên USB được chọn sẽ mất.
   Trên Mac, app xin quyền cho đúng USB trước khi tải; cho phép truy cập ổ rời
   khi macOS hỏi. App tải, kiểm checksum, ghép bộ cài cục bộ rồi ghi trực tiếp.
   Windows xin quyền quản trị trước khi khóa volume và ghi.
4. Giữ USB cắm nguyên tới khi app đọc lại vùng image và báo checksum khớp.
   Windows có thể đề nghị format phân vùng không nhận diện được: chọn Cancel.
   macOS có thể báo “disk not readable”: chọn Ignore, không Initialize.

Dữ liệu tải lần đầu khoảng **1,1 GiB**, ảnh USB tạo cục bộ khoảng **1,15 GiB**;
đây là bộ cài đầy đủ cho offline, không phải dung lượng của app Creator.
Nên để trống ít nhất 4 GiB trên máy tạo USB cho cache và file tạm. Lần sau app
kiểm tra/tái sử dụng cache, nối tiếp file tải dở. Không tự bỏ qua checksum.

## Cắm vào máy CameraWall

- Đích cài là **Intel/AMD x86-64 UEFI**, tối thiểu 2 GB RAM. Mac Apple Silicon
  có thể tạo USB nhưng không phải đích cài hệ điều hành này. Secure Boot chưa
  được kiểm chứng; dùng UEFI, tắt Secure Boot và ưu tiên boot USB trong firmware.
- **Không cần Internet hoặc Ethernet trong quá trình cài.** USB chứa Debian,
  FFmpeg/Python, CameraWall và toàn bộ wheel/model AI cần thiết.
- Mặc định **Auto - install CameraWall** để tự chọn ổ từ 24 GiB, ưu tiên SSD/NVMe nội bộ rồi HDD nội bộ,
  sau đó mới đến ổ ngoài. Cùng loại thì chọn ổ nhỏ nhất,
  với 10 giây để hủy. Setup tự xử lý mount, swap và cờ chỉ đọc của ổ đích; Auto tự thử lại trên ổ đó nếu còn lỗi. Manual có nút **Retry this disk**.
- Chọn **Manual - choose disk / Disk options** và chọn đúng ổ đích
  theo tên, loại ổ và dung lượng. Chọn **Install CameraWall → Confirm** để cài
  mới và xóa dữ liệu trên ổ đó. Nếu ổ bị khóa hoặc không thể ghi, setup dừng.
- Ngay màn hình ổ đã chọn, **Clean disk - delete ALL partitions** xóa bảng phân vùng và boot
  record cũ của ổ đã chọn. **Format a partition (ext4)** chỉ format phân vùng
  đã chọn. Cả hai đều yêu cầu xác nhận riêng và giữ nguyên ổ đã chọn khi xong.
  USB cài được bảo vệ. Khi cài đặt gặp lỗi, hộp thoại tự hiện lỗi gói hoặc ổ đĩa tìm được và toàn bộ nhật ký hiện có. Cuộn để xem các dòng trước đó. Các dòng có dấu hiệu chứa thông tin đăng nhập được che. Có thể dùng mục
  **Manual - text console** nếu giao diện đồ họa không hiển thị tốt.
- Setup kiểm tra phân vùng hệ thống và EFI cùng nằm trên ổ đã chọn. Sau khi
  cài xong, rút USB. GRUB trên ổ vừa cài khởi động thẳng vào Debian để chạy CameraWall. Nếu firmware vẫn ưu tiên ổ cũ, chọn ổ vừa cài trong
  UEFI Boot Menu và đưa lên đầu trong Boot Order. Mục **Recovery - boot
  detected CameraWall** trên USB chỉ chạy khi chọn thủ công.
- Màn hình hiện READY và mật khẩu. Cắm Ethernet có DHCP để nhận IP và dùng UI
  CameraWall từ một máy khác trong LAN. Internet chỉ cần khi kiểm tra/tải update.
- Khi màn hình hiện `Boot check: pending`, tắt máy, rút USB cài rồi bật lại.
  Màn hình hiện `Boot check: PASS` khi Debian đã khởi động qua UEFI với phân
  vùng hệ thống và EFI trên cùng ổ, không qua GRUB của USB cài. Nếu firmware
  báo không tìm thấy hệ điều hành, cắm lại USB để vào bản đã cài và kiểm tra
  thứ tự boot UEFI.

</details>

## Cập nhật về sau

Dùng phần cập nhật trong UI CameraWall; cập nhật app thông thường không cần tạo
lại USB. Chế độ tự động mặc định Off, timer vẫn sẵn sàng cho lựa chọn trong UI.
Profile backend root nằm riêng trong systemd drop-in, giữ qua cập nhật thay unit.
Tính năng quản trị mới phải được triển khai trong CameraWall thì mới có UI dùng;
root không tự tạo giao diện cho mọi lệnh hệ điều hành. Media service vẫn có user riêng.

Các gói Debian và AI vẫn được ghim SHA-256. **Chế độ cài online riêng để
bổ sung sau**; bản Creator này mặc định offline và không tự fallback sang mạng.
Các ISO `usb-v*` cũ là luồng Internet installer riêng, không phải đầu vào Creator.

## Phạm vi phát hành

Các gói .app/.exe kèm runtime, nguồn và workflow build công khai. Xem
[kiểm chứng Creator](USB-CREATOR-2-VALIDATION.md) để phân biệt kiểm tra VM, build
native và USB vật lý. Lần flash do chủ thiết bị chạy trên DataTraveler 3.0 đã
qua cả ghi và đọc lại checksum; cài hoàn chỉnh trên máy đích vẫn cần kiểm chứng.

Gói macOS 2.0.1 trên GitHub chưa được Apple notarize. Bản Windows 2.0.0 chưa có chữ ký Authenticode.

## Theo dõi tiến độ

Giao diện có bảy giai đoạn riêng. Mỗi file hiển thị dung lượng, tiến độ và trạng
thái tải/cache/checksum; thao tác có nhật ký, tốc độ và thời gian đã chạy. Phần trăm
chỉ hiển thị khi biết tổng dữ liệu; hộp thoại hệ điều hành và metadata không có tổng
sẽ hiện trạng thái chờ. Có thể dừng chuẩn bị và thử lại từ cache; không dừng giữa lúc
ghi/đọc lại USB. Windows xin quyền sau khi chuẩn bị, ngay trước khi ghi.

## Ngôn ngữ

App tự chọn VI khi ngôn ngữ chính của máy là tiếng Việt, EN cho các ngôn ngữ khác.
Đổi EN/VI ở góc trên; lựa chọn được lưu cho lần mở sau. Không đổi ngôn ngữ bộ cài Debian.

## Bổ sung HDD helper cho máy đã cài

Không cần cài lại Debian. Dùng gói backend Linux amd64 có cùng phiên bản với
kết quả của `/opt/camerawall/bin/camerawall --version`. Kiểm SHA-256 từ GitHub
Releases, giải nén gói và chép script `usb/install-host-runtime.sh` vào máy.
Trên máy CameraWall, chạy (thay đường dẫn bằng thư mục đã giải nén):

```sh
sudo bash install-host-runtime.sh /path/to/extracted/camerawall_VERSION_linux_amd64
sudo systemctl daemon-reload
sudo systemctl restart camerawall-host.service camerawall.service
sudo curl --fail --unix-socket /run/camerawall-host/control.sock http://host/status
```

Sau đó mở lại **Settings → Storage**. Các lệnh này cài dịch vụ và đọc trạng
thái, không chọn, format hay di chuyển HDD. Nếu hệ thống đã có lịch sử ghi
hình, việc chuyển sang HDD khác cần quy trình di chuyển riêng.
