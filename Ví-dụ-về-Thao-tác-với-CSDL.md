Thấy vài bác không hiểu nên @Moleys làm bài này.
Bác nào biết MySQL rồi nhìn là hiểu, cái này chế từ đó ra.

Dai muốn tạo 1 cái chat,  mỗi chat có tên người đăng, bình luận, thời gian

=> **chat_demo{name, comment, time}**

Dai muốn tất cả dữ liệu  đều không được NULL, thời gian là định dạng số (unix time), tên người đăng nhiều nhất 255 ký tự và không bao gồm tiếng Việt

Đọc về kiểu dự liệu của MySQl tại [https://openplanning.net/10321/du-lieu-va-cau-truc-trong-mysql](https://openplanning.net/10321/du-lieu-va-cau-truc-trong-mysql)

Ta có [cú pháp](https://github.com/dorew-site/dorew-site/wiki/H%C3%A0m:-create_table_with_column()):
```php
create_table_with_column(table_name, array_column)
```

=> Code như sau:
```php
{% set column_name = 'varchar(255) NOT NULL' %}
{% set column_time = 'int(11) NOT NULL' %}
{% set column_comment = 'text NOT NULL' %}
{% set structure = {'name':column_name,'time':column_time,'comment':column_comment} %}
{% do create_table_with_column('chat_demo', structure) %}
```


Thêm 1 nội dung chat vào nào:
đăng bởi **dai**, vào lúc **1654327631**, nội dung: **ahi ahi đồ gay**

Ta có [cú pháp](https://github.com/dorew-site/dorew-site/wiki/H%C3%A0m:-insert_row_array_table()):
```php
insert_row_array_table(table_name, array_row)
```

=> Code như sau:
```php
{% set array_row = {'name':'dai','comment':'ahi ahi đồ gay','time':'1654327631'} %}
{{insert_row_array_table('chat_demo', array_row)}}
```


Giờ @dai muốn sửa lại nội dung vừa gửi thành: ahihi đồ 3D, dựa vào thời gian

Ta có [cú pháp](https://github.com/dorew-site/dorew-site/wiki/H%C3%A0m:-update_row_table()):
```php
update_row_table(table_name, column_name, column_value, where_column_name, where_column_value)
```

=> Code như sau:
```php
update_row_table('chat_demo', 'ahihi đồ 3D', 'time', '1654327631')
```


Tự nhiên muốn xóa đi, dùng **time**để tìm
Ta có [cú pháp](https://github.com/dorew-site/dorew-site/wiki/H%C3%A0m:-delete_row_table()):
```php
delete_row_table(table_name, where_column_name, where_column_value)
```

=> Code như sau:
```php
delete_row_table('chat_demo', 'time', '1654327631')
```


Giới thiệu xong  thêm sửa xóa

Nhưng ở đây @dai thấy xài time nghu quá, nên quyết định tạo thêm cái cột ID vào cho  tiện. ID là số nên dùng int

Ta có [cú pháp](https://github.com/dorew-site/dorew-site/wiki/H%C3%A0m:-create_column_table()):
```php
create_column_table(table_name, column_name, column_type)
```

=> Code như sau:
```php
create_column_table('chat_demo', 'id',  "int(11) NOT NULL AUTO_INCREMENT")
```


Dùng AUTO_INCREMENT để tự tăng  id
giờ @dai  thêm 1 dòng mới với  code như lúc đầu thì id sẽ là 1, thêm cái nữa là 2.

Giờ in ngoài ngoài xem nào:

Ta có [cú pháp](https://github.com/dorew-site/dorew-site/wiki/H%C3%A0m:-select_table_data()):
```php
select_table_data(table_name, order, sort)
```

```php
{% set all_chat =  select_table_data('chat_demo') %}
{% for i in all_chat  %}    
<b>{{i.name}}</b>: {{i.comment}}<br/>    
{% endfor %}
```
 
Ví dụ vài cái thôi =)))