Hàm này trả về danh sách mảng dữ liệu có trong bảng. Các hàm **select** hường sử dụng kèm với thẻ **for**.

**Cú pháp:**

```php
select_table_data(table_name, order, sort)
```


Trong đó:
- **table_name**: tên bảng
- **order**: xếp theo điều kiện
- **sort**: thứ tự sắp xếp (asc, desc)

**Ví dụ:**
Khi không truyền dữ liệu vào **order** và **sort**, chúng sẽ được hiểu tương ứng như '**id**' và '**asc**'

```php
{% for i in select_table_data('chat_demo') %}
  <b>{{i.name}}</b>: {{i.comment}}<br/>
{% endfor %}
```
