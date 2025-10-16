III.	User story III

Migration Model Table
Migration là cách quản lý thay đổi cấu trúc cơ sở dữ liệu (tạo bảng, thêm cột, đổi tên, xoá...).
Để theo dõi lịch sử migration, framework thường dùng một bảng đặc biệt trong database, gọi là migration table hoặc schema migrations table.
Bảng này không chứa dữ liệu nghiệp vụ, mà chỉ lưu metadata về việc DB đã chạy migration nào rồi, giúp framework:
Biết cần chạy migration nào tiếp theo.
Tránh chạy lại migration đã áp dụng.
Đồng bộ code và database.
Code
Tạo file migration:
php artisan make:migration create_migrations_table

