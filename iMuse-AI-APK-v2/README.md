# iMuse AI v1.1.3 Unlimited — Android APK (Phát thử & Tải video về máy)

Bản nâng cấp đầy đủ của **iMuse AI Unlimited** cho Android, tích hợp sẵn trình phát thử video 9:16, nhập/phát video MP4 thật và tải trực tiếp về thư mục `Downloads/iMuseAI/`.

## Điểm mới ở bản v1.1.3
- **Phát thử ngay trong Thư viện:** Chạm nút `▶` trên bất kỳ cảnh nào hoặc `Phim ghép` để xem trình phát 9:16 chuyển cảnh tự động (hiển thị đúng ảnh sản phẩm đã chọn), có nút Tạm dừng / Phát lại.
- **Tải video trực tiếp về điện thoại:** Nút `⬇` trên thẻ video và `⬇ Tải về` trong trình phát lưu thẳng vào **`Downloads/iMuseAI/`** qua `AndroidBridge.saveBase64File`.
- **Tải MP4 thật từ `muse.ai`:** `MuseWebActivity` tích hợp `DownloadManager` kèm cookie đăng nhập để tải video từ trang Muse về thư mục `Downloads`, đồng thời nút `📥 Nhập MP4` cho phép phát lại ngay trong app.
- **Không giới hạn video/ngày (`∞`) & Liên kết nhanh Windscribe VPN.**

## Cách build `.apk` trên GitHub
1. Giải nén file ZIP và tải toàn bộ các file/thư mục **bên trong** `iMuse-AI-APK-v2/` lên nhánh **`main`** của repository GitHub.
2. Vào tab **Actions** → **Build iMuse AI Android APK** → chờ 2–3 phút hiện dấu tích xanh.
3. Kéo xuống mục **Artifacts**, tải **`iMuse-AI-v1.1.3-Unlimited-APK`**, giải nén và cài trực tiếp lên điện thoại (cài đè được bản cũ).
