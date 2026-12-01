# Supplier cung cấp nhiều sản phẩm Electronics

Hệ thống quản lý cung ứng có 4 bảng sau:

**Bảng: Category**

```
+----------+--------------+
| Cột      | Kiểu dữ liệu |
+----------+--------------+
| CatID    | INT          |
| CatName  | VARCHAR(100) |
+----------+--------------+
```

CatID là mã danh mục, khóa chính, định danh duy nhất cho từng loại hàng.

CatName là tên danh mục, ví dụ: 'Electronics', 'Furniture', 'Books',...

**Bảng: Product**

```
+----------+----------------+
| Cột      | Kiểu dữ liệu   |
+----------+----------------+
| PID      | INT            |
| Title    | VARCHAR(100)   |
| Price    | DECIMAL(10,2)  |
| CatID    | INT            |
+----------+----------------+
```

PID là mã sản phẩm, khóa chính.

Title là tên sản phẩm.

Price là đơn giá sản phẩm.

CatID là mã danh mục, khóa ngoại tham chiếu đến CatID trong bảng Category.

Mỗi hàng trong bảng Product thể hiện một sản phẩm thuộc một danh mục nào đó.

**Bảng: Supplier**

```
+----------+----------------+
| Cột      | Kiểu dữ liệu   |
+----------+----------------+
| SID      | INT            |
| SName    | VARCHAR(100)   |
+----------+----------------+
```

SID là mã nhà cung cấp, khóa chính.

SName là tên nhà cung cấp.

Mỗi hàng trong bảng Supplier thể hiện một nhà cung cấp cụ thể.

**Bảng: Supply**

```
+----------+----------------+
| Cột      | Kiểu dữ liệu   |
+----------+----------------+
| SID      | INT            |
| PID      | INT            |
| Price    | DECIMAL(10,2)  |
+----------+----------------+
```

SID là mã nhà cung cấp, khóa ngoại tham chiếu đến SID trong bảng Supplier.

PID là mã sản phẩm, khóa ngoại tham chiếu đến PID trong bảng Product.

Price là đơn giá mà nhà cung cấp cung cấp sản phẩm đó.

Khóa chính của bảng Supply là (SID, PID).

Mỗi hàng thể hiện một quan hệ **“supplier cung cấp một sản phẩm với một đơn giá cụ thể”.**

**Yêu cầu:**

Tìm các nhà cung cấp (SID, SName) cung cấp **ít nhất 2 sản phẩm** thuộc CATEGORY có tên **Electronics.**

**Ví dụ:**

Category

```
+-------+-------------+
| CatID | CatName     |
+-------+-------------+
| 10    | Electronics |
| 21    | Furniture   |
+-------+-------------+
```

Product

```
+-----+------------------+--------+-------+
| PID | Title            | Price  | CatID |
+-----+------------------+--------+-------+
| 1   | TV               | 500.00 | 10    |
| 2   | Laptop           | 900.00 | 10    |
| 3   | Sofa             | 300.00 | 21    |
+-----+------------------+--------+-------+
```

Supplier

```
+-----+----------------+
| SID | SName          |
+-----+----------------+
| 100 | Tech Shop      |
| 200 | Home Store     |
+-----+----------------+
```

Supply

```
+-----+-----+--------+
| SID | PID | Price  |
+-----+-----+--------+
| 100 | 1   | 480.00 |
| 100 | 2   | 880.00 |
| 200 | 3   | 290.00 |
+-----+-----+--------+
```

Kết quả mong muốn:

```
+-----+----------+
| SID | SName    |
+-----+----------+
| 100 | Tech Shop|
+-----+----------+
```

Code sql:

```sql
select s.SID,s.SName from Supplier s
join Supply s2 on s.SID=s2.SID
join Product p on s2.PID=p.PID
join Category c on p.CatID=c.CatID
where c.CatName='Electronics'
group by s.SID,s.SName
having count(p.CatID)>=2;
```