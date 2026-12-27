# Sinh nhật Khánh Vy — 25/01/2027

Game 3D web tĩnh, giao diện tiếng Việt. Đã viết đến **Build 6**, chờ chạy thử.

## Chạy thử
Trang dùng ES module nên mở trực tiếp bằng `file://` có thể không chạy. Hãy xem qua GitHub Pages. Cần mạng để tải thư viện từ CDN.

Để prototype chạy, đặt `index.html`, `phone.js`, `happybirthday.m4a` ở thư mục gốc.

## Triển khai GitHub Pages (làm được trên điện thoại, nên dùng trình duyệt)
1. Tạo repository, chọn **Add file → Upload files**, tải các tệp lên rồi **Commit**.
2. Vào **Settings → Pages → Build and deployment**.
3. Source: **Deploy from a branch**; chọn `main`, thư mục `/ (root)`, rồi **Save**.
4. Chờ vài phút và mở địa chỉ hiện trên trang Pages.

Không cần tạo GitHub Actions workflow.

## Tài liệu
- `PROJECT_STATE.md`: hiện trạng và quyết định của dự án.
- `CHANGELOG.md`: lịch sử theo Build.

## Cập nhật bản 6
Giải nén zip, tải toàn bộ lên thư mục gốc của repository (giữ thư mục `assets/`), rồi Settings → Pages → Deploy from a branch → `main`, `/ (root)` → Save. Không cần Workflows. Video dùng MP4 H.264/AAC; tên tệp phân biệt hoa thường.
