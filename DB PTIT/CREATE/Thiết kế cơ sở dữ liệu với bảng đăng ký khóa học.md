# Thiết kế cơ sở dữ liệu với bảng đăng ký khóa học

Trong cơ sở dữ liệu hiện có hai bảng **Students** và **Courses** đã được tạo sẵn với cấu trúc như sau:

- **Bảng Students**:
- student_id (kiểu INT): Mã định danh duy nhất cho mỗi sinh viên (khóa chính).
- student_name (kiểu VARCHAR(100)): Tên của sinh viên, không được để trống.
- age (kiểu INT): Tuổi của sinh viên.
- **Bảng Courses**:
- course_id (kiểu INT): Mã định danh duy nhất cho mỗi khóa học (khóa chính).
- course_name (kiểu VARCHAR(100)): Tên của khóa học, không được để trống.
- credit_hours (kiểu INT): Số tín chỉ của khóa học.

**Yêu cầu**:

Nhiệm vụ của bạn là tạo một bảng mới có tên **Enrollments** để quản lý thông tin đăng ký khóa học của sinh viên. Bảng **Enrollments** cần chứa các thông tin sau:

1. **enrollment_id** (kiểu INT): Mã định danh duy nhất cho mỗi lần đăng ký (khóa chính).
2. **student_id** (kiểu INT): Mã sinh viên tham chiếu từ bảng Students (khóa ngoại).
3. **course_id** (kiểu INT): Mã khóa học tham chiếu từ bảng Courses (khóa ngoại).
4. **enrollment_date** (kiểu DATE): Ngày sinh viên đăng ký khóa học.

**Yêu cầu kỹ thuật**:

- Xác định rõ các khóa chính và khóa ngoại để đảm bảo sự toàn vẹn dữ liệu giữa các bảng.
- Bảng **Enrollments** cần có khóa chính là enrollment_id.
- Cần đảm bảo các cột student_id và course_id là khóa ngoại, lần lượt tham chiếu đến bảng Students và Courses.

Code sql:

```sql
create table Enrollments(
  enrollment_id int primary key,
  student_id int,
  course_id int,
  enrollment_date date,
  foreign key (student_id) references Students(student_id),
  foreign key (course_id) references Courses(course_id)
);
```