## User Story 8 :
# Model
- Model là một class đại diện cho một bảng (table) trong cơ sở dữ liệu.

- Mỗi đối tượng (instance) của model tương ứng với một dòng (record/row) trong bảng.

- Laravel sử dụng Eloquent ORM để ánh xạ (mapping) model ↔ bảng dữ liệu.
ví dụ:
code
```
class Customer extends Model
{
    protected $fillable = ['name','email','phone','address'];
}
```
# Migration: quản lý cấu trúc database theo dạng version (giống Git cho database).

Eloquent ORM: làm việc với dữ liệu theo hướng đối tượng thay vì viết nhiều câu SQL.

### Khái niệm: Migration cho phép bạn định nghĩa cấu trúc bảng bằng PHP code thay vì viết trực tiếp SQL.

### Ưu điểm:

- Quản lý thay đổi database như quản lý version code.

- Dễ chia sẻ với team: chỉ cần chạy php artisan migrate để tạo bảng.

- Hỗ trợ rollback (quay lại trạng thái trước đó).

# Eloquent ORM

## Khái niệm: Eloquent ORM là lớp trung gian giúp thao tác dữ liệu bằng mô hình (Model).

Mỗi bảng trong database tương ứng với một Model trong Laravel.

- Quan hệ trong Eloquent:

+ One to One: 1 user có 1 profile.

+ One to Many: 1 user có nhiều bài viết.

+ Many to Many: nhiều user có thể thuộc nhiều nhóm.