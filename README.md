# 📚 Thư Viện Số (`lib©`)

Ứng dụng web thư viện số giúp người dùng khám phá, tìm kiếm, đọc trực tuyến, tải xuống và chia sẻ tài liệu/sách điện tử. Dự án được xây dựng bằng **HTML/CSS/Vanilla JavaScript (ES Modules)** kết hợp với **Supabase** làm nền tảng Backend-as-a-Service.

---

## ✨ Tính năng chính

- **Trang chủ giới thiệu (`index.html`):** Giao diện cuộn từng trang (scroll-snap) mượt mà với `fullPage.js`, điều hướng nhanh và đồng bộ trạng thái đăng nhập.
- **Xác thực & Bảo mật tài khoản (`pages/auth.html`, `pages/reset-password.html`):**
  - Đăng ký, đăng nhập, quên mật khẩu qua Supabase Auth.
  - Bảo vệ trang nội bộ bằng kiểm tra phiên đăng nhập (`getSession`).
  - Đổi email xác thực qua mã OTP.
- **Khám phá & Tìm kiếm tài liệu (`pages/dashboard.html`, `pages/all-books.html`, `pages/recently-added.html`, `pages/advance-search.html`):**
  - Carousel sách nổi bật và danh sách sách mới cập nhật.
  - Thống kê thể loại phổ biến và tài liệu xem nhiều nhất thông qua PostgreSQL RPC.
  - Tìm kiếm nâng cao hỗ trợ `debounce`, lọc theo trường dữ liệu, sắp xếp (ngày đăng, lượt xem, tiêu đề) và phân trang.
- **Chi tiết sách & Tương tác (`pages/book.html`):**
  - Xem thông tin chi tiết, đọc trực tuyến hoặc tải tệp đính kèm từ Supabase Storage.
  - Tự động ghi nhận lượt xem, lượt tải, lịch sử đọc gần đây (`sidebar-history.js`) và thêm/xóa danh sách yêu thích.
  - Giao diện đánh giá sao và bình luận (`reviews.js`).
- **Trang cá nhân & Quản lý tài liệu (`pages/profile.html`):**
  - Cập nhật thông tin cá nhân, cắt ảnh đại diện và ảnh bìa trực tiếp bằng `Croppie.js`.
  - Đăng tải tài liệu mới, xem danh sách sách đã đăng, xóa tài liệu (đồng bộ xóa tệp trên Storage và bản ghi Database).
- **Trải nghiệm người dùng (UI/UX):**
  - Hỗ trợ chế độ Sáng / Tối (`Dark / Light Mode`) lưu qua `localStorage`.
  - Hỗ trợ song ngữ **Tiếng Việt / Tiếng Anh** (`js/app-ui.js`).

---

## 🛠️ Công nghệ sử dụng

- **Frontend:** HTML5, CSS3, JavaScript (ES6+ Modules)
- **UI Framework & Libraries:**
  - [Bootstrap 5.3](https://getbootstrap.com/)
  - [Font Awesome 6](https://fontawesome.com/)
  - [fullPage.js](https://alvarotrigo.com/fullPage/)
  - [Croppie.js](https://foliotek.github.io/Croppie/)
- **Backend & Services:**
  - [Supabase](https://supabase.com/) (Auth, PostgreSQL Database, RPC Functions, Storage)

---

## 📁 Cấu trúc thư mục

```text
Library/
├── assets/
│   ├── css/                # Các file stylesheet cho từng trang & section
│   └── images/             # Hình ảnh minh họa, ảnh bìa sách mặc định
├── components/
│   ├── sidebar.html        # Thanh điều hướng bên trái dùng chung
│   └── topbar.html         # Thanh tìm kiếm & menu người dùng dùng chung
├── js/
│   ├── supabase-client.js  # Khởi tạo Supabase client
│   ├── auth.js             # Xử lý đăng nhập, đăng ký, quên mật khẩu
│   ├── dashboard.js        # Logic phiên đăng nhập, thống kê RPC, yêu thích, lịch sử đọc
│   ├── dashboard-main.js   # Tải dữ liệu trang Dashboard
│   ├── all-books.js        # Hiển thị toàn bộ sách & phân trang
│   ├── advance-search.js   # Tìm kiếm nâng cao, lọc & sắp xếp
│   ├── recently-added.js   # Danh sách sách mới thêm
│   ├── book-details.js     # Chi tiết sách, đọc/tải file từ Storage
│   ├── profile.js          # Hồ sơ cá nhân, Croppie, upload/xóa tài liệu, OTP
│   ├── reviews.js          # Đánh giá sao & bình luận
│   ├── sidebar-history.js  # Hiển thị lịch sử đọc trên sidebar
│   ├── app-ui.js           # Dark/Light mode & đa ngôn ngữ (VI/EN)
│   └── main.js             # Khởi tạo fullPage.js & điều hướng trang chủ
├── pages/                  # Các trang HTML chức năng
├── index.html              # Trang chủ
└── LICENSE                 # GNU General Public License v3.0
```

---

## 🚀 Hướng dẫn chạy dự án ở Local

Do dự án sử dụng **ES Modules** (`import/export`) và đường dẫn tuyệt đối (ví dụ `/assets/...`, `/pages/...`), bạn cần chạy qua một HTTP server tại thư mục gốc thay vì mở trực tiếp file HTML.

### 1. Clone repository
```bash
git clone <url-repository-cua-ban>
cd Library
```

### 2. Cấu hình Supabase
Kiểm tra file [`js/supabase-client.js`](js/supabase-client.js) và cập nhật `supabaseUrl` cùng `supabaseAnonKey` tương ứng với project Supabase của bạn (nếu tự triển khai backend riêng):
```js
const supabaseUrl = 'YOUR_SUPABASE_URL';
const supabaseAnonKey = 'YOUR_SUPABASE_ANON_KEY';
```
Đảm bảo trên Supabase đã cấu hình:
- Các bảng: `users`, `documents`, `attachments`, `favorites`, lịch sử đọc.
- Bucket Storage: `sach-files`.
- Các hàm RPC: `get_popular_authors`, `get_popular_categories`, `get_most_viewed_documents`, `increment_document_metric`.

### 3. Khởi chạy Local Server
Bạn có thể dùng **Live Server** trên VS Code hoặc chạy lệnh sau tại thư mục gốc:
```bash
# Sử dụng Node.js
npx serve .

# Hoặc sử dụng Python
python -m http.server 5500
```
Sau đó mở trình duyệt tại `http://localhost:5500` (hoặc cổng tương ứng).

---

## 📄 Giấy phép

Dự án được phát hành theo giấy phép **GNU General Public License v3.0** — xem chi tiết tại file [LICENSE](LICENSE).
