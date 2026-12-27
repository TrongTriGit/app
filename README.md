# Sony Media Transfer — Android starter 0.1.0

## Mục tiêu
Ứng dụng Android cho Sony A6400: kết nối Wi-Fi, duyệt/lọc ảnh-video theo ngày,
chọn file và sao lưu lên Google Drive cá nhân/thư mục chia sẻ hoặc bộ nhớ cục bộ.

## Trạng thái hiện tại
Đây là **bộ khung khởi đầu giao diện Android Studio**, chưa phải bản app hoàn chỉnh.
Dashboard và các tab mẫu đã có; kết nối Sony, Drive OAuth/API, duyệt file thật,
transfer queue và USB OTG chưa được triển khai.

## Mở dự án
1. Giải nén ZIP.
2. Mở thư mục `SonyMediaTransfer` bằng Android Studio (bản hỗ trợ AGP 8.7.x).
3. Cài Android SDK 35 và JDK 17.
4. Sync Gradle, sau đó chạy trên điện thoại Android.

## Kiến trúc dự kiến
- `camera/`: QR parsing, Wi-Fi network handoff, Sony PTP/Camera Remote Command adapter.
- `media/`: media model, metadata, filters, date grouping, selection.
- `drive/`: Google OAuth, My Drive, shared folders, create folder, resumable upload.
- `storage/`: Android Storage Access Framework, USB/OTG destination.
- `transfer/`: queue, retry, pause/resume, checksum, history.
- `data/`: Room database, DataStore preferences.
- `ui/`: Compose screens and view models.

## Kỹ thuật Sony cần xác minh trên thiết bị thật
Không được giả định QR/SSID/password đồng nghĩa có thể duyệt toàn bộ thẻ SD.
Cần kiểm thử Camera Remote Command / PTP qua Wi-Fi với ILCE-6400:
1. QR payload và kết nối Wi-Fi Android.
2. PTP session / device info.
3. Storage IDs và object listing.
4. Thumbnail/metadata.
5. Download nguyên bản JPEG, RAW, MP4/XAVC S.
6. So sánh hash/kích thước file sau truyền.

Nếu A6400 chỉ cung cấp luồng Send to Smartphone cho một loại dữ liệu,
UI phải thể hiện đúng giới hạn; không được báo sao lưu RAW/video gốc thành công.

## Google Drive
Cần tạo OAuth client cho Android, cấu hình package name và SHA-1.
Chọn scope tối thiểu phù hợp; `drive.file` thuận tiện cho file do app tạo hoặc
file người dùng mở/chọn qua picker, nhưng không mặc nhiên cho phép liệt kê mọi
thư mục Drive đã chia sẻ. Phải kiểm thử quyền truy cập thư mục chia sẻ thực tế.
