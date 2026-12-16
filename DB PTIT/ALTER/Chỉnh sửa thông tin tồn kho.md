# Chỉnh sửa thông tin tồn kho

Trong cơ sở dữ liệu hiện tại, bảng **Inventory** được tạo như sau:

```
CREATE TABLE Inventory (
    item_id INT,
    product_code VARCHAR(50),
    warehouse_code VARCHAR(50),
    quantity INT,
    unit_price INT,
    status VARCHAR(20),
    last_updated VARCHAR(50),
    temp_col VARCHAR(100)
);
```

Thiết kế trên còn nhiều vấn đề:

**item_id**

- Mới chỉ là INT bình thường.
- Cần dùng làm **khóa chính** và **không được để trống**.

**quantity**

- Chưa có ràng buộc, nhưng số lượng tồn kho phải luôn có, mặc định là 0.

**unit_price**

- Đang là INT, trong khi giá có thể có phần thập phân.
- Cần đổi sang kiểu **DECIMAL(10,2)** không được để trống với giá trị mặc định là ****0.

**status**

- Đang là VARCHAR(20) tự do, dễ nhập sai.
- Hệ thống chỉ quy ước 3 trạng thái:
- 'IN_STOCK' (còn hàng)
- 'OUT_OF_STOCK' (hết hàng)
- 'STOPPED' (ngừng kinh doanh)
- Cần dùng **ENUM,** không được để trống, mặc định là **'IN_STOCK'**.

**last_updated**

- Đang là VARCHAR(50) nhưng đây là thời điểm cập nhật tồn kho.
- Cần đổi sang **DATETIME** với giá trị mặc định là **CURRENT_TIMESTAMP**.

Thêm cột **note** để ghi chú nội bộ

- Kiểu **VARCHAR(255)**, cho phép để trống.

**temp_col**

- Là cột tạm, hiện không dùng nữa.
- Cần **xóa cột này khỏi bảng**.

**Yêu cầu:** Dùng các câu lệnh sql để thực hiện các thay đổi trên.

Code sql:

```sql
alter table Inventory
modify column item_id int not null,
add primary key(item_id),
modify column quantity int not null default 0,
modify column unit_price decimal(10,2) not null default 0,
modify column status enum('IN_STOCK','OUT_OF_STOCK','STOPPED') not null default 'IN_STOCK',
modify column last_updated datetime default current_timestamp,
add column note varchar(255),
drop column temp_col;
```