# Tạo bảng hệ thống quản lý giao dịch tài khoản

Trong hệ thống quản lý giao dịch tài khoản, có bảng ACCOUNT với cấu trúc như sau:

**Bảng ACCOUNT:**

- AccountID (INT): Mã tài khoản, khóa chính.
- Owner (VARCHAR(100)): Tên chủ tài khoản, NOT NULL.

**Yêu cầu: Tạo bảng TXN với ràng buộc**

**Bảng TXN:**

- TxnID (INT): Mã giao dịch, là khóa chính.
- AccountID (INT): Mã tài khoản liên quan, bắt buộc và tham chiếu đến AccountID trong bảng ACCOUNT.
- Amount (DECIMAL(12,2)): Số tiền giao dịch, NOT NULL và phải lớn hơn 0.
- Type ENUM('DEPOSIT','WITHDRAW'): Loại giao dịch, chỉ nhận một trong hai giá trị này, không được để trống.
- TxnTime (TIMESTAMP): Thời điểm phát sinh giao dịch, mặc định là thời gian hiện tại, không được để trống.

Hãy tạo bảng TXN thỏa mãn mô tả trên.

Code sql:

```sql
create table TXN(
  TxnID int primary key,
  AccountID int not null,
  Amount decimal(12,2) not null check(Amount>0),
  Type enum('DEPOSIT','WITHDRAW') not null,
  TxnTime timestamp default current_timestamp not null,
  foreign key (AccountID) references ACCOUNT(AccountID)
);
```