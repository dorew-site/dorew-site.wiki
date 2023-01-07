```html
{% block upload_file %}
{#cũ: sử dụng gdrive,xtgem,ntf#}
{#hiện tại: file-sys#}
{% from '_functions' import size %}
{% set maxAllow = upload_maxSizeAllow() %}
<style>#edit-info .menu:hover{background:#fff}#edit-info #edit-avt{border:.5px solid #000;border-radius:100%;width:58px;height:58px}@media (min-width:656px){.e1{width:20%;text-align:right}.e3{width:20%;text-align:left}}@media (max-width:655px){table,tr,td{display:block;width:100%}.e1,.e3{width:100%;font-weight:700}.e2{width:100%}}@media (max-width:480px){ #edit-info #edit-avt{width:37px;height:37px}@media (max-width:335px){ #edit-info #edit-avt{width:30px;height:30px}</style>
<div class="mainblok">
  <div class="phdr"><i class="fa fa-cloud-upload" aria-hidden="true"></i> Tải lên tập tin (Tối đa {{size(maxAllow)}})</div>
  {% if request_method()|lower == 'post' %}
  	{% if get_post('filename') != null and get_post('filesize') != null %}
  		{% if get_post('status') == 'public' %}
  			{% set status = 'public' %}
  		{% else %}
  			{% set status = 'private' %}
  		{% endif %}
		{% set row_file = {"time":"now"|date('U'),"filename":get_post('filename'),"filepath":get_post('filepath'),"filesize":get_post('filesize'),"author":is_login(),"price":get_post('price')|default(0),"saleoff":get_post('saleoff')|default(0),"condition":get_post('condition')|default(0),"mua":'',"blogid":blog.id,"status":status} %}
		{% do insert_row_array_table('file', row_file) %}
  		{{redirect(uri_manager)}}
  	{% endif %}
  {% endif %}
  <div class="menu" style="text-align:center;font-weight:700">{{title}}</div>
  <div class="menu"><form id="form" method="post" action="">
    <center><div style="margin: 5px;" id="getLoad"></div></center>
    <table width="100%" id="textUpload">
      <tr>
        <td class="e1" valign="center">Trạng thái: </td><td class="w3-left-align e2"><p><select name="status" class="form-control"><option value="private">Người dùng đã mua tập tin thì có thể tải về</option><option value="public">Ai cũng có thể tải về tập tin này</option></select></p></td>
      </tr>
      <tr>
        <td class="e1" valign="top">Giá gốc của file: </td><td class="w3-left-align e2"><input type="number" name="price" min="0" max="50000" value="10" class="form-control"/></td>
      </tr>
      <tr>
        <td class="e1" valign="top">Giá file sau khi được giảm: </td><td class="w3-left-align e2"><input type="number" name="saleoff" min="0" max="50000" value="10" class="form-control"/><i>(áp dụng cho bản cập nhật của file ID)</i></td>
      </tr>
      <tr>
        <td class="e1" valign="top">ID File của bản cập nhật trước đó: </td><td class="w3-left-align e2"><input type="number" name="condition" min="0" value="0" class="form-control"/><i>(nếu không có thì có thể bỏ qua)</i></td>
      </tr>
    </table>
    <div style="text-align:center">
      <br/><input id="uploadfile" type="file" name="file"/>
    </div>
    <input id="filename" name="filename" type="hidden" value=""/>
    <input id="filesize" name="filesize" type="hidden" value=""/>
    <input id="filepath" name="filepath" type="hidden" value=""/>
    {#<br/><label id="txtUpload"></label><br/>#}
    <p style="text-align:center">
      <button type="button" id="btnUpload" class="btn btn-primary btn-block" onclick="frUpload()">Tải lên</button>
    </p>
  </form></div>
</div>
<script>
    function frUpload() {
        var file = document.getElementById("uploadfile").files[0];
        if (file.size > "{{upload_maxSizeAllow()}}") {
            ErrUpload("size");
        } else {
            var formdata = new FormData();
            formdata.append("file", file);
            var xhr = new XMLHttpRequest();
            xhr.open("POST", "/app.js.get?name=file-sys&input=file");
            xhr.upload.onprogress = function (e) {
                if (e.lengthComputable) {
                    var getLoad = document.getElementById("getLoad"),
                        percentComplete = Math.floor((e.loaded / e.total) * 100);
                    getLoad.innerHTML = '<img src="https://svgshare.com/i/Xuv.svg" width="75px" /><br /><span style="font-size: 16px;">Đang tải lên: ' + Math.round(percentComplete) + '%</span>';
                }
            };
            xhr.onload = function () {
                if (this.error == true) {
                    ErrUpload(this.result);
                } else {
                    var obj = JSON.parse(this.response);
                    var result = obj.info;
                    document.getElementById('filename').value = result.save_name;
                    document.getElementById('filesize').value = result.size;
                    document.getElementById('filepath').value = result.path;
                    document.getElementById("form").submit();
                }
            };
            xhr.send(formdata);
        }
    }

    function ErrUpload(status) {
        if (status == 'size') {
            var alert = 'Tải lên thất bại. Kích thước tập tin vượt quá giới hạn!';
        } else if (status == 'selection') {
            var alert = 'Vui lòng chọn tập tin!';
        } else {
            var alert = 'Lỗi tải lên!';
        }
        alert(alert);
    }
</script>
{% endblock %}
```