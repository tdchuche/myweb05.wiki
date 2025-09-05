User Strong 5: Route
Nội dung:
Route (định tuyến): là cách ánh xạ (mapping) một URL tới một hàm xử lý (controller/action) trong ứng dụng web.

Trong PHP thuần: bạn có thể kiểm tra $_SERVER['REQUEST_URI'] và xử lý theo URL.

Trong Laravel (PHP framework): có sẵn hệ thống định tuyến mạnh mẽ để map URL → Controller/Closure.

code:

use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return view('welcome');
});

Route::get('/webn09', 'App\Http\Controllers\webn09a@test');

Route::get('/test', 'App\Http\Controllers\test@index');
Route::get('/admin', 'App\Http\Controllers\AdminController@index');
Route::get('/admin/dashboard', 'App\Http\Controllers\AdminController@dashboard');
Route::get('/admin/users', 'App\Http\Controllers\AdminController@users');
