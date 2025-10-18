# Middleware
Khái niệm
- Middleware là lớp trung gian đứng giữa Request (yêu cầu HTTP từ client) và Response (phản hồi trả về)

Ví dụ

php artisan make:middleware TênMiddleware

# Authentication 
Khái niệm
- Xác minh danh tính người dùng (đăng nhập/đăng xuất).

# Blade Template
Khái niệm:

Blade
- Là một hệ thống tạo mẫu đơn giản và biểu cảm giúp dễ dàng tạo các trang HTML động và có một số tính năng khác chẳng hạn như câu lệnh có điều kiện, vòng lặp, bộ lọc, v.v... 

Blade Template
- Là tệp PHP với phần mở rộng .blade.php. 
# CURD
CURD User
```
<?php

namespace App\Http\Controllers;

use App\Models\Account;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;

class AccountController extends Controller
{
    // READ – Lấy tất cả tài khoản
    public function index()
    {
        return response()->json(Account::all(), 200);
    }

    // READ – Lấy 1 tài khoản theo id
    public function show($id)
    {
        $account = Account::find($id);
        if (!$account) {
            return response()->json(['message' => 'Account not found'], 404);
        }
        return response()->json($account, 200);
    }

    // CREATE – Thêm tài khoản
    public function store(Request $request)
    {
        $validated = $request->validate([
            'username' => 'required|string|max:255',
            'email'    => 'required|email|unique:accounts',
            'password' => 'required|min:6',
            'phone'    => 'nullable|string|max:15',
            'address'  => 'nullable|array',
        ]);

        $validated['password'] = Hash::make($validated['password']);

        $account = Account::create($validated);

        return response()->json(['message' => 'Created successfully', 'data' => $account], 201);
    }

    // UPDATE – Cập nhật tài khoản
    public function update(Request $request, $id)
    {
        $account = Account::find($id);
        if (!$account) {
            return response()->json(['message' => 'Account not found'], 404);
        }

        $account->update($request->all());
        return response()->json(['message' => 'Updated successfully', 'data' => $account], 200);
    }

    // DELETE – Xóa tài khoản
    public function destroy($id)
    {
        $account = Account::find($id);
        if (!$account) {
            return response()->json(['message' => 'Account not found'], 404);
        }

        $account->delete();
        return response()->json(['message' => 'Deleted successfully'], 200);
    }
}
```
<img width="1920" height="500" alt="image" src="https://github.com/user-attachments/assets/01b7172b-a676-4d88-a03c-5bd2af384d19" />

CURD Food
```
<?php

namespace App\Http\Controllers;

use App\Models\Food;
use Illuminate\Http\Request;

class FoodController extends Controller
{
    //  READ – Danh sách món ăn
    public function index()
    {
        return response()->json(Food::all(), 200);
    }

    //  READ – Chi tiết món ăn
    public function show($id)
    {
        $food = Food::find($id);
        if (!$food) return response()->json(['message' => 'Food not found'], 404);

        return response()->json($food, 200);
    }

    // CREATE – Thêm món ăn mới
    public function store(Request $request)
    {
        $validated = $request->validate([
            'food_name' => 'required|string|max:255',
            'food_price' => 'required|numeric|min:0',
            'food_type' => 'nullable|string',
            'food_description' => 'nullable|string',
            'food_image' => 'nullable|string',
        ]);

        $food = Food::create($validated);
        return response()->json(['message' => 'Created successfully', 'data' => $food], 201);
    }

    //  UPDATE – Sửa món ăn
    public function update(Request $request, $id)
    {
        $food = Food::find($id);
        if (!$food) return response()->json(['message' => 'Food not found'], 404);

        $food->update($request->all());
        return response()->json(['message' => 'Updated successfully', 'data' => $food], 200);
    }

    // DELETE – Xóa món ăn
    public function destroy($id)
    {
        $food = Food::find($id);
        if (!$food) return response()->json(['message' => 'Food not found'], 404);

        $food->delete();
        return response()->json(['message' => 'Deleted successfully'], 200);
    }
}

```
<img width="1115" height="500" alt="image" src="https://github.com/user-attachments/assets/6401f41c-0a01-4e06-8d33-6875612e8660" />
<img width="1920" height="500" alt="image" src="https://github.com/user-attachments/assets/17d6b5fc-942c-4426-af05-f41f0f21c7e0" />

CURD đơn hàng
```
<?php

namespace App\Http\Controllers;

use App\Models\Order;
use App\Models\OrderItem;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;

class OrderController extends Controller
{
    // READ – Lấy tất cả đơn hàng
    public function index()
    {
        $orders = Order::with(['account', 'orderItems.food'])->get();
        return response()->json($orders, 200);
    }

    // READ – Lấy chi tiết đơn hàng
    public function show($id)
    {
        $order = Order::with(['account', 'orderItems.food'])->find($id);
        if (!$order) return response()->json(['message' => 'Order not found'], 404);

        return response()->json($order, 200);
    }

    // CREATE – Tạo đơn hàng kèm item
    public function store(Request $request)
    {
        $validated = $request->validate([
            'account_id' => 'required|exists:accounts,id',
            'address'    => 'nullable|array',
            'phone'      => 'nullable|string|max:20',
            'order_items' => 'required|array|min:1',
            'order_items.*.food_id' => 'required|exists:foods,id',
            'order_items.*.quantity' => 'required|integer|min:1',
            'order_items.*.price' => 'required|numeric|min:0',
        ]);

        DB::beginTransaction();
        try {
            $order = Order::create([
                'account_id' => $validated['account_id'],
                'total_price' => collect($validated['order_items'])->sum(fn($i) => $i['price'] * $i['quantity']),
                'status' => 'pending',
                'address' => $validated['address'] ?? null,
                'phone' => $validated['phone'] ?? null,
            ]);

            foreach ($validated['order_items'] as $item) {
                $order->orderItems()->create($item);
            }

            DB::commit();
            return response()->json(['message' => 'Order created successfully', 'data' => $order->load('orderItems.food')], 201);

        } catch (\Exception $e) {
            DB::rollBack();
            return response()->json(['message' => 'Error: ' . $e->getMessage()], 500);
        }
    }

    // UPDATE – Cập nhật trạng thái đơn hàng
    public function update(Request $request, $id)
    {
        $order = Order::find($id);
        if (!$order) return response()->json(['message' => 'Order not found'], 404);

        $order->update($request->only('status'));
        return response()->json(['message' => 'Order updated successfully', 'data' => $order], 200);
    }

    // DELETE – Xóa đơn hàng
    public function destroy($id)
    {
        $order = Order::find($id);
        if (!$order) return response()->json(['message' => 'Order not found'], 404);

        $order->delete();
        return response()->json(['message' => 'Order deleted successfully'], 200);
    }
```
<img width="1124" height="630" alt="image" src="https://github.com/user-attachments/assets/438ed545-1a31-4df3-85b8-9ac18f16a3d8" />



