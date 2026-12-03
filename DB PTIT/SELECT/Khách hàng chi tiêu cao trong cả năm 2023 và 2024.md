# Khách hàng chi tiêu cao trong cả năm 2023 và 2024

Hệ thống bán hàng có 3 bảng:

**Bảng: Customer**

```
+--------------+----------------+
| Column Name  | Type           |
+--------------+----------------+
| CustID       | INT            |
| CustomerName | VARCHAR(100)   |
| City         | VARCHAR(50)    |
+--------------+----------------+
```

CustID là mã khách hàng, khóa chính, định danh duy nhất cho mỗi khách.

CustomerName là tên đầy đủ của khách hàng.

City là tên thành phố nơi khách hàng sinh sống.

Mỗi hàng trong bảng này thể hiện một khách hàng cùng thông tin cơ bản của họ.

**Bảng: SaleOrder**

```
+--------------+----------------+
| Column Name  | Type           |
+--------------+----------------+
| OrderID      | INT            |
| CustID       | INT            |
| OrderDate    | DATE           |
+--------------+----------------+
```

OrderID là mã đơn hàng, khóa chính.

CustID là mã khách hàng đã tạo đơn, INT, là khóa ngoại tham chiếu đến CustID trong bảng Customer.

OrderDate là ngày tạo đơn hàng.

Mỗi hàng trong bảng này thể hiện một đơn hàng cụ thể của một khách tại một thời điểm.

**Bảng: Payment**

```
+--------------+----------------+
| Column Name  | Type           |
+--------------+----------------+
| PaymentID    | INT            |
| OrderID      | INT            |
| Amount       | DECIMAL(10,2)  |
| Status       | ENUM/VARCHAR   |
+--------------+----------------+
```

PaymentID là mã thanh toán, khóa chính.

OrderID là mã đơn hàng được thanh toán, INT, là khóa ngoại tham chiếu đến OrderID trong bảng SaleOrder.

Amount là số tiền của lần thanh toán đó.

Status là trạng thái thanh toán, ví dụ: 'PAID', 'PENDING', 'FAILED'.

Mỗi hàng trong bảng này thể hiện một lần thanh toán gắn với một đơn hàng cụ thể.

**Yêu cầu:**

Liệt kê các khách hàng (CustID, CustomerName) thỏa mãn đồng thời hai điều kiện: Tổng số tiền đã thanh toán thành công (Status = 'PAID') trong năm 2023 và 2024 của khách đó lớn hơn hoặc bằng 500.

**Ví dụ:**

Customer

```
+--------+----------------+---------+
| CustID | CustomerName   | City    |
+--------+----------------+---------+
| 1      | Nguyen Van A   | Ha Noi  |
| 2      | Tran Thi B     | Da Nang |
| 3      | Le Van C       | HCM     |
+--------+----------------+---------+
```

SaleOrder

```
+---------+--------+------------+
| OrderID | CustID | OrderDate  |
+---------+--------+------------+
| 10      | 1      | 2023-01-10 |
| 11      | 1      | 2024-02-20 |
| 12      | 2      | 2023-03-15 |
| 13      | 3      | 2024-04-01 |
+---------+--------+------------+
```

Payment

```
+-----------+---------+--------+--------+
| PaymentID | OrderID | Amount | Status |
+-----------+---------+--------+--------+
| 100       | 10      | 600.00 | PAID   |  -- A, 2023
| 101       | 11      | 700.00 | PAID   |  -- A, 2024
| 102       | 12      | 400.00 | PAID   |  -- B, 2023 ( <500 )
| 103       | 13      | 800.00 | PAID   |  -- C, 2024
+-----------+---------+--------+--------+
```

Kết quả mong muốn:

```
+--------+----------------+
| CustID | CustomerName   |
+--------+----------------+
| 1      | Nguyen Van A   |
+--------+----------------+
```

Code sql:

```sql
select c.CustID,c.CustomerName from Customer c
join SaleOrder s on c.CustID=s.CustID
join Payment p on s.OrderID=p.OrderID
where p.Status='PAID' and year(s.OrderDate) in (2023,2024)
group by c.CustID,c.CustomerName 
having sum(case when year(s.OrderDate)=2023 then p.Amount else 0 end) >=500
and sum(case when year(s.OrderDate)=2024 then p.Amount else 0 end) >=500;
```