# Sửa dữ liệu sai trong bảng

**Bảng party_guests:**

**Trong quá trình thiết kế cơ sở dữ liệu cho một buổi tiệc, bảng** party_guests đã được tạo để quản lý danh sách khách mời, bao gồm thông tin về mã định danh khách mời, tên, tuổi và số lượng đồ uống mà họ đã đặt trước. Tuy nhiên, do một số nhầm lẫn trong quá trình thiết kế, **kiểu dữ liệu của một vài trường đã bị nhập sai**. Nhiệm vụ của bạn là **sửa lại kiểu dữ liệu** cho các trường này để bảng hoạt động chính xác.

#### Cấu trúc bảng party_guests hiện tại:

- <u>***guest_id (INT, khóa chính)***</u>: Mã định danh duy nhất cho mỗi khách.
- <u>***guest_name (VARCHAR(100))***</u>: Tên của khách mời.
- <u>***age (VARCHAR(3))***</u>: Tuổi của khách. (Lỗi: Kiểu dữ liệu này cần là INT để lưu tuổi).
- <u>***rsvp (BOOLEAN)***</u>: Khách có tham gia hay không (TRUE/FALSE).
- <u>***drinks_count (VARCHAR(5))***</u>: Số lượng đồ uống khách đã đặt trước. (Lỗi: Kiểu dữ liệu này cần là INT vì nó là số lượng).

### Nhiệm vụ của bạn:

**Sửa lỗi kiểu dữ liệu** cho các trường age và drinks_count như sau:

- Thay đổi kiểu dữ liệu của cột age từ <u>***VARCHAR(3)***</u> sang <u>***INT***</u>.
- Thay đổi kiểu dữ liệu của cột drinks_count từ <u>***VARCHAR(5)***</u> sang <u>***INT***</u>.

| COLUMN_NAME | COLUMN_TYPE | IS_NULLABLE | CHARACTER_MAXIMUM_LENGTH | COLUMN_DEFAULT | KEY_TYPE | REFERENCED_COLUMN |
| --- | --- | --- | --- | --- | --- | --- |
| `age` | `int` | YES |  |  |  |  |
| `drinks_count` | `int` | YES |  |  |  |  |
| `guest_id` | `int` | NO |  |  | PRIMARY KEY |  |
| `guest_name` | `varchar(100)` | YES | 100 |  |  |  |
| `rsvp` | `tinyint(1)` | YES |  |  |  |  |

Code sql:

```sql
alter table party_guests
modify column age int,
modify column drinks_count int;
```