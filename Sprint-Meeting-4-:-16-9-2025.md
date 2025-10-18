## User Story 8 :
# Model
- Model là một class đại diện cho một bảng (table) trong cơ sở dữ liệu.

- Mỗi đối tượng (instance) của model tương ứng với một dòng (record/row) trong bảng.

Ví dụ: Php artisan make:model Customer 

code
Model Account
```
namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Database\Eloquent\Casts\Attribute;

class Account extends Authenticatable
{
    use HasFactory;

    protected $fillable = [
        'username',
        'email',
        'password',
        'phone',
        'address',
    ];

    protected $hidden = ['password'];

    protected $casts = [
        'address' => 'array', // Laravel sẽ tự chuyển JSON ↔ array
    ];

    // 🔗 Một tài khoản có nhiều đơn hàng
    public function orders() {
        return $this->hasMany(Order::class);
    }
}

```
Model Food
```
namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Food extends Model
{
    use HasFactory;

    protected $fillable = [
        'food_name',
        'food_price',
        'food_type',
        'food_description',
        'food_image',
    ];

    public function orderItems() {
        return $this->hasMany(OrderItem::class);
    }
}

```
Model Order
```
namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Order extends Model
{
    use HasFactory;

    protected $fillable = [
        'account_id',
        'total_price',
        'status',
        'address',
        'phone',
    ];

    protected $casts = [
        'address' => 'array',
    ];

    public function account() {
        return $this->belongsTo(Account::class);
    }

    public function orderItems() {
        return $this->hasMany(OrderItem::class);
    }
}

```
Model OrderItem 
```
namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class OrderItem extends Model
{
    use HasFactory;

    protected $fillable = [
        'order_id',
        'food_id',
        'quantity',
        'price',
    ];

    public function order() {
        return $this->belongsTo(Order::class);
    }

    public function food() {
        return $this->belongsTo(Food::class);
    }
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
