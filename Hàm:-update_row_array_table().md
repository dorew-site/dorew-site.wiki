Cách hoạt động của hàm này giống với hàm [update_row_table](https://github.com/dorew-site/dorew-site/wiki/H%C3%A0m:-update_row_table()), nhưng hàm này cho phép cập nhật nhiều dữ liệu tương ứng với các cột cho trước.

**Cú pháp:**
```php
update_row_array_table(table_name, array_row, where_column_name, where_column_value)
```

Trong đó:
- **table_name**: tên bảng
- **array_row**: mảng giá trị của hàng, tương ứng với các cột cho trước
- **where_column_name**, **where_column_value**: điều kiện cho trước