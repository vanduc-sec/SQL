# Thêm danh sách khách hàng VIP theo tổng chi tiêu năm 2024

Hệ thống bán hàng có 3 bảng:

**Bảng: Customer**

```
+--------------+--------------+
| Column Name  | Type         |
+--------------+--------------+
| CustID       | INT          |
| CustomerName | VARCHAR(100) |
| City         | VARCHAR(50)  |
+--------------+--------------+
```

CustID là mã khách hàng, khóa chính, dùng để định danh duy nhất từng khách.

CustomerName là tên đầy đủ của khách hàng, yêu cầu luôn có giá trị.

City là thành phố nơi khách hàng sinh sống.

Mỗi hàng trong bảng này thể hiện thông tin cơ bản của một khách hàng.

**Bảng: SaleOrder**

```
+--------------+----------------+
| Column Name  | Type           |
+--------------+----------------+
| OrderID      | INT            |
| CustID       | INT            |
| OrderDate    | DATE           |
| TotalAmount  | DECIMAL(10,2)  |
+--------------+----------------+
```

OrderID là mã đơn hàng, khóa chính của bảng.

CustID là mã khách đã tạo đơn, là khóa ngoại tham chiếu đến CustID trong bảng Customer.

OrderDate là ngày tạo đơn hàng.

TotalAmount là tổng tiền của đơn hàng, lưu với hai chữ số thập phân.

Mỗi hàng trong bảng này thể hiện một đơn hàng của một khách hàng cụ thể.

**Bảng: VipCustomer**

```
+-----------------+----------------+
| Column Name     | Type           |
+-----------------+----------------+
| CustID          | INT            |
| CustomerName    | VARCHAR(100)   |
| City            | VARCHAR(50)    |
| TotalSpent2024  | DECIMAL(10,2)  |
+-----------------+----------------+
```

CustID là mã khách hàng VIP, khóa chính, đồng thời là khóa ngoại tham chiếu đến CustID trong bảng Customer.

CustomerName là tên khách hàng được gắn nhãn VIP, sao chép từ bảng Customer tại thời điểm ghi nhận.

City là thành phố của khách hàng VIP, cũng sao chép từ bảng Customer.

TotalSpent2024 là tổng tiền mà khách chi tiêu trong năm 2024, tính từ các đơn hàng trong bảng SaleOrder.

Mỗi hàng trong bảng này thể hiện một khách hàng được xếp vào nhóm VIP theo tổng chi tiêu năm 2024.

**Yêu cầu:**

Thêm vào bảng VipCustomer những khách hàng thỏa mãn đồng thời:

- Tổng tiền các đơn hàng trong năm 2024 với OrderDate thuộc năm 2024 lớn hơn hoặc bằng 2000.

Code sql:

```sql
insert into VipCustomer(CustID,CustomerName,City,TotalSpent2024)
select c.CustID,c.CustomerName,c.City,sum(s.TotalAmount) as TotalSpent2024
from Customer c
join SaleOrder s on c.CustID=s.CustID
where year(s.OrderDate)=2024
group by c.CustID,c.CustomerName,c.City
having sum(s.TotalAmount)>=2000;
```