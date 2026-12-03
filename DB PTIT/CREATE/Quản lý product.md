# Quản lý product

Bạn được giao nhiệm vụ quản lý thông tin về **sản phẩm** trong một cửa hàng bán lẻ. Hãy tạo một bảng để lưu trữ thông tin chi tiết về sản phẩm. Bạn cần tạo bảng **products** với các yêu cầu sau:

1. **Tên bảng**: products
2. **Các cột**:
- product_id: ID của sản phẩm (kiểu INT, tự động tăng và là khóa chính).
- product_name: Tên của sản phẩm (kiểu VARCHAR(255), không được để trống).
- category: Danh mục của sản phẩm (kiểu VARCHAR(100)).
- price: Giá của sản phẩm (kiểu DECIMAL(10, 2)).
- stock_quantity: Số lượng sản phẩm còn trong kho (kiểu INT).
- created_at: Ngày sản phẩm được thêm vào (kiểu TIMESTAMP, mặc định là thời gian hiện tại).

### Yêu cầu:

- Tạo bảng này trong cơ sở dữ liệu để tạo bảng products theo yêu cầu trên.

Code sql:

```sql
create table products(
  product_id int auto_increment primary key,
  product_name varchar(255) not null,
  category varchar(100),
  price decimal(10,2),
  stock_quantity int,
  created_at timestamp default current_timestamp
)
```