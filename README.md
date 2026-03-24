# The Greenmart Vietnam

Website bán hàng sản phẩm xanh xây dựng theo mô hình **MVC thuần PHP**.
Dự án có 2 khu vực chính:

- **Client**: xem sản phẩm, tin tức, giỏ hàng, đặt hàng, liên hệ, FAQ.
- **Admin**: quản lý dashboard, sản phẩm, đơn hàng, tin tức, FAQ, liên hệ và cài đặt website.

---

## 1) Công nghệ sử dụng

- PHP (PDO)
- MySQL
- HTML/CSS/JS
- Mô hình MVC tự xây dựng (không dùng framework)

---

## 2) Cấu trúc thư mục chính

```text
The-Greenmart-Vietnam/
├── index.php                # Front Controller + Router
├── database.sql             # Cấu trúc và dữ liệu mẫu
├── config/
│   └── database.php         # Cấu hình kết nối DB
├── controllers/             # Xử lý request
├── models/                  # Tương tác dữ liệu
├── views/                   # Giao diện client/admin
└── assets/                  # Hình ảnh, uploads
```

---

## 3) Yêu cầu môi trường

- PHP >= 7.4 (khuyến nghị PHP 8.x)
- MySQL >= 5.7 hoặc MariaDB tương đương
- Apache (XAMPP/WAMP) hoặc PHP built-in server

---

## 4) Hướng dẫn cài đặt

### Bước 1: Clone/copy source code

Đặt project vào thư mục web root (ví dụ `htdocs` nếu dùng XAMPP).

### Bước 2: Tạo database

1. Mở phpMyAdmin hoặc MySQL client.
2. Import file `database.sql`.
3. Script sẽ tự tạo database tên **`database`** và dữ liệu mẫu.

### Bước 3: Cấu hình kết nối DB

Mở file `config/database.php` và chỉnh:

- Host
- Username
- Password
- Tên database (mặc định: `database`)

### Bước 4: Chạy project

**Cách A - Apache (khuyên dùng)**

- Truy cập: `http://localhost/The-Greenmart-Vietnam/`

**Cách B - PHP built-in server**

```bash
php -S localhost:8000
```

- Chạy lệnh tại thư mục gốc project, sau đó truy cập: `http://localhost:8000/`

---

## 5) Tài khoản mẫu

Dữ liệu có sẵn trong `database.sql`:

- **Admin**
  - Email: `admin@gmail.com`
  - Mật khẩu: `123456`

- **User**
  - Email: `khach@gmail.com`
  - Mật khẩu: `123456`

---

## 6) Cơ chế định tuyến

Dự án dùng query string với format:

```text
index.php?controller=<ten_controller>&action=<ten_action>
```

Ví dụ:

- Trang chủ: `index.php`
- Đăng nhập: `index.php?controller=auth&action=login`
- Đăng ký: `index.php?controller=auth&action=register`
- Dashboard admin: `index.php?controller=admin&action=dashboard`

---

## 7) Một số lưu ý

- Thư mục upload avatar: `assets/uploads/`
- Router mặc định ở `index.php` với controller mặc định `HomeController`, action mặc định `index`.
- Nếu truy cập route admin mà chưa đăng nhập admin, hệ thống sẽ chuyển về trang đăng nhập.

---

## 8) Tác giả / Nhóm phát triển

Bạn có thể bổ sung thông tin thành viên nhóm tại đây.
