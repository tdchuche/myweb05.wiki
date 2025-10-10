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
I. What it is?
1. Định nghĩa
Model là lớp (class) hoặc thành phần đại diện cho dữ liệu và các quy tắc xử lý dữ liệu trong hệ thống. Nó chịu trách nhiệm làm việc với cơ sở dữ liệu hoặc nguồn dữ liệu khác (API, file…). Đại diện cho 1 bảng trong cơ sở dữ liệu và tương tác với các bảng dữ liệu đó với phương thức Eloquent /EF / Hiberate/ Manual. image

2. Vai trò
Quản lý dữ liệu của ứng dụng.
Giao tiếp với CSDL: đọc, ghi, cập nhật, xóa bản ghi.
Định nghĩa mối quan hệ giữa các bảng dữ liệu (quan hệ 1-1, 1-n, n-n).
Chứa business logic (quy tắc nghiệp vụ) liên quan đến dữ liệu.
3. Đặc điểm
Tách biệt hoàn toàn với giao diện (View) và điều khiển (Controller).
Giúp ứng dụng dễ bảo trì, mở rộng và tái sử dụng.
Dữ liệu và logic xử lý nằm tập trung trong Model, giúp Controller nhẹ hơn.
II. Code
```
StudentModel.php php artisan make:model StudentModel
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class StudentModel extends Model
{
    protected $table = 'students';
    protected $primaryKey = 'id';
    public $fillable = [
        'name',
        'age',
    ];
}
```
```
DiemthiModel.php php artisan make:model DiemthiModel
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class DiemthiModel extends Model
{
    protected $table = 'diemthi';
    protected $primaryKey = 'id';
    public $fillable = [
        'student_id',
        'subject',
        'score',
    ];

    public function student()
    {
        return $this->belongsTo(StudentModel::class, 'student_id');
    }
}
```
# User Story 9: CRUD
I. What is it?
1. Định nghĩa
Là kỹ thuật ánh xạ bảng trong cơ sở dữ liệu quan hệ thành class: Class (Model) - Table (Database) Mapping

Giúp thao tác dữ liệu bằng cú pháp hướng đối tượng thay vì viết SQL thuần:
#### 2.Code
```
php artisan key:generate
php artisan migrate
php artisan db:seed
```
 Student Model Class Student extends Model {
}
```
php artisan key:generate
```
students_table
```
php artisan make:migration create_students_table

public function up(): void
    {
        Schema::create('cups', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
            $table ->string('name');
            $table -> string('describe');
        });
    }
```
2 methods:

up
down
```
php artisan migrate
```
cho dữ liệu vào trong DatabaseSeeder
tiếp đến
```
php artisan db:seed
```
Data:
```
Student::Create(
            [
                'studentID' => 's01',
                'studentName' => 'Nguyen Mai',
                'studentAddress' => 'Hanoi',


            ],
            [
                'studentID' => 's02',
                'studentName' => 'Tran Van',
                'studentAddress' => 'Ho Chi Minh',


            ]
        );
```

# Sprint Meeting 7:

# User story 14: Restful API (GET)

Miêu tả (What it is)
GET là một trong các phương thức HTTP được sử dụng trong RESTful API.
Mục đích của phương thức GET là lấy hoặc truy vấn dữ liệu từ một tài nguyên mà không thay đổi trạng thái của nó.
Ví dụ: Khi bạn gọi một API GET để lấy danh sách người dùng, server sẽ trả về một danh sách các đối tượng người dùng mà không thay đổi bất kỳ dữ liệu nào trên server.
Code
Demo

# User story 15: Restful API (POST)

Miêu tả (What it is)
POST là một trong các phương thức HTTP quan trọng trong RESTful API, chủ yếu dùng để gửi dữ liệu lên server và yêu cầu server thực hiện một hành động nào đó, thường là tạo mới tài nguyên (thêm dữ liệu vào cơ sở dữ liệu).