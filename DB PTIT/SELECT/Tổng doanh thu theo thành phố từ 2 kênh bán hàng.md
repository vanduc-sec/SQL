# Tổng doanh thu theo thành phố từ 2 kênh bán hàng

Một hệ thống bán hàng ghi nhận doanh thu từ hai kênh:

- Bán hàng Online.
- Bán hàng tại cửa hàng (Store).

Dữ liệu được lưu ở 2 bảng:

**Bảng: OnlineOrder**

```
+--------------+----------------+
| Column Name  | Type           |
+--------------+----------------+
| OnlineID     | INT            |
| OrderDate    | DATE           |
| City         | VARCHAR(50)    |
| Amount       | DECIMAL(10,2)  |
+--------------+----------------+
```

OnlineID là mã đơn online, khóa chính, INT.

OrderDate là ngày tạo đơn online.

City là thành phố nơi khách đặt đơn hàng.

Amount là số tiền của đơn hàng online (đã quy đổi về một đơn vị tiền thống nhất).

Mỗi hàng trong bảng này thể hiện một đơn hàng phát sinh qua kênh bán hàng online.

**Bảng: StoreOrder**

```
+--------------+----------------+
| Column Name  | Type           |
+--------------+----------------+
| StoreID      | INT            |
| SaleDate     | DATE           |
| City         | VARCHAR(50)    |
| Amount       | DECIMAL(10,2)  |
+--------------+----------------+
```

StoreID là mã hóa đơn bán tại cửa hàng, khóa chính, INT.

SaleDate là ngày xuất hóa đơn tại cửa hàng.

City là thành phố nơi cửa hàng thực hiện giao dịch.

Amount là số tiền của hóa đơn bán tại cửa hàng.

Mỗi hàng trong bảng này thể hiện một giao dịch phát sinh tại điểm bán trực tiếp.

**Yêu cầu:**

Hãy liệt kê tổng doanh thu theo từng thành phố, lấy từ cả hai kênh OnlineOrder và StoreOrder và sắp xếp theo thứ tự thành phố tăng dần.

**Ví dụ:**

OnlineOrder

```
+----------+------------+----------+---------+
| OnlineID | OrderDate  | City     | Amount  |
+----------+------------+----------+---------+
| 1        | 2024-01-01 | Ha Noi   | 100.00  |
| 2        | 2024-01-02 | Ha Noi   | 200.00  |
| 3        | 2024-01-03 | Da Nang  | 150.00  |
+----------+------------+----------+---------+
```

StoreOrder

```
+---------+------------+----------+---------+
| StoreID | SaleDate   | City     | Amount  |
+---------+------------+----------+---------+
| 10      | 2024-01-01 | Ha Noi   | 300.00  |
| 11      | 2024-01-02 | Da Nang  | 100.00  |
| 12      | 2024-01-03 | Hue      | 250.00  |
+---------+------------+----------+---------+
```

Kết quả:

```
+----------+--------------+
| City     | TotalRevenue |
+----------+--------------+
| Da Nang  | 250.00       |
| Ha Noi   | 600.00       |
| Hue      | 250.00       |
+----------+--------------+
```

Code sql:

```sql
select City,sum(Amount) as TotalRevenue
from(
  select City,Amount from OnlineOrder
  union all
  select City,Amount from StoreOrder
) as total
group by City
order by City asc;
```