# Nhà sách Mão · Bản B xanh rêu (demo)

Trang tĩnh (HTML, ảnh, video), chạy trực tiếp trên GitHub Pages.
Tên miền: **sachmaogreen.mauwebdemo.com** (đã khai báo trong file `CNAME`).

## Cấu trúc

- `index.html`: toàn bộ trang (giao diện, nội dung, giỏ sách mô phỏng)
- `img/`: ảnh dùng trên trang
- `video/`: 2 video "Những ngày làm sách" và "Một vòng căn gác cũ"
- `CNAME`: tên miền riêng cho GitHub Pages
- `.nojekyll`: để GitHub Pages phục vụ nguyên trạng các file

## Đưa lên GitHub Pages

1. Tạo repo mới, ví dụ `nha-sach-mao-green`, để chế độ Public.
2. Tải toàn bộ nội dung thư mục này lên nhánh `main`, ở thư mục gốc của repo
   (index.html phải nằm ngay ở gốc, không nằm trong thư mục con).
3. Vào **Settings → Pages**:
   - Source: Deploy from a branch → `main` / `(root)` → Save.
   - Custom domain: `sachmaogreen.mauwebdemo.com` → Save.
4. Ở nơi quản lý DNS của tên miền `mauwebdemo.com`, thêm một bản ghi:

   | Loại  | Tên (Host)     | Giá trị                          |
   |-------|----------------|----------------------------------|
   | CNAME | `sachmaogreen` | `<tên-tài-khoản-github>.github.io` |

   Ví dụ tài khoản `marketingvualop-oss` thì giá trị là `marketingvualop-oss.github.io`.
5. Đợi DNS cập nhật (thường vài phút, có khi đến vài giờ), quay lại **Settings → Pages**
   và bật **Enforce HTTPS** khi ô này mở.

## Ghi chú

- Đây là bản demo: giỏ hàng, đặt sách, form tìm sách và bức tường ký ức chỉ lưu trên
  trình duyệt của người xem, chưa gửi đi đâu.
- Mỗi file nằm dưới giới hạn 100 MB của GitHub (video lớn nhất khoảng 13 MB).
