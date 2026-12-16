# Chỉnh sửa thông tin bảng điểm khách hàng

Trong cơ sở dữ liệu hiện tại, bảng **LoyaltyPoints** đang được tạo như sau:

```
CREATE TABLE LoyaltyPoints (
    record_id INT,
    customer_id VARCHAR(50),
    points INT,
    type VARCHAR(20),
    created_at VARCHAR(50),
    expired_at VARCHAR(50),
    note_temp VARCHAR(255)
);
```

Tuy nhiên, thiết kế bảng trên còn chưa hợp lý:

**record_id**

- Mới chỉ là INT bình thường.
- Đây là mã định danh duy nhất cho mỗi giao dịch điểm.
- Cần dùng để phân biệt từng dòng dữ liệu, **không được để trống** và **tăng tự động** khi thêm bản ghi.
- Nên được sử dụng làm **khóa chính** của bảng.

**customer_id**

- Đang là VARCHAR(50) nhưng hệ thống lưu mã khách hàng dưới dạng số nguyên.
- Cần chuyển sang kiểu phù hợp với mã số khách hàng.
- Không được để trống vì mọi giao dịch điểm đều phải gắn với một khách hàng cụ thể.

**points**

- Đang là INT, trong khi số điểm có thể cần lưu chính xác hơn (ví dụ quy đổi từ tiền sang điểm, có thể cần phần thập phân).
- Cần chuyển sang kiểu số thực **DECIMAL(10,2)**.
- Không được để trống, nếu chưa có dữ liệu thì mặc định là **0**.

**type**

- Đang là VARCHAR(20) tự do, dễ nhập sai.
- Hệ thống chỉ quy ước 3 loại giao dịch điểm:
- 'EARN' (cộng điểm)
- 'REDEEM' (trừ điểm do đổi quà / giảm giá)
- 'ADJUST' (điều chỉnh thủ công)
- Cần giới hạn giá trị theo ba loại trên, **không được để trống**, mặc định là **'EARN'.**

**created_at**

- Đang là VARCHAR(50) nhưng đây là thời điểm phát sinh giao dịch điểm.
- Cần dùng kiểu ngày giờ (DATETIME) phù hợp, với giá trị mặc định là **thời điểm hiện tại** khi thêm bản ghi.

**expired_at**

- Đang là VARCHAR(50) trong khi đây là ngày hết hạn điểm.
- Cần chuyển sang kiểu ngày tháng thích hợp (DATE).
- Có thể để trống nếu giao dịch không có ngày hết hạn.

**Thêm cột mới: status**

- Cần thêm cột để thể hiện trạng thái của bản ghi điểm:
- 'ACTIVE' (điểm còn hiệu lực)
- 'EXPIRED' (điểm đã hết hạn)
- 'CANCELLED' (giao dịch bị hủy)
- Cột này phải **không được để trống**, giá trị mặc định là **'ACTIVE'.**

**note_temp**

- Là cột ghi chú tạm dùng trong quá trình xử lý dữ liệu.
- Hiện tại không còn sử dụng nữa, nên cần **xóa khỏi bảng**.

**Yêu cầu: Dùng các câu lệnh SQL để thực hiện tất cả các thay đổi đã mô tả ở trên.**

Code sql:

```sql
alter table LoyaltyPoints
modify column record_id int not null auto_increment,
add primary key(record_id),
modify column customer_id int not null,
modify column points decimal(10,2) not null default 0,
modify column type enum('EARN','REDEEM','ADJUST') not null default 'EARN',
modify column created_at datetime default current_timestamp,
modify column expired_at date,
add column status enum('ACTIVE','EXPIRED','CANCELLED') not null default 'ACTIVE',
drop column note_temp;
```