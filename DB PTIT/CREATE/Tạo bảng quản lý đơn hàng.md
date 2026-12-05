# Tạo bảng quản lý đơn hàng

Trong hệ thống bán hàng, có bảng CUSTOMER lưu thông tin khách hàng với CustID là khóa chính.

**Yêu cầu: Tạo bảng SALEORDER với ràng buộc**

**Bảng SALEORDER:**

- OrderID (INT): Mã đơn hàng, khóa chính.
- CustID (INT): Mã khách hàng, NOT NULL, tham chiếu đến CustID trong bảng CUSTOMER.
- TotalAmount (DECIMAL(12,2)): Tổng tiền đơn hàng, NOT NULL và phải lớn hơn 0.
- Status ENUM('NEW','PAID','CANCELLED'): Trạng thái đơn hàng, NOT NULL.

Hãy tạo bảng SALEORDER thỏa mãn mô tả trên.

Code sql:

```sql
create table SALEORDER(
  OrderID int primary key,
  CustID int not null,
  TotalAmount decimal(12,2) not null check(TotalAmount>0),
  Status ENUM('NEW','PAID','CANCELLED') not null,
  foreign key (CustID) references CUSTOMER(CustID)
);
```