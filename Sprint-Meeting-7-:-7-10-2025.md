## User story 14: Phát triển Resful API trong Laravel
Miêu tả 
- Resful API là một tiêu chuẩn dùng trong việc thiết kế API cho các ứng dụng web (thiết kế Web services) để tiện cho việc quản lý các resource, giúp tách biệt phần giao diện (client) và phần xử lý logic (server), đảm bảo tính linh hoạt, mở rộng và bảo mật.

Code
```
<?php

namespace App\Http\Controllers;

use App\Models\Product;
use Illuminate\Http\JsonResponse;

class ApiController extends Controller
{
    public function jsonGetProducts(): JsonResponse
    {
        $products = Product::all();
        return response()->json($products);
    }
    public function jsonInputPostProduct(Request $request) {
        $jsonProductsInput = file_get_contents('php://input');
        $productsJson = json_decode($jsonProductsInput);
        
        echo $productsJson->name;
        echo $productsJson->price;
    
        return response()->json([
            'json post success' => true,
            'name' => $productsJson->name,
            'price' => $productsJson->price
        ]);
    }
}
```

```
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\ApiController;

Route::get('/products', [ApiController::class, 'jsonGetProducts']);
Route::post('/products', [ApiController::class, 'jsonInputPostProduct']);

```

Demo
## User story 15: API controller
* miêu tả 
* code
* demo