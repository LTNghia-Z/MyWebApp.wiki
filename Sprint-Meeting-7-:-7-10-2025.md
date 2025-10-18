## User story 14: Phát triển Resful API trong Laravel
Miêu tả 
- Resful API là một tiêu chuẩn dùng trong việc thiết kế API cho các ứng dụng web (thiết kế Web services) để tiện cho việc quản lý các resource, giúp tách biệt phần giao diện (client) và phần xử lý logic (server), đảm bảo tính linh hoạt, mở rộng và bảo mật.

Code
```
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use App\Models\Order;    
use App\Models\OrderItem; 
use App\Models\Food; 

class FoodApiController extends Controller
{
    public function index()
    {
        return response()->json(Food::all());
    }

    public function show($id)
    {
        $food = Food::find($id);
        if (!$food) {
            return response()->json(['error' => 'Không tìm thấy món ăn'], 404);
        }
        return response()->json($food);
    }

    public function store(Request $request)
    {
        $request->validate([
            'food_name' => 'required|string',
            'food_price' => 'required|numeric',
            'food_type' => 'nullable|string',
        ]);

        $food = Food::create($request->all());
        return response()->json(['message' => 'Thêm món ăn thành công', 'food' => $food], 201);
    }

    public function update(Request $request, $id)
    {
        $food = Food::find($id);
        if (!$food) return response()->json(['error' => 'Không tìm thấy món ăn'], 404);

        $food->update($request->all());
        return response()->json(['message' => 'Cập nhật thành công', 'food' => $food]);
    }

    public function destroy($id)
    {
        $food = Food::find($id);
        if (!$food) return response()->json(['error' => 'Không tìm thấy món ăn'], 404);

        $food->delete();
        return response()->json(['message' => 'Đã xóa món ăn']);
    }
}


```

```
<?php
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\Api\AuthApiController;
use App\Http\Controllers\Api\FoodApiController;
use App\Http\Controllers\Api\OrderApiController;
use App\Http\Controllers\Api\UserApiController;

Route::post('/login', [AuthApiController::class, 'login']);
Route::post('/register', [AuthApiController::class, 'register']);


    Route::get('/user', [UserApiController::class, 'profile']);
    Route::post('/logout', [AuthApiController::class, 'logout']);

    Route::get('/foods', [FoodApiController::class, 'index']);
    Route::post('/foods', [FoodApiController::class, 'store']);
    Route::get('/foods/{id}', [FoodApiController::class, 'show']);
    Route::put('/foods/{id}', [FoodApiController::class, 'update']);
    Route::delete('/foods/{id}', [FoodApiController::class, 'destroy']);

    Route::get('/orders', [OrderApiController::class, 'index']);
    Route::post('/orders', [OrderApiController::class, 'store']);
    Route::get('/orders/{id}', [OrderApiController::class, 'show']);



```

Demo
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/617fe7aa-395d-4c9c-8544-bdcb5a674a12" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/eb432bb8-8ddb-4d12-9f11-1be5749e2267" />

