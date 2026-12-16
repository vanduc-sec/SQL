# Chỉnh sửa bảng cơ sở dữ liệu với kiểu dữ liệu sai

**Đề bài: Chỉnh sửa bảng cơ sở dữ liệu với kiểu dữ liệu sai**

Trong cơ sở dữ liệu hiện tại, bảng **Employees** đã được tạo với các trường như sau:

sql

*CREATE TABLE Employees (*

*employee_id VARCHAR(255),*

*employee_name VARCHAR(100),*

*hire_date VARCHAR(50),*

*salary VARCHAR(100)*

*);*

Tuy nhiên, có một số vấn đề với kiểu dữ liệu của các trường trong bảng này. Cụ thể:

1. <u>***employee_id***</u>: Đã được thiết lập là VARCHAR(255), tuy nhiên trường này nên là **số nguyên** (INT) vì nó là mã định danh duy nhất cho mỗi nhân viên.
2. <u>***hire_date***</u>: Hiện đang là VARCHAR(50), nhưng nên sử dụng kiểu dữ liệu **ngày** (DATE) để lưu trữ ngày tháng tuyển dụng chính xác.
3. <u>***salary***</u>: Đã được đặt là VARCHAR(100), tuy nhiên trường này nên là **số thực** (DECIMAL) để thể hiện đúng mức lương của nhân viên.

**Yêu cầu**:

Nhiệm vụ của bạn là sửa đổi bảng **Employees** để khắc phục các vấn đề liên quan đến kiểu dữ liệu của các trường. Cụ thể:

Thay đổi kiểu dữ liệu của **employee_id** thành INT.

Thay đổi kiểu dữ liệu của **hire_date** thành DATE.

Thay đổi kiểu dữ liệu của **salary** thành DECIMAL(10, 2).

**Yêu cầu kỹ thuật**:

- Bạn cần sử dụng lệnh **ALTER TABLE** để thay đổi kiểu dữ liệu của các trường trong bảng.
- Đảm bảo rằng các kiểu dữ liệu mới phù hợp với thông tin mà các trường này lưu trữ

Code sql:

```sql
alter table Employees
modify column employee_id int,
modify column hire_date date,
modify column salary decimal(10,2);
```