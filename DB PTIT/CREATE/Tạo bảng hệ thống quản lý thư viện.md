# Tạo bảng hệ thống quản lý thư viện

Trong hệ thống quản lý thư viện, có các bảng:

**Bảng MEMBER:**

- MemberID (INT): Mã thành viên, khóa chính.
- FullName (VARCHAR(100)): Họ tên thành viên, NOT NULL.

**Bảng BOOK:**

- BookID (INT): Mã sách, khóa chính.
- Title (VARCHAR(200)): Tên sách, NOT NULL.

**Yêu cầu:** Tạo bảng LOAN để lưu thông tin mượn sách của các thành viên, với cấu trúc và ràng buộc như sau:

**Bảng LOAN:**

- LoanID (INT): Mã phiếu mượn, là khóa chính.
- MemberID (INT): Mã thành viên mượn sách, NOT NULL, tham chiếu đến MemberID trong bảng MEMBER.
- BookID (INT): Mã sách được mượn, NOT NULL, tham chiếu đến BookID trong bảng BOOK.
- LoanDate (DATE): Ngày mượn, NOT NULL.
- DueDate (DATE): Hạn trả, NOT NULL.
- ReturnDate (DATE): Ngày trả thực tế, có thể NULL nếu chưa trả.
- Status ENUM('BORROWED','RETURNED','OVERDUE'): Trạng thái phiếu mượn, NOT NULL, giá trị mặc định là 'BORROWED'.
- Fine (DECIMAL(8,2)): Tiền phạt (nếu có), NOT NULL, mặc định 0.

Hãy tạo bảng LOAN thỏa mãn mô tả trên.

Code sql:

```sql
create table LOAN(
  LoanID int primary key,
  MemberID int not null,
  BookID int not null,
  LoanDate date not null,
  DueDate date not null,
  ReturnDate date,
  Status enum('BORROWED','RETURNED','OVERDUE') not null default 'BORROWED',
  Fine decimal(8,2) not null default 0,
  foreign key (MemberID) references MEMBER(MemberID),
  foreign key (BookID) references BOOK(BookID)
);
```