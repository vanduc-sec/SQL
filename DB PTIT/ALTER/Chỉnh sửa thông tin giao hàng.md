# Chỉnh sửa thông tin giao hàng

Trong cơ sở dữ liệu hiện tại, bảng **DeliveryOrders** đang được tạo như sau:

```
CREATE TABLE DeliveryOrders (
    order_item_id INT,
    order_id VARCHAR(50),
    customer_phone VARCHAR(50),
    address VARCHAR(255),
    shipping_method VARCHAR(50),
    shipping_fee INT,
    cod_amount INT,
    delivery_status VARCHAR(20),
    created_text VARCHAR(50),
    temp_note VARCHAR(255)
);
```

Thiết kế trên còn nhiều vấn đề:

**order_item_id**

- Mới chỉ là INT bình thường.
- Đây là mã chi tiết hàng giao trong từng đơn, dùng để phân biệt từng dòng dữ liệu.
- Cần được sử dụng để định danh duy nhất, **không được để trống** và **tự tăng** khi thêm bản ghi mới.
- Nên được dùng làm **khóa chính** của bảng.

**order_id**

- Đang là VARCHAR(50) nhưng không có ràng buộc gì.
- Mã đơn hàng là thông tin bắt buộc, nên cột này **không được để trống**.

**customer_phone**

- Đang là VARCHAR(50) nhưng có thể nhập thiếu hoặc để trống.
- Số điện thoại nhận hàng là bắt buộc, cần **không được để trống**; độ dài chuỗi thu gọn xuống 20 cho hợp lý.

**address**

- Đang là VARCHAR(255) cho phép để trống.
- Địa chỉ giao hàng là thông tin quan trọng, nên cột này cần **không được để trống**.

**shipping_method**

- Đang là VARCHAR(50) tự do, dễ nhập sai.
- Hệ thống chỉ hỗ trợ 3 phương thức giao hàng:
- 'STANDARD' (giao thường)
- 'EXPRESS' (giao nhanh)
- 'SAME_DAY' (giao trong ngày)
- Cần giới hạn giá trị theo 3 lựa chọn trên, **không được để trống**, mặc định là **'STANDARD'.**

**shipping_fee**

- Đang là INT, trong khi phí vận chuyển có thể cần phần thập phân.
- Cần chuyển sang kiểu số thực với tối đa 10 chữ số, trong đó 2 chữ số sau dấu phẩy thập phân, **không được để trống**, giá trị mặc định là **0**.

**cod_amount**

- Đang là INT, cũng có thể cần phần thập phân nếu có quy đổi tỷ giá.
- Nên chuyển sang kiểu số thực với tối đa 10 chữ số, trong đó 2 chữ số sau dấu phẩy thập phân, **không được để trống**, giá trị mặc định là **0**.

**delivery_status**

- Đang là VARCHAR(20) tự do.
- Hệ thống chỉ dùng các trạng thái sau cho quá trình giao hàng:
- 'PENDING' (chờ xử lý)
- 'SHIPPING' (đang giao)
- 'DELIVERED' (đã giao thành công)
- 'RETURNED' (bị hoàn về)
- 'CANCELLED' (đã hủy)
- Cần giới hạn theo các trạng thái trên, **không được để trống**, mặc định là **'PENDING'.**

**created_text**

- Đang là VARCHAR(50) nhưng đây là thời điểm tạo bản ghi giao hàng.
- Cần dùng kiểu ngày giờ (DATETIME) phù hợp, với giá trị mặc định là **thời điểm hiện tại** khi thêm dữ liệu.

**Thêm cột mới: updated_at**

- Cần thêm cột để lưu thời điểm cập nhật gần nhất của bản ghi giao hàng.
- Kiểu ngày giờ (DATETIME), có thể để trống nếu chưa từng cập nhật.

**temp_note**

- Là cột ghi chú tạm trong quá trình nhập liệu.
- Hiện tại không còn sử dụng nữa, nên cần **xóa khỏi bảng**.

**Yêu cầu:**

Dùng các câu lệnh SQL để thực hiện tất cả các thay đổi đã mô tả ở trên.

Code sql:

```sql
alter table DeliveryOrders
modify column order_item_id int not null auto_increment,
add primary key(order_item_id),
modify column order_id varchar(50) not null,
modify column customer_phone varchar(20) not null,
modify column address varchar(255) not null,
modify column shipping_method enum('STANDARD','EXPRESS','SAME_DAY') not null default 'STANDARD',
modify column shipping_fee decimal(10,2) not null default 0,
modify column cod_amount decimal(10,2) not null default 0,
modify column delivery_status enum('PENDING','SHIPPING','DELIVERED','RETURNED','CANCELLED') not null default 'PENDING',
modify column created_text datetime default current_timestamp,
add column updated_at datetime,
drop column temp_note;
```