Các field `attachment` chỉ lưu URL, file sẽ được upload là lưu trữ trên một dịch vụ bên ngoài (là http://filepicker.com)

Cách gắn nút upload:

1. Đặt input của file là `type="hidden"`
```jsp
<input id="attachment" name="compensation:attachment" class="form-control input-md"
       type="hidden" maxlength="255">
```
2. Đặt thêm một thẻ `<img>` để chứa hình preview.
```jsp
<img id="imgAttachment" height="100px" src=""/>
```

3. Gắn nút Upload kèm theo script xử lý.

```jsp
<script type="text/javascript" src="//api.filepicker.io/v2/filepicker.js"></script>
<input type="filepicker" data-fp-apikey="AEbPPQfPfRHqODjEl5AZ2z"
       onchange="$('#imgAttachment').attr('src', event.fpfile.url);$('#attachment').val(event.fpfile.url);">
```

Để ý dòng `onchange="$('#imgAttachment').attr('src', event.fpfile.url);$('#attachment').val(event.fpfile.url);"` đó là gắn link vào thẻ `input` và thẻ `img`.

Xong. Lúc nhấn nút chọn file thì file sẽ được upload và trả về link, lúc lưu xuống database sẽ lưu link đó lại.

Toàn bộ code sẽ nhìn giống như bên dưới:

```jsp
<!-- Attachment -->
<div class="form-group">
    <label class="col-sm-4 control-label" for="attachment">Văn bản đính kèm</label>

    <div class="col-sm-6">
        <input id="attachment" name="compensation:attachment" class="form-control input-md"
               type="hidden" maxlength="255">

        <img id="imgAttachment" height="100px" src=""/>
        <script type="text/javascript" src="//api.filepicker.io/v2/filepicker.js"></script>

        <input type="filepicker" data-fp-apikey="AEbPPQfPfRHqODjEl5AZ2z"
               onchange="$('#imgAttachment').attr('src', event.fpfile.url);$('#attachment').val(event.fpfile.url);">
    </div>
</div>
```