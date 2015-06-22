## Bước 1: tạo DTO:

```java
    public class CreateContractDto {
        private String customerCode;
        private Integer contractTypeId;
        private Timestamp startDate;
        private Timestamp expiredDate;
        private Float contractFee;
        private String plate;
        private String brand;
        private String modelCode;
        private String vehicleType;
        private String color;
        private String engine;
        private String chassis;
        private String capacity;
        private Integer yearOfManufacture;
        private Integer weight;
        private Integer seatCapacity;
        private Timestamp paidDate;
        private Float amount;

        // Bắt buộc phải có Getters and Setters ở dưới đây

    }
```

## Bước 2: đặt tên đúng ở trang JSP
Đặt tên đúng theo các thuộc tính của DTO kèm theo prefix ở trước, prefix có thể tự đặt nhưng nên đặt có ý nghĩa một chút, ví dụ trang create contract thì đặt prefix là `contract` hàm ý là lưu thông tin của contract. Xem ví dụ bên dưới, để ý các thuộc tính `name="contract:customerCode"`, `name="contractTypeId"`...

```jsp
    <form action="${pageContext.request.contextPath}/staff/contract"
                          method="post" class="form-horizontal">
        <input id="customerCode" name="contract:customerCode"/>
        <select required class="form-control" name="contract:contractTypeId" id="contractType">
            <option value="" disabled selected style="display:none;">
                Vui lòng chọn loại hợp đồng
            </option>
        </select>
        <input id="startDate" name="contract:startDate" />

        ...
        
    </form>
```

## Bước 3: gọi hàm `r.ead.entity` ở controller.
Gọi hàm `(CreateContractDto) r.ead.entity(CreateContractDto.class, "contract")` để đọc dữ liệu từ JSP, lưu ý 2 tham số truyền vào, một là `CreateContractDto.class` là class của DTO cần đọc, hai là `contract` là prefix đã đặt ở trang JSP. Ở đây nếu một form mà gửi lên cùng 1 lúc nhiều DTO thì có thể sử dụng nhiều prefix khác nhau để đọc.

```java
    public ResponseObject postCreate(R r) {
        // Get contract information
        CreateContractDto dto = (CreateContractDto)
                r.ead.entity(CreateContractDto.class, "contract");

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

## Trong một số trường hợp đặc biệt
Không phải lúc nào cũng dùng Form Reader, một số trường hợp vẫn có thể đọc bằng cách dùng `r.equest.getParameter` như bình thường.