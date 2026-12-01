# Những instructors nào bắt đầu dạy trước thời điểm hiện tại

Bạn có 3 bảng sau:

1. **Bảng Class:**
- Chứa thông tin về các khóa học.
- Cấu trúc:
- dept (VARCHAR(6)): Mã phòng ban của khóa học.
- number (INTEGER): Số hiệu khóa học.
- title (VARCHAR(75)): Tiêu đề khóa học.
1. **Bảng Instructor:**
- Chứa thông tin về giảng viên.
- Cấu trúc:
- username (VARCHAR(8)): Tên tài khoản giảng viên.
- fname (VARCHAR(50)): Tên của giảng viên.
- lname (VARCHAR(50)): Họ của giảng viên.
- started_on (CHAR(10)): Ngày bắt đầu làm việc của giảng viên.
1. **Bảng Teaches:**
- Chứa thông tin về việc giảng viên dạy khóa học nào.
- Cấu trúc:
- username (VARCHAR(8)): Tên tài khoản giảng viên.
- dept (VARCHAR(6)): Mã phòng ban của khóa học.
- number (INTEGER): Số hiệu khóa học.

**Yêu cầu:**

- - Những instructors nào bắt đầu dạy trước thời điểm hiện tại?
- - (Hopefully, this is all of them!)

username  fname    lname    started_on

- --------- ---------- ---------- ----------

zahorjan  John    Zahorjan  1985-01-01

djw     David    Wetherall  1999-07-01

tom     Tom     Anderson  1997-10-01

levy    Hank    Levy    1988-04-01

Code sql:

```sql
select username,fname,lname,started_on from Instructor
where started_on < current_date;
```