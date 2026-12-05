# Tạo bảng hệ thống quản lý đăng ký học phần

Trong hệ thống quản lý đăng ký học phần, có bảng STUDENT và COURSE với cấu trúc như sau:

**Bảng STUDENT:**

- SID (INT): Mã sinh viên, khóa chính.
- FullName (VARCHAR(100)): Họ tên sinh viên, NOT NULL.

**Bảng COURSE:**

- CID (INT): Mã khóa học, khóa chính.
- Title (VARCHAR(100)): Tên khóa học, NOT NULL.

**Yêu cầu: Tạo bảng ENROLL với ràng buộc**

**Bảng ENROLL:**

- SID (INT): Mã sinh viên, NOT NULL, tham chiếu đến SID trong bảng STUDENT.
- CID (INT): Mã khóa học, NOT NULL, tham chiếu đến CID trong bảng COURSE.
- EnrollmentDate (DATE): Ngày ghi danh, không được trống.

Khóa chính của ENROLL là cặp (SID, CID) để mô hình hóa quan hệ N–N giữa STUDENT và COURSE.

Hãy tạo bảng ENROLL thỏa mãn mô tả trên.

Code sql:

```sql
create table ENROLL(
  SID int not null,
  CID int not null,
  EnrollmentDate date not null,
  primary key(SID,CID),
  foreign key (SID) references STUDENT(SID),
  foreign key (CID) references COURSE(CID)
);
```