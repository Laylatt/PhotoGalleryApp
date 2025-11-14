# 📸 Photo Gallery App

Ứng dụng `Photo Gallery` là một ứng dụng đơn giản dùng để chụp và quản lý ảnh cục bộ, được xây dựng bằng Flutter. Ứng dụng hỗ trợ chụp ảnh bằng camera, chọn ảnh từ thư viện, lưu ảnh vào bộ nhớ ứng dụng và hiển thị theo dạng lưới.

## 👨‍💻 Tác giả
    TRẦN THỊ MỸ LINH - 22GIT - 2IT155

## ✨ Tính năng chính

- 📷 Chụp ảnh bằng camera
- 🖼️ Chọn ảnh từ thư viện (gallery)
- ➕ Thêm nhiều ảnh vào gallery trong ứng dụng
- 🔒 Yêu cầu và quản lý quyền (camera, photos)
- 🧩 Hiển thị ảnh dưới dạng `GridView` với xử lý lỗi khi load ảnh
- ⚡ Hoạt động offline (lưu ảnh cục bộ)

---

## 🛠️ Công nghệ & dependencies chính

- **Flutter** — UI framework
- **Dart** — Ngôn ngữ lập trình
- **image_picker** — Chọn ảnh từ camera / gallery
- **permission_handler** — Yêu cầu quyền cho camera / photos

Phiên bản cụ thể được khai báo trong `pubspec.yaml` của dự án.

---

## 📦 Hướng dẫn cài đặt & chạy

1. Clone repository và chuyển vào thư mục `photogallery`:

```
git clone <repo-url>
cd photogallery
```

2. Cài đặt dependencies:

```
flutter pub get
```

3. Chạy ứng dụng (ví dụ trên Chrome hoặc thiết bị thực):

- Trên web (Chrome):
```
flutter run -d chrome
```

- Trên thiết bị Android/iOS:
```
flutter run
```

Lưu ý: Trên máy thật (Android/iOS) cần cấp quyền camera và truy cập ảnh. Trên Web, `image_picker` có thể có giới hạn — kiểm tra console nếu không hoạt động.

---

## 📂 Cấu trúc thư mục chính

```
photogallery/
├─ lib/
│  ├─ main.dart            # Entry point
│  ├─ pages/
│  │  └─ gallery_page.dart # Trang chính quản lý ảnh
│  └─ widgets/             # Các widget tái sử dụng (nếu có)
├─ android/                # Android project
├─ ios/                    # iOS project
├─ pubspec.yaml            # Dependencies
└─ README.md               # File này
```

---

## ✅ Cách sử dụng (người dùng)

- Mở app → nếu chưa có ảnh sẽ thấy thông báo `No photos yet`.
- Nhấn biểu tượng camera để chụp ảnh.
- Nhấn biểu tượng thư viện để chọn ảnh từ gallery.
- Ảnh sẽ hiển thị trong lưới; nhấn giữ (nếu có tính năng xoá) để xoá ảnh.

---

## 🐛 Khắc phục sự cố thường gặp

- Ứng dụng không hiện ảnh / crash khi load ảnh:
	- Kiểm tra `errorBuilder` của `Image.file` đã được xử lý (trong mã có `errorBuilder` để hiển thị placeholder khi lỗi).
	- Trên web: `image_picker` có giới hạn — thử trên thiết bị thật.

- Quyền (camera/photos) không được cấp:
	- Trên Android: kiểm tra `AndroidManifest.xml` và cấp quyền runtime.
	- Trên iOS: kiểm tra `Info.plist` (NSCameraUsageDescription, NSPhotoLibraryUsageDescription).

- Lỗi layout / ảnh tràn giao diện:
	- Dùng `ClipRRect` hoặc bọc `Image` trong một `Container`/`AspectRatio` để đảm bảo kích thước rõ ràng.

---

## 📸 UI for app
 lib/asset

