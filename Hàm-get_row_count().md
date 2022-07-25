Hàm này được bổ sung từ v0.2.0-RC3, dùng để đếm số hàng có trong bảng với điều kiện cho trước.

**Cú pháp:**
```php
get_row_count(table_name, where)
```

**Trong đó:**
* **table_name**: tên bảng
* **where**: mảng điều kiện. Yêu cầu: mảng này bắt buộc phải có trường operator (>= , <= , > , <, =), nếu không có thì where tự hiểu là so sánh ngang bằng

**Ví dụ:**
```twig
{{get_row_count('chat', {'time':1658734776, 'operator':'>='})}}
```

Có thể nói, **get_row_count()** là một hàm mở rộng của [get_table_count()](https://github.com/dorew-site/dorew-site/wiki/H%C3%A0m:-get_table_count()).