## User Story 8 :
# Model
- Model là một class đại diện cho một bảng (table) trong cơ sở dữ liệu.

- Mỗi đối tượng (instance) của model tương ứng với một dòng (record/row) trong bảng.

Ví dụ: Php artisan make:model Customer 

code
```
class Customer extends Model
{
    protected $fillable = ['name','email','phone','address'];
}
```
# Migration: quản lý cấu trúc database theo dạng version (giống Git cho database).

### Khái niệm: Migration cho phép bạn định nghĩa cấu trúc bảng bằng PHP code thay vì viết trực tiếp SQL.

### Ưu điểm:

- Quản lý thay đổi database như quản lý version code.

- Dễ chia sẻ với team: chỉ cần chạy php artisan migrate để tạo bảng.

- Hỗ trợ rollback (quay lại trạng thái trước đó).
Ví dụ: php artisan make:migration create_customers_table
code
```
return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('accounts', function (Blueprint $table) {
            $table->id();
            $table->string('username')->unique();
            $table->string('email')->unique();
            $table->string('password');
            $table->json('address')->nullable();
            $table->string('phone')->nullable();
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('accounts');
    }
};

```

# Eloquent ORM

## Khái niệm: Eloquent ORM là lớp trung gian giúp thao tác dữ liệu bằng mô hình (Model) thay vì viết nhiều câu SQL.

Mỗi bảng trong database tương ứng với một Model trong Laravel.
1. key-generate
php artisan key:generate
2. Migrate
php artisan migrate
3. Db:seed
Lưu dữ liệu vào bảng
php artisan db:seed
```
Customer::create([
    'name' => 'Lại Tuấn Nghĩa',
    'email' => 'Nghia123@gmail.com',
    'phone' => '0952740486',
    'address' => 'Mỹ Đình, Hà Nội'
]);
```
