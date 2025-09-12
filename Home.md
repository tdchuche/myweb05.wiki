# Sprint Meeting 1

# Sprint Meeting 2:

# User Story 1: PHP Syntax

As a beginner PHP learner
I want to know that a PHP script always starts with <?php and ends with ?>
So that I can write valid PHP code that runs correctly.

Acceptance Criteria:

PHP code must begin with <?php tag.

PHP code must end with ?> tag (nếu cần, với file PHP thuần có thể bỏ ?>).

Code runs without syntax error in PHP interpreter.

# User Story 2: PHP Programming Control

As a PHP programmer
I want to use programming control structures like if, else, switch, for, while, and foreach
So that I can control the flow of my application based on conditions and loops.

Acceptance Criteria:

Developer can implement conditional branching using if/else/switch.

Developer can iterate through collections with for, while, foreach.

Control structures execute correctly and produce expected output.

# User Story 3: Methods in PHP

As a PHP developer
I want to define and use functions/methods in my code
So that I can reuse logic, keep my code modular, and improve maintainability.

Acceptance Criteria:

Functions can be defined using function keyword.

Functions accept parameters and return values correctly.

Functions can be reused multiple times within the program.

# User Story 4: PHP in Web Application Development

As a web developer
I want to integrate PHP with HTML, CSS, and databases
So that I can build dynamic and interactive web applications that respond to user input.

Acceptance Criteria:

PHP can be embedded inside HTML and executed on the server.

PHP can connect to a database (e.g., MySQL) and retrieve/store data.

The web app displays dynamic content based on user input.

Output is rendered correctly in the browser.

# Sprint Meeting 3: <Module & Review> 

# User Strong 5: Route
Route Introduction

Điều khiển / định tuyến bộ điều khiển (Contreller) thực hiện gửi dữ liệu ( Model) ra bộ hiển thị (view)

Khái niệm

Controller là nơi xử lý logic giữa Route và View (hoặc Model).
Nhận request từ người dùng → xử lý → trả về response (HTML, JSON…).
Theo chuẩn OOP, Controller nên gọn, chia nhỏ logic ra các lớp Service nếu cần.

Luồng cơ bản

Route → Controller → Model → View

#Minh họa controller đặc sắc:

Chức năng: Bệnh nhân cấp quyền truy cập hồ sơ y tế cho bác sĩ

namespace App\Http\Controllers;

use App\Models\MedicalRecord;
use App\Models\Permission;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

class PermissionController extends Controller
{
    public function grantAccess(Request $request)
    {
        $request->validate([
            'record_id' => 'required|exists:medical_records,id',
            'doctor_id' => 'required|exists:users,id',
        ]);

        // Kiểm tra xem hồ sơ này có thuộc về bệnh nhân đang đăng nhập không
        $record = MedicalRecord::where('id', $request->record_id)
                               ->where('user_id', Auth::id())
                               ->firstOrFail();

        // Tạo quyền truy cập mới
        Permission::create([
            'medical_record_id' => $record->id,
            'user_id'           => $request->doctor_id,
            'permission_level'  => 'read', // có thể mở rộng thành 'write', 'full',...
            'granted_at'        => now(),
        ]);

        return redirect()->back()->with('success', 'Đã cấp quyền cho bác sĩ.');
    }
}

# User Story 6: View

1 Khái niệm
View là phần giao diện người dùng — nơi hiển thị dữ liệu đã xử lý từ controller.

Trong Laravel, view được viết bằng Blade Template (có cú pháp mở rộng từ HTML + PHP).

2 Cấu trúc thư mục
/resources/views/ 

Ví dụ:
```
 resources/views/medical/index.blade.php
```
# Sprint 4: ORM
# User Story 7: Model Database

Database: nơi lưu trữ dữ liệu

Model: là lớp(class) dùng để đại diện cho một bảng trong database
```
 class Student extends Model
{
    public $fillable = [
        'studentID',
        'studentName',
        'studentAddress',
    ];
}
```
# User Story 8: ORM
# User Story 9: CRUD
