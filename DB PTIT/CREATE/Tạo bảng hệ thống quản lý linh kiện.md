# Tạo bảng hệ thống quản lý linh kiện

Trong hệ thống quản lý cung ứng linh kiện, có bảng SUPPLIER và PART với cấu trúc như sau:

**Bảng SUPPLIER:**

- SID (INT): Mã nhà cung cấp, khóa chính.
- Name (VARCHAR(100)): Tên nhà cung cấp, NOT NULL.

**Bảng PART:**

- PID (INT): Mã linh kiện, khóa chính.
- PartName (VARCHAR(100)): Tên linh kiện, NOT NULL.

**Yêu cầu: Tạo bảng SUPPLY với ràng buộc**

**Bảng SUPPLY:**

- SID (INT): Mã nhà cung cấp, NOT NULL, tham chiếu đến SID trong bảng SUPPLIER.
- PID (INT): Mã linh kiện, NOT NULL, tham chiếu đến PID trong bảng PART.
- Price (DECIMAL(10,2)): Giá cung ứng, NOT NULL và phải lớn hơn 0.

Khóa chính của SUPPLY là cặp (SID, PID) để mô hình hóa quan hệ N–N giữa SUPPLIER và PART.

Hãy tạo bảng SUPPLY thỏa mãn mô tả trên.

Code sql:

```sql
create table SUPPLY(
  SID int not null ,
  PID int not null ,
  Price decimal(10,2) not null check(Price>0),
  primary key(SID,PID),
  foreign key (SID) references SUPPLIER(SID),
  foreign key (PID) references PART(PID)
);
```