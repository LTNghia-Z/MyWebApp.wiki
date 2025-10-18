## User Story 8 :
# Model
- Model là một class đại diện cho một bảng (table) trong cơ sở dữ liệu.

- Mỗi đối tượng (instance) của model tương ứng với một dòng (record/row) trong bảng.

Ví dụ: Php artisan make:model Customer 

code
Model Account
```
<?php
namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class Account extends Authenticatable
{
    use HasFactory, Notifiable;

    protected $table = 'accounts'; // Tên bảng
    protected $primaryKey = 'id'; // Khóa chính

    protected $fillable = [
        'username',
        'email',
        'password',
        'address',
        'phone'
    ];

    protected $hidden = [
        'password',
    ];

    protected $casts = [
        'address' => 'array', // Chuyển JSON về mảng PHP
    ];

    public function orders()
    {
        return $this->hasMany(Order::class, 'account_id', 'id');
    }
}

```
Model Food
```
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Food extends Model
{
    use HasFactory;

    protected $table = 'foods';
    protected $primaryKey = 'id';

    protected $fillable = [
        'food_name',
        'food_type',
        'food_price',
        'food_description',
        'food_image'
    ];

    public function orders()
    {
        return $this->hasMany(Order::class, 'food_id', 'id');
    }
}

```
Model Order
```
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Order extends Model
{
    use HasFactory;

    protected $table = 'orders';
    protected $primaryKey = 'id';

    protected $fillable = [
        'account_id',
        'total_price',
        'status',
        'address',
        'phone'
    ];

    protected $casts = [
        'address' => 'array', // Tự động chuyển JSON thành mảng
    ];

    /**
     * 🔗 Một đơn hàng thuộc về một khách hàng (Account)
     */
    public function account()
    {
        return $this->belongsTo(Account::class, 'account_id', 'id');
    }

    /**
     * 🍽️ Một đơn hàng có nhiều món ăn (OrderItem)
     */
    public function orderItems()
    {
        return $this->hasMany(OrderItem::class, 'order_id', 'id');
    }
}

```
Model OrderItem 
```
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class OrderItem extends Model
{
    use HasFactory;

    protected $table = 'order_items';

    protected $fillable = [
        'order_id',
        'food_id',
        'quantity',
        'price'
    ];

    /**
     * Một OrderItem thuộc về một đơn hàng (Order)
     */
    public function order()
    {
        return $this->belongsTo(Order::class, 'order_id', 'id');
    }

    /**
     * Một OrderItem thuộc về một món ăn (Food)
     */
    public function food()
    {
        return $this->belongsTo(Food::class, 'food_id', 'id');
    }

    /**
     * Tính tổng giá tiền của món (quantity * price)
     */
    public function getTotalPriceAttribute()
    {
        return $this->quantity * $this->price;
    }
}

```
Model User
```
<?php

namespace App\Models;

// use Illuminate\Contracts\Auth\MustVerifyEmail;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    /** @use HasFactory<\Database\Factories\UserFactory> */
    use HasFactory, Notifiable;

    /**
     * The attributes that are mass assignable.
     *
     * @var list<string>
     */
    protected $fillable = [
        'name',
        'email',
        'password',
    ];

    /**
     * The attributes that should be hidden for serialization.
     *
     * @var list<string>
     */
    protected $hidden = [
        'password',
        'remember_token',
    ];

    /**
     * Get the attributes that should be cast.
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'password' => 'hashed',
        ];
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

php artisan migrate(tạo hoặc cập nhật các tables trong cơ sở dữ liệu dựa theo các file migration)

3. Db:seed

Lưu dữ liệu vào bảng

php artisan db:seed
```
$order = Order::create([
    'account_id' => 1,
    'total_price' => 250000,
    'status' => 'pending',
]);
```
