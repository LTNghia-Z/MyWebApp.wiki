# 1. Giới thiệu về PHP

PHP (Hypertext Preprocessor) là một ngôn ngữ lập trình phía máy chủ (server-side scripting language), được thiết kế để xây dựng các ứng dụng web động.

Ban đầu ra mắt năm 1994 bởi Rasmus Lerdorf.

PHP có thể nhúng trực tiếp vào mã HTML.

Được sử dụng rộng rãi nhờ dễ học, miễn phí, mã nguồn mở và có cộng đồng hỗ trợ lớn.

Ngày nay, PHP là nền tảng cho nhiều hệ thống lớn như WordPress, Laravel, Drupal, Joomla, Magento...

# 2. Cú pháp PHP

Mã PHP được đặt trong cặp thẻ:

<?php 
   // code
?>


Biến trong PHP bắt đầu bằng ký hiệu $, ví dụ:

$name = "Nghia";
$age = 21;


In dữ liệu ra màn hình:

echo "Xin chào $name";


PHP không phân biệt chữ hoa và chữ thường với từ khóa (nhưng biến thì phân biệt).

Kết thúc câu lệnh bằng dấu ;.

# 3. Cấu trúc điều khiển trong PHP

PHP hỗ trợ đầy đủ các cấu trúc điều khiển (control structures) như các ngôn ngữ lập trình khác:

Điều kiện (if – else if – else)

if ($age >= 18) {
    echo "Bạn đã trưởng thành";
} else {
    echo "Bạn chưa đủ tuổi";
}


Cấu trúc switch

switch($day) {
    case "Mon": echo "Thứ Hai"; break;
    case "Tue": echo "Thứ Ba"; break;
    default: echo "Ngày khác";
}


Vòng lặp:

for

for ($i = 1; $i <= 5; $i++) {
    echo $i;
}


while và do…while

foreach (chạy qua mảng hoặc danh sách)

# 4. Hàm (Functions) trong PHP

Hàm dùng để gom nhóm các đoạn code tái sử dụng.

Định nghĩa hàm:

function xinChao($ten) {
    return "Xin chào, " . $ten;
}
echo xinChao("Dat");


PHP cũng có nhiều hàm dựng sẵn (built-in functions) như:

Xử lý chuỗi: strlen(), strtoupper(), substr()

Xử lý mảng: array_push(), count()

Xử lý ngày giờ: date(), time()

5. Vai trò của PHP trong phát triển ứng dụng web

PHP là ngôn ngữ server-side phổ biến nhất cho lập trình web động.

Vai trò chính:

Xử lý logic ứng dụng: kiểm tra dữ liệu, điều kiện, xác thực người dùng.

Kết nối cơ sở dữ liệu (MySQL, PostgreSQL, MongoDB...).

Sinh ra HTML động và gửi cho trình duyệt.

Xử lý form: đăng ký, đăng nhập, tìm kiếm.

Xây dựng API và giao tiếp với các hệ thống khác.

Với sự hỗ trợ của framework như Laravel, PHP còn mạnh mẽ hơn nhờ:

Tổ chức code chuẩn MVC.

Bảo mật cao.

Tích hợp nhiều công cụ tiện ích cho phát triển nhanh.