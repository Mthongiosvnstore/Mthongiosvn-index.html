# Mthongiosvn – Cyber Phantom Liquid Glass Bio

Website tĩnh dùng HTML/CSS/JavaScript thuần. Toàn bộ giao diện và mã JavaScript nằm trong `index.html`, không cần cài thư viện hoặc chạy build.

## Chạy thử trên máy
Mở trực tiếp `index.html` bằng trình duyệt.

## Đưa website lên GitHub Pages
1. Giải nén ZIP.
2. Tạo một repository mới trên GitHub.
3. Upload `index.html`, `.nojekyll` và `README.md` lên thư mục gốc của repository.
4. Vào **Settings → Pages**.
5. Trong **Build and deployment**, chọn **Deploy from a branch**.
6. Chọn branch `main`, folder `/ (root)`, rồi nhấn **Save**.
7. Chờ GitHub Pages triển khai và mở đường dẫn website được GitHub cung cấp.

## Lưu ý
- Đây là website tĩnh; dữ liệu quản trị được lưu trong `localStorage` của trình duyệt, không đồng bộ giữa thiết bị.
- Đăng nhập quản trị được kiểm tra ở phía trình duyệt trong mã nguồn. Không dùng cơ chế này để bảo vệ dữ liệu bí mật hoặc chức năng nhạy cảm trên website công khai.
- Nếu chỉnh sửa file, giữ tên trang chính là `index.html` để GitHub Pages tự nhận diện.
