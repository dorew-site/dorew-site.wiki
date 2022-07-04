Hàm này trả về mảng dữ liệu của bảng với điều kiện cho trước.

**Cú pháp:**

```php
select_table_row_data(table_name, where_column_name, where_column_value)
```


**Ví dụ:**

```php
{% set user = select_table_row_data('users', 'nick', 'sei') %}
{{user.name}}

{{select_table_row_data('users', 'nick', 'sei').id}}
```
