Controller
=

Các việc **LÀM** trong Controller:

1. Nhận vào dữ liệu từ JSP (thông qua `r.equest.getParameter`), ép kiểu dữ liệu về đúng kiểu nếu cần (ví dụ `Integer.parseInt`)
2. Truyền dữ liệu vào cho Business
3. Nhận kết quả trả về từ Business
4. Trả kết quả về cho người dùng bằng JSP (dùng `r.equest.setAttribute` và `return new JspPage(...)`)

Các việc **KHÔNG LÀM** trong controller:

- Không tạo Entity
- Không xử lý các logic liên quan đến nghiệp vụ (không validate ở controller)

Ví dụ:
-

