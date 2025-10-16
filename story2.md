User Story II – Laravel Framework Web (Project)
I. Ôn tập kiến thức từ User Story I

Trong PHP thuần, ta đã học các khái niệm cơ bản như:

Cú pháp PHP:
<?php echo "Xin chào"; ?>
II. Áp dụng vào Project Laravel
Laravel tổ chức mã nguồn PHP theo mô hình MVC (Model – View – Controller), giúp code rõ ràng và dễ quản lý hơn.
1. Cú pháp PHP → Blade Template
2. Hàm → Method trong Controller

Các hàm xử lý logic trong PHP được chuyển thành method trong Controller.
public function index() {
    $products = Product::all();
    return view('products.index', compact('products'));
}

3. Vai trò PHP → Tổ chức theo MVC
Thành phần	Nhiệm vụ	Ví dụ
Model (M)	Đại diện cho bảng dữ liệu trong DB	Product ánh xạ bảng products
View (V)	Hiển thị giao diện cho người dùng	resources/views/products/index.blade.php
Controller (C)	Xử lý yêu cầu, gọi Model và trả kết quả về View	ProductController
III. Các bước triển khai trong Project
Bước 1: Tạo Route

File: routes/web.php

use App\Http\Controllers\ProductController;

Route::get('/products', [ProductController::class, 'index']);


→ Khi người dùng truy cập http://localhost/products, Laravel sẽ gọi hàm index() trong ProductController.

Bước 2: Tạo Controller

File: app/Http/Controllers/ProductController.php

<?php

namespace App\Http\Controllers;
use App\Models\Product;

class ProductController extends Controller
{
    public function index() {
        $products = Product::all(); // Lấy dữ liệu từ DB
        return view('products.index', compact('products'));
    }
}

Bước 3: Tạo View (Blade Template)

File: resources/views/products/index.blade.php

<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Danh sách sản phẩm</title>
</head>
<body>
    <h2>Điện thoại & Laptop</h2>
    @foreach($products as $product)
        • {{ $product->name }} - {{ number_format($product->price) }} VND <br>
    @endforeach
</body>
</html>

IV. Phân tích cấu trúc Laravel
Thành phần	Vị trí trong project	Chức năng
Model	app/Models/Product.php	Đại diện cho bảng dữ liệu trong DB, dùng Eloquent ORM để thao tác nhanh gọn
View	resources/views/...	Giao diện hiển thị cho người dùng
Controller	app/Http/Controllers/...	Xử lý yêu cầu từ người dùng, gọi Model và trả về View

Luồng xử lý dữ liệu:

Người dùng truy cập /products

Route điều hướng đến ProductController@index

Controller gọi Product::all() để lấy dữ liệu từ DB

Controller gửi dữ liệu sang View

View hiển thị danh sách sản phẩm ra trình duyệt

V. So sánh PHP thuần và Laravel
PHP thuần	Laravel
echo $name;	{{ $name }}
foreach ($arr as $a)	@foreach($arr as $a)
function myFunc()	public function myFunc() trong Controller
File .php	File .blade.php
Mọi xử lý nằm chung một file	Tách riêng: Route – Controller – Model – View