## Yêu cầu của server side validation bao gồm:

1. Các quy tắc validate phải giống với client side validation
2. Submit form lỗi thì hiển thị thông báo lỗi ở trên cùng trang JSP cũ
3. Các field đã nhập phải giữ nguyên giá trị như trước khi nhập


Xem ví dụ ở Customer/Create contract.

# Một số lưu ý:

### Xem tất cả các validate annotation được hỗ trợ bởi Hibernate Validator
- Trang chủ của thư viện Hibernate Validator: http://hibernate.org/validator/
- Các validate annotation được hỗ trợ sẵn: https://docs.jboss.org/hibernate/validator/4.0.1/reference/en/html_single/#table-builtin-constraints

Ngoài các annotation được hỗ trợ sẵn, nếu muốn dùng các annotation nâng cao hơn thì phải viết thêm hàm validate, xem phần dưới (không dùng Custom Annotation vì rất phức tạp).

### Hiển thị giá trị cũ của kiểu `Timestamp`
Để hiển thị giá trị cũ của kiểu `Timestamp` (tương đương với `input type="date"` bên JSP) thì cần phải format ở trang JSP:

```jsp
    <input id="startDate" name="contract:startDate" class="form-control input-md"
           type="date" required
           value="<fmt:formatDate value="${submitted.startDate}" pattern="yyyy-MM-dd" />"/>
```

### Thêm các điều kiện validate phức tạp
Trong CreateContractDto thêm vào một hàm và đặt annotation `@AssertTrue` vào, xem hai ví dụ bên dưới.

```java
    @AssertTrue(message = "Mã khách hàng không tồn tại")
    private boolean isNotExisted() {
        CustomerDao customerDao = new CustomerDao();
        return customerCode != null && customerDao.read(customerCode) != null;
    }
    
    @AssertTrue(message = "Thời điểm có hiệu lực phải sau thời điểm hết hiệu lực")
    private boolean isValidDate() {
        return expiredDate.after(startDate);
    }
```

