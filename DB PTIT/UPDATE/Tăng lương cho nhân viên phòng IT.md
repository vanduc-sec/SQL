# Tăng lương cho nhân viên phòng IT

**Bảng: EMPLOYEE**

```
+-------------+----------------+
| Column Name | Type           |
+-------------+----------------+
| EmpID       | int            |
| FullName    | varchar(100)   |
| Dept        | varchar(50)    |
| Salary      | decimal(10,2)  |
+-------------+----------------+
```

EmpID: mã nhân viên, khóa chính, duy nhất cho mỗi người.

FullName: họ tên đầy đủ của nhân viên, không được để trống.

Dept: tên phòng ban mà nhân viên đang làm việc, ví dụ: 'IT', 'HR', 'Finance'.

Salary: mức lương hiện tại của nhân viên, lưu với 2 chữ số thập phân.

Mỗi hàng trong bảng này thể hiện một nhân viên cùng với ID, tên, phòng ban và mức lương của họ.

**Yêu cầu:**

Tăng lương 10% cho tất cả nhân viên thuộc phòng ban 'IT' (Dept = 'IT').

Các nhân viên phòng ban khác giữ nguyên mức lương.

Code sql:

```sql
update EMPLOYEE
set Salary=1.1*Salary
where Dept='IT';
```