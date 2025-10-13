Đăng ký, Đăng nhập và Thanh toán (Authentication & Checkout) Mô tả người dùng

“Là một khách hàng, tôi muốn có thể đăng ký và đăng nhập tài khoản để lưu thông tin cá nhân, theo dõi đơn hàng, và tiến hành thanh toán (checkout) một cách nhanh chóng, an toàn.”

🧩 Mục tiêu chức năng

Cho phép khách hàng đăng ký tài khoản với email, mật khẩu, thông tin liên hệ.

Cho phép đăng nhập/đăng xuất để sử dụng các tính năng giỏ hàng và đặt hàng.

Khi đã đăng nhập, khách hàng có thể thanh toán đơn hàng với thông tin được tự động điền.

Sau khi thanh toán thành công, hệ thống lưu đơn hàng (Order) vào cơ sở dữ liệu và hiển thị thông báo xác nhận.

🗺️ Luồng hoạt động (Flow)

Người dùng thêm sản phẩm vào giỏ hàng → nhấn Thanh toán.

Nếu chưa đăng nhập, hệ thống chuyển sang trang Đăng nhập/Đăng ký.

Sau khi đăng nhập thành công, chuyển đến trang Thanh toán (Checkout).

Người dùng nhập thông tin giao hàng → nhấn Xác nhận đặt hàng.

Hệ thống lưu dữ liệu vào bảng orders và order_details.

Hiển thị thông báo “Đặt hàng thành công” và gửi email xác nhận (tùy chọn) Route (web.php)
<img width="1014" height="341" alt="image" src="https://github.com/user-attachments/assets/1d9ea0a3-c47a-4364-90e4-69e19744654e" />
CheckoutController (Thanh toán)
<img width="1244" height="899" alt="image" src="https://github.com/user-attachments/assets/466f2d50-e52b-42f8-b5d8-a21977a0d92c" />

