# 🌍 Tour Booking System (Laravel)

## 🚀 Giới thiệu
Đây là hệ thống đặt tour du lịch được xây dựng bằng Laravel.

Người dùng có thể:
- Xem danh sách tour
- Xem chi tiết tour
- Đặt tour theo ngày khởi hành
- Xem giá theo độ tuổi (người lớn, trẻ em, em bé)
- Áp dụng mã khuyến mãi
- Thanh toán tour
- Để lại bình luận và đánh giá sau khi tham gia tour

Admin có thể:
- Quản lý tour
- Quản lý chuyến đi
- Quản lý đặt chỗ
- Quản lý tài khoản 
- Quản lý danh mục
- Quản lý khuyến mãi
- Quản lý hướng dẫn viên
- Quản lý giá vé
- Quản lý danh sách khách

---

## 🛠️ Công nghệ sử dụng
- Laravel 12
- PHP 8
- MySQL
- Bootstrap 5

---

## 📌 Chức năng chính

### 👤 User
- Đăng ký / đăng nhập
- Xem tour
- Đặt tour
- Xem lịch sử đặt chỗ
- Thanh toán tour
- Áp dụng mã khuyến mãi
- Bình luận, đánh giá

### 🔑 Admin
- CRUD Tour
- Quản lý chuyến tour (chuyenTour)
- Quản lý giá (giaTour)
- Xử lý đơn đặt
- CRUD mã khuyến mãi
- CRUD hướng dẫn viên
- CRUD danh mục
- Xử lý chuyển/ghép tour

---

## 🧠 Những gì tôi đã làm

- Xây dựng logic đặt tour theo ngày khởi hành
- Xử lý quan hệ Eloquent (Tour - ChuyenTour - GiaTour)
- Tính giá theo số lượng người
- Xử lý thanh toán online (sandbox MoMo, VNpay)
- Xử lý giảm giá khi áp dụng mã khuyến mãi
- Xử lý bình luận sau khi tham gia tour
- Xử lý trạng thái tour (đã đủ người, chưa đủ người, đã hủy)
---

## ▶️ Cách chạy project

```bash
git clone https://github.com/vunguyen11011101/TourBookingSystem
cd your-repo

composer install
cp .env.example .env
php artisan key:generate

# cấu hình database trong .env

php artisan migrate
php artisan storage:link
php artisan serve
```
