# Thêm cựu sinh viên vào bảng ALUMNI

**Bảng: STUDENT**

```
+-------------+----------------+
| Column Name | Type           |
+-------------+----------------+
| SID         | int            |
| FullName    | varchar(100)   |
| Graduated   | tinyint(1)     |
+-------------+----------------+
```

SID là mã sinh viên, khóa chính duy nhất cho mỗi sinh viên.

FullName là họ tên đầy đủ của sinh viên, bắt buộc phải có.

Graduated là cờ cho biết sinh viên đã tốt nghiệp hay chưa, 1 là đã tốt nghiệp, 0 là chưa.

Mỗi hàng trong bảng này thể hiện một sinh viên cùng với mã số, họ tên và trạng thái tốt nghiệp của họ.

**Bảng: ALUMNI**

```
+-------------+----------------+
| Column Name | Type           |
+-------------+----------------+
| SID         | int            |
| FullName    | varchar(100)   |
+-------------+----------------+
```

SID là mã sinh viên, khóa chính trong bảng cựu sinh viên.

FullName là họ tên của cựu sinh viên, không được để trống.

Mỗi hàng trong bảng này thể hiện một cựu sinh viên đã tốt nghiệp được ghi nhận lại từ bảng STUDENT.

**Yêu cầu:**

Thêm vào bảng ALUMNI tất cả các sinh viên trong STUDENT có Graduated = 1.

Code sql:

```sql
insert into ALUMNI(SID,FullName)
select SID,FullName from STUDENT 
where Graduated=1;
```