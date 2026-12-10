# MEO TEA — Bài tập tổng hợp môn Xây dựng trang Web (WEB1014)

Website giới thiệu thương hiệu và thực đơn **MEO TEA**, xây dựng bằng **HTML5** và **CSS thuần** (Flexbox, CSS Grid, CSS Variables, `rem`, Media Queries), tối ưu hiển thị trên cả máy tính, máy tính bảng và điện thoại di động.

## Thông tin sinh viên & Dự án

- **Họ và tên:** Tô Đại Hưng
- **MSSV:** PC11863
- **Môn học:** Xây dựng trang Web — WEB1014
- **Repository:** `hwngtran-hwngto-dai/pc11863-web1014-asm`
- **Bản triển khai trực tuyến (Vercel):** `https://pc11863-web1014-asm.vercel.app`

## Công nghệ sử dụng

- **HTML5** (chiếm khoảng `55.3%` mã nguồn trên repo)
- **CSS3 thuần** (chiếm khoảng `44.7%` mã nguồn trên repo):
  - Biến CSS trong `:root` (bảng màu thương hiệu, độ rộng tối đa, hiệu ứng chuyển tiếp)
  - Hệ thống lưới linh hoạt với **Flexbox** và **CSS Grid** (`1fr`, `minmax(...)`, `gap`)
  - Đơn vị `rem` kết hợp `html { font-size: 62.5%; }`
  - Hiệu ứng tương tác (`:hover`, `:focus`, `:active`, `transition`, `transform: translateY(...)` / `scale(...)`)
  - Responsive đa thiết bị với `@media screen and (max-width: ...)`

## Cấu trúc thư mục dự án

```text
pc11863-web1014-asm/
├── css/            # Các tệp định dạng giao diện (common.css và CSS riêng từng trang)
├── html/           # Các trang giao diện (index.html, menu.html, news.html, contact.html)
├── picture/        # Hình ảnh, logo và tư liệu đồ họa của website
├── vercel.json     # Cấu hình triển khai dự án trên Vercel
└── README.md       # Tài liệu giới thiệu và hướng dẫn xem dự án
