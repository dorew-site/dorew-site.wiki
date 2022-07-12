Hàm này được bổ sung từ [v0.2.0-RC2](https://github.com/dorew-site/dorew-site/releases/tag/v0.2.0-RC2), dùng để đổi tên bảng dữ liệu.

**Cú pháp**
```php
rename_table(current_table_name, new_table_name)
```

**Trong đó:**
- **current_table_name**: tên bảng hiện tại
- **new_table_name**: tên bảng mới

Hàm này chỉ hoạt động khi và chỉ khi bảng `current_table_name` có tồn tại, nếu không, hàm sẽ trả về thông báo:
```
Table `current_table_name` does not exist
```

**Ví dụ:**
```twig
{{rename_table('test','chat_demo')}}
{# trả về: Table `test` renamed to `chat_demo` #}
{# khi sử dụng hàm với thẻ do, thông báo trên sẽ không được hiển thị #}
```