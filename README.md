# Lab 8 – Gửi email bằng PHPMailer (Gmail SMTP)

| Bài | File | Nội dung |
|---|---|---|
| 1 | `bai1.php` | Gửi email cố định tới một địa chỉ cho trước |
| 2 | `index.php` + `mail.php` | Form nhập email, tiêu đề, nội dung (CKEditor), file đính kèm |
| 3 | `bai3.php` + `database.sql` | Gửi cho nhiều địa chỉ: nhập tay (cách nhau dấu phẩy) hoặc chọn từ CSDL MySQL |

## Cài đặt
1. Copy thư mục vào `C:\xampp\htdocs\lab_8`.
2. Copy `secret.example.php` thành `secret.php`, điền Gmail và **mật khẩu ứng dụng** (Google Account → Bảo mật → Xác minh 2 bước → Mật khẩu ứng dụng).
3. Import `database.sql` vào MySQL (phpMyAdmin → Import).
4. Mở `http://localhost/lab_8/index.php` (thêm `:8080` nếu Apache chạy cổng 8080).

Thư viện: [PHPMailer](https://github.com/PHPMailer/PHPMailer) (thư mục `PHPMailer-master`).
