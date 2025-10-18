# Module 2 : Building Web Applications with Laravel
**Nội dung bao gồm Routing, Controllers, Views, Database Migrations, Eloquent ORM, Middleware, Authentication, và Blade Templating System**
# User Story 5 : Routing in Laravel
## Nội dung chính:
- Route : Định nghĩa đường dẫn URL và liên kết nó với hành động xử lý (callback hoặc controller method).

Cho phép xử lý yêu cầu theo GET, POST, và các phương thức HTTP khác → tùy ý trong thiết kế ứng dụng.

Giúp xây dựng các ứng dụng theo mô hình MVC một cách rõ ràng và có cấu trúc.

**Trong khóa học, ta sẽ học cách:**
- Định nghĩa route đơn giản (closure hoặc view).

- Truyền tham số động vào route.

- Gắn route với phương thức controller.

- Tạo route có tên để thuận tiện khi generate URL.

# User Story 6 : Controllers in Laravel
**Nội dung chính :**
- Giải thích Controller là gì trong Laravel và vị trí của nó trong luồng xử lý request.

- Cách tổ chức Controller để xử lý nhiều hành động (multi-action) hoặc hướng RESTful (resource controller) — giúp ứng dụng rõ ràng và dễ bảo trì.

- Controller xử lý request đầu vào, thực thi logic nghiệp vụ (gọi model hoặc service), rồi trả về view hoặc dữ liệu khác (như JSON hoặc redirect).

- Thói quen tốt: giữ controller nhẹ (thin controller), tách logic phức tạp ra service hoặc lớp chuyên biệt để dễ test và bảo trì.

- Sự tích hợp với middleware, authorization, và form validation — Controllers thường sử dụng các thành phần này để xử lý request một cách an toàn và có kiểm soát.
# User Story 7 : Views in Laravel
**Nội dung chính**
- View là nơi trình bày dữ liệu với người dùng — thường là file Blade (template engine của Laravel).

- Controller gọi view, truyền dữ liệu từ backend (Controller) tới giao diện client.

- Vai trò quan trọng của Blade trong việc tạo giao diện dễ tái sử dụng và có cấu trúc — như kế thừa layout, sử dụng directive, và in biến an toàn.
<img width="1906" height="920" alt="image" src="https://github.com/user-attachments/assets/2ac22a7c-497d-4368-973a-aea61bf93b3c" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/99daf977-383a-499c-b9ee-7b409adca880" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3bd68b0d-1c7a-4341-a689-36356fd15aa3" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fa84b242-59cd-4174-a6ae-c5e8d682b707" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bdad4e40-b0b8-4449-95f1-414a00ebe593" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/216b8853-bbcf-46db-b5f9-32b86689bae9" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/dea08566-2a7b-4211-8c63-efb3ac6114d9" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/73f0dd18-c46c-48ff-86f2-d7e860faed8f" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4a611f54-34dd-48a1-af91-db7abafaf544" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e8478fbf-5ab5-4b4f-bea7-4d95e8a0bc8b" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/996d2227-42b3-4a0e-8594-b7f07e18cd27" />



