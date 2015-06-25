# Yêu cầu của server side validation bao gồm:

1. Các quy tắc validate phải giống với client side validation
2. Submit form lỗi thì hiển thị thông báo lỗi ở trên cùng trang JSP cũ
3. Các field đã nhập phải giữ nguyên giá trị như trước khi nhập

Xem ví dụ ở Customer/Create contract.

# Cách implement server side validation

## Bước 1: Đặt validation annotation
Ở các DTO, đặt validation annotation và các hàm validate bổ sung nếu cần thiết:

Ví dụ file `CreateContractDto.java`
```java
public class CreateContractDto {
        @NotEmpty(message = "Mã khách khàng không được để trống")
        // Mã khách hàng không tồn tại: @see {@link isNotExisted}
        private String customerCode;
        @NotNull(message = "Loại hợp đồng không được để trống")
        private Integer contractTypeId;
        @NotNull(message = "Thời điểm có hiệu lực không được để trống")
        private Timestamp startDate;
        @NotNull(message = "Thời điểm hết hiệu lực không được để trống")
        private Timestamp expiredDate;
        @NotNull(message = "Phí bảo hiểm không được để trống")
        private Float contractFee;
        @NotEmpty(message = "Biển số xe không được để trống")
        @Size(min = 4, max = 15, message = "Biển số xe phải có từ {min} đến {max} ký tự")
        private String plate;
        @NotEmpty(message = "Nhãn hiệu xe không được để trống")
        @Size(min = 2, max = 20, message = "Nhãn hiệu xe phải có từ {min} đến {max} ký tự")
        private String brand;
        private String modelCode;
        private String vehicleType;
        private String color;
        @NotEmpty(message = "Số máy không được để trống")
        @Size(min = 2, max = 20, message = "Số máy phải có từ {min} đến {max} ký tự")
        private String engine;
        @NotEmpty(message = "Số khung không được để trống")
        @Size(min = 2, max = 20, message = "Số khung phải có từ {min} đến {max} ký tự")
        private String chassis;
        @NotEmpty(message = "Dung tích không được để trống")
        @Size(min = 2, max = 20, message = "Dung tích phải có từ {min} đến {max} ký tự")
        private String capacity;
        @Range(min = 1900, max = 2200, message = "Năm sản xuất phải có giá trị từ {min} đến {max}")
        private Integer yearOfManufacture;
        private Integer weight;
        private Integer seatCapacity;
        @NotNull(message = "Ngày nộp phí không được để trống")
        private Timestamp paidDate;
        @NotNull(message = "Phí bảo hiểm không được để trống")
        private Float amount;

        @AssertTrue(message = "Mã khách hàng không tồn tại")
        private boolean isNotExisted() {
            CustomerDao customerDao = new CustomerDao();
            return customerCode != null && customerDao.read(customerCode) != null;
        }

        @AssertTrue(message = "Thời điểm có hiệu lực phải sau thời điểm hết hiệu lực")
        private boolean isValidDate() {
            return expiredDate.after(startDate);
        }


        public CreateContractDto() {
        }

        // Getters và setters
    }
```

## Bước 2: Gọi hàm validate ở controller, trả về lỗi nếu validate thất bại
Ví dụ file `staff/ContractController.java`, đọc comment bên dưới để hiểu rõ.

```java
    public ResponseObject postCreate(R r) {
        // Get contract information
        CreateContractDto dto = (CreateContractDto) r.ead.entity(CreateContractDto.class, "contract");
    
        // Gọi hàm validate ở đây
        List errors = r.ead.validate(dto);

        // Nếu có lỗi khi validate
        if (errors.size() > 0) {
            // Gửi lỗi về trang JSP
            r.equest.setAttribute("validateErrors", errors);
            // Gửi dữ liệu mà người dùng đã nhập về trang JSP, gán vào biết submitted
            r.equest.setAttribute("submitted", dto);
            // trả về trang getCreate (là hàm để hiện ra trang JSP create contract)
            return getCreate(r);
        }

        // Nếu code chạy được tới đây có nghĩa là không có lỗi validation
        // Làm tiếp các code bussiness ở dưới

        // Call to business object
        StaffBusiness staffBus = new StaffBusiness();
        ContractEntity result = staffBus.createContract(dto);

        if (result != null) {
            // Return Success JSP Page
            ContractEntity createdContract = staffBus.getContractDetail(result.getContractCode());
            r.equest.setAttribute("CREATED", createdContract);
            return new JspPage("staff/create-contract-success.jsp");
        } else {
            msg = "Tạo hợp đồng thất bại, vui lòng thử lại hoặc liên hệ IT";
            r.equest.setAttribute("MESSAGE", msg);
            return new JspPage("staff/message.jsp");
        }
    }
```

## Bước 3: Ở trang JSP hiện lỗi validate nếu có. Hiện dữ liệu cũ mà người dùng đã nhập.

Ví dụ trang `staff/create-contract.jsp`.

Hiện lỗi validate, `validateErrors` là kiểu `List<String>`:

```jsp
<c:if test="${not empty validateErrors}">
    <div class="text-danger">
        <ul>
            <c:forEach var="error" items="${validateErrors}">
                <li>${error}</li>
            </c:forEach>
        </ul>
    </div>
</c:if>
```
**Hiện giá trị cũ ở các field:**

Dùng biến `submitted` đã gán ở controller để hiển thị giá trị cũ: `value="${submitted.customerCode}"`
```jsp
<input id="customerCode" name="contract:customerCode" class="form-control input-md"
       type="text" required pattern="^KH([0-9A-Z]{4,8})$"
       title="Ví dụ: KH49S4" value="${submitted.customerCode}">
```
## Một số lưu ý:

### Xem tất cả các validate annotation được hỗ trợ bởi Hibernate Validator
- Trang chủ của thư viện Hibernate Validator: http://hibernate.org/validator/
- Các validate annotation được hỗ trợ sẵn: https://docs.jboss.org/hibernate/validator/4.0.1/reference/en/html_single/#table-builtin-constraints

Ngoài các annotation được hỗ trợ sẵn, nếu muốn dùng các annotation nâng cao hơn thì phải viết thêm hàm validate, xem phần dưới (không dùng Custom Annotation vì rất phức tạp).

### Hiển thị giá trị cũ của kiểu `Timestamp`
Để hiển thị giá trị cũ của kiểu `Timestamp` (tương đương với `input type="date"` bên JSP) thì cần phải format ở trang JSP: `value="<fmt:formatDate value="${submitted.startDate}" pattern="yyyy-MM-dd" />"`

```jsp
<input id="startDate" name="contract:startDate" class="form-control input-md"
       type="date" required
       value="<fmt:formatDate value="${submitted.startDate}" pattern="yyyy-MM-dd" />"/>
```

### Xử lý lỗi giá trị cũ bị ghi đè bởi JavaScript
Trong một số trường hợp code javascript có sẵn có thể sẽ **ghi đè** vào giá trị của các field khiến cho các giá trị cũ hiển thị không đúng, cần chỉnh lại javascript. Xem ví dụ bên dưới ở trang `create-contract.jsp`:

```js
<script>
    $(document).ready(function () {
        // Nếu #startDate đã có giá trị (do JSP gán sẵn) thì không cần phải gán getCurrentDate() nữa
        if ($('#startDate').val() == "") {
            $('#startDate').val(getCurrentDate());
        }
        // Tương tự #expiredDate
        if ($('#expiredDate').val() == "") {
            $('#expiredDate').val(getCurrentDateInNextYear());
        } 
        // Tương tự #paidDate
        if ($('#paidDate').val() == "") {
            $('#paidDate').val(getCurrentDate());
        }
...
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

### Một số trường hợp không cần dùng Hibernate Validator
Ví dụ khi xem chi tiết contract mà `contractCode` cung cấp không tồn tại, dữ liệu gửi lên chỉ có duy nhất `contractCode`, không có DTO. Lúc này chỉ validate bằng tay bình thường. Xem ví dụ:

```java
public ResponseObject getDetail(R r) {
    StaffBusiness staffBus = new StaffBusiness();
    String contractCode = r.equest.getParameter("code");

    // Get contract detail
    ContractEntity contractDetail = staffBus.getContractDetail(contractCode);

    // If contract is not exists, show 404 page
    if (contractDetail == null) {
        return new RedirectTo("/error/404");
    }

    // Get customer detail
    CustomerEntity customerDetail = staffBus.getCustomerDetail(contractDetail.getCustomerCode());
    // Get payment detail
    List<PaymentEntity> listPayment = staffBus.getPaymentByContractCode(contractCode);

    r.equest.setAttribute("CUSTOMER", customerDetail);
    r.equest.setAttribute("CONTRACT", contractDetail);
    r.equest.setAttribute("PAYMENT", listPayment);

    // Dispatch to JSP page
    return new JspPage("staff/contract-detail.jsp");
}
```

### Check null ở các hàm dùng `@AssertTrue`
Trong các hàm có annotation `@AssertTrue` thì cần kiểm tra các giá trị có bị null hay không, nếu không thì sẽ bị quăng exception. Lý do sâu xa là khi Hibernate chạy hàm này thì các giá trị chưa được validate, nên nó có thể bị null.

Ví dụ:
```java
@AssertTrue(message = "Thời điểm có hiệu lực phải sau thời điểm hết hiệu lực")
private boolean isValidDate() {
    if (startDate != null && expiredDate != null) {
        return expiredDate.after(startDate);
    } else {
        return false;
    }
}
```