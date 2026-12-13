# Chưa có tiêu đề

Trong hệ thống bán hàng trực tuyến, có hai bảng CUSTOMER và PRODUCT với cấu trúc như sau:

**Bảng CUSTOMER:**

- CustID (INT): Mã khách hàng, khóa chính.
- FullName (VARCHAR(100)): Họ tên khách hàng, NOT NULL.
- Email (VARCHAR(100)): Địa chỉ email liên hệ.
- Phone (VARCHAR(20)): Số điện thoại liên hệ.

**Bảng PRODUCT:**

- ProductID (INT): Mã sản phẩm, khóa chính.
- ProductName (VARCHAR(150)): Tên sản phẩm, NOT NULL.
- Category (VARCHAR(50)): Nhóm sản phẩm.
- UnitPrice (DECIMAL(10,2)): Đơn giá, NOT NULL.

**Yêu cầu:** Tạo bảng REVIEW để lưu đánh giá sản phẩm của khách hàng.

**Bảng REVIEW:**

- ReviewID: Mã đánh giá, dùng làm khóa chính, mỗi đánh giá một mã riêng.
- CustID: Mã khách hàng tạo đánh giá, bắt buộc, tham chiếu đến CustID trong bảng CUSTOMER.
- ProductID: Mã sản phẩm được đánh giá, bắt buộc, tham chiếu đến ProductID trong bảng PRODUCT.
- Rating: Số điểm đánh giá, bắt buộc, chỉ cho phép nhận các giá trị nguyên trong khoảng từ 1 đến 5 (mysql thì dùng TINYINT).
- Comment: Nội dung nhận xét, có thể để trống.
- CreatedAt: Ngày giờ (MySQL thì là TIMESTAMP) tạo đánh giá, bắt buộc, tự động nhận giá trị thời điểm hiện tại nếu không nhập.

Mỗi khách hàng chỉ được phép tạo tối đa một đánh giá cho mỗi sản phẩm (tức là trong bảng REVIEW không được xuất hiện hai dòng có cùng cặp CustID và ProductID).

Hãy tạo bảng REVIEW sao cho thỏa mãn đầy đủ các mô tả và ràng buộc này.

| COLUMN_NAME | DATA_TYPE | IS_NULLABLE | CHARACTER_MAXIMUM_LENGTH | COLUMN_DEFAULT | KEY_TYPE | REFERENCED_COLUMN | CHECK_CLAUSE |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Comment | varchar | YES | 500 |  |  |  |  |
| CreatedAt | datetime2 | NO |  | (sysdatetime()) |  |  |  |
| CustID | int | NO |  |  | FOREIGN KEY | CustID |  |
| CustID | int | NO |  |  | UNIQUE |  |  |
| ProductID | int | NO |  |  | FOREIGN KEY | ProductID |  |
| ProductID | int | NO |  |  | UNIQUE |  |  |
| Rating | int | NO |  |  |  |  | >=1 AND <=5 |
| ReviewID | int | NO |  |  | PRIMARY KEY |  |  |

Code sql:

```sql
create table REVIEW(
  ReviewID int not null primary key,
  CustID int not null,
  ProductID int not null,
  Rating int not null check(Rating>=1 and Rating <=5),
  Comment varchar(500),
  CreatedAt datetime2 not null default sysdatetime(),
  unique(CustID,ProductID),
  foreign key (CustID) references CUSTOMER(CustID),
  foreign key (ProductID) references PRODUCT(ProductID)
);
```