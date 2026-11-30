# Build APK Android từ file HTML qua GitHub Actions (Capacitor)

Bộ khung này giúp đóng gói file HTML của bạn thành file cài đặt Android (`.apk`) hoàn toàn tự động trên máy chủ GitHub mà không cần cài Android Studio trên máy cá nhân.

## Cấu trúc thư mục cần có trên GitHub
- `www/index.html` : **File HTML ứng dụng của bạn** (đổi tên file HTML của bạn thành `index.html` và đặt vào thư mục `www/`).
- `package.json` : Khai báo thư viện Capacitor.
- `capacitor.config.json` : Cấu hình App ID (`com.hieuwill.salonh2`), tên app (`Salon H2`) và thư mục `www`.
- `.github/workflows/build-apk.yml` : Quy trình tự động cài môi trường Node/Java/Android SDK và xuất file `app-debug.apk`.

## Các bước thực hiện
1. Tạo 1 repository mới trên GitHub (ví dụ `salon-h2-apk`).
2. Tải toàn bộ các tệp trong gói này lên nhánh `main` của repository.
3. Vào thư mục `www/`, xóa file `index.html` mẫu và tải file HTML ứng dụng của bạn lên với tên đúng là `index.html`.
4. Vào tab **Actions** trên GitHub -> chọn workflow **Build Android APK (Salon H2)** -> bấm **Run workflow** (hoặc chờ tự chạy khi push lên `main`).
5. Sau khi chạy xong (dấu tích xanh), kéo xuống mục **Artifacts**, tải `Salon-H2-debug-apk.zip`, giải nén sẽ được file `app-debug.apk` để cài lên điện thoại/máy tính bảng Android.
