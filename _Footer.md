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
User Strong 6: Controllers
Nội dung
-Controller là lớp (class) dùng để xử lý yêu cầu (request) từ người dùng.

-Trong Laravel: Controller thường đặt trong thư mục app/Http/Controllers

code

namespace App\Http\Controllers;

use Illuminate\Http\Request;
class AdminController extends Controller
{
    public function index() {
        return view('admin.index');
    }
}
User Strong 7: View
View là phần giao diện hiển thị cho người dùng.
Trong Laravel, Views thường nằm trong thư mục resources/views.