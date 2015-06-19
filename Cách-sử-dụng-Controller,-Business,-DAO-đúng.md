# Controller

Các việc **LÀM** trong Controller:

1. Nhận vào dữ liệu từ JSP (thông qua `r.equest.getParameter`), ép kiểu dữ liệu về đúng kiểu nếu cần (ví dụ `Integer.parseInt`)
2. Truyền dữ liệu vào cho Business
3. Nhận kết quả trả về từ Business
4. Trả kết quả về cho người dùng bằng JSP (dùng `r.equest.setAttribute` và `return new JspPage(...)`)

Các việc **KHÔNG LÀM** trong controller:

- Không tạo Entity mới (có thể get entity cũ từ business ra)
- Không xử lý các logic liên quan đến nghiệp vụ (không validate ở controller)

## Ví dụ:

### ĐÚNG

[ContractController.java#L50-L64](https://github.com/trungdq88/insurance-card/blob/917665d00d3795a66f130e6314f7181b7daf093f/Source%20code/MICWeb/src/main/java/com/fpt/mic/micweb/controller/customer/ContractController.java#L50-L64)
```java
    /* Handle canncel contract */
    public ResponseObject postCancelContract(R r) {
        CustomerBusniess customerBusiness = new CustomerBusniess();
        String mesg = "Yêu Cầu Hủy Thất Bại";
        String contractcode = r.equest.getParameter("contractcode");
        String reasoncancel = r.equest.getParameter("txtReason");
        ContractEntity contract = customerBusiness.CancelContract(contractcode, reasoncancel);
        if (contract != null) {
            r.equest.setAttribute("contract", contract);
            return new RedirectTo("contract?action=ContractDetail&code=" + contractcode);
        } else {
            r.equest.setAttribute("result", mesg);
            r.equest.setAttribute("contractCode", contractcode);
            return new JspPage("customer/message.jsp");
        }
    }
```

Trong đoạn code bên trên làm đúng các bước: nhận dữ liệu, đưa vào business, rồi nhận kết quả là `contract`, sau đó trả về JSP cho người dùng.

### ĐÚNG

[ContractController.java#L153-L174](https://github.com/trungdq88/insurance-card/blob/e67c7e8eb6738e4b001896d9c4fba1a44cc9cbca/Source%20code/MICWeb/src/main/java/com/fpt/mic/micweb/controller/staff/ContractController.java#L153-L174)

```java
    public ResponseObject postCancel(R r) {
        // Get cancel contract information
        String contractCode = r.equest.getParameter("txtContractCode");
        String inputDate = r.equest.getParameter("txtCancelDate");
        Timestamp cancelDate = DateUtils.stringToTime(inputDate);
        String cancelReason = r.equest.getParameter("txtCancelReason");
        String cancelNote = r.equest.getParameter("txtCancelNote");

        // Call to business object
        StaffBusiness staffBus = new StaffBusiness();
        boolean result = staffBus.cancelContract(contractCode, cancelDate, cancelReason, cancelNote);
        String msg = "";
        if (result) {
            msg = "Đã hủy hợp đồng thành công";
        } else {
            msg = "Hủy hợp đồng thất bại";
        }
        r.equest.setAttribute("CODE", contractCode);
        r.equest.setAttribute("MESSAGE", msg);
        return new JspPage("staff/message.jsp");
    }
```

Đoạn này cũng đúng, không tạo entity hay xử lý bất kỳ business nào, chỉ truyền vào object StaffBusiness và nhận kết quả về.

### SAI

[ContractController.java](https://github.com/trungdq88/insurance-card/blob/e67c7e8eb6738e4b001896d9c4fba1a44cc9cbca/Source%20code/MICWeb/src/main/java/com/fpt/mic/micweb/controller/staff/ContractController.java)

```java
    public ResponseObject getDetail(R r) {
        StaffBusiness staffBus = new StaffBusiness();
        String contractCode = r.equest.getParameter("code");

        // Get contract detail
        ContractEntity contractDetail = staffBus.getContractDetail(contractCode);
        long diff = contractDetail.getExpiredDate().getTime() - System.currentTimeMillis();
        long diffDays = 0;
        if (diff > 0) {
            diffDays = diff / (24 * 60 * 60 * 1000);
        }
        r.equest.setAttribute("REMAIN", diffDays);
        r.equest.setAttribute("CONTRACT", contractDetail);

        // Get customer detail
        CustomerEntity customerDetail = staffBus.getCustomerDetail(contractDetail.getCustomerCode());
        r.equest.setAttribute("CUSTOMER", customerDetail);

        // Get payment detail
        List<PaymentEntity> listPayment = staffBus.getPaymentByContractCode(contractCode);
        r.equest.setAttribute("PAYMENT", listPayment);

        // Dispatch to JSP page
        return new JspPage("staff/contract-detail.jsp");
    }

    ...

    public ResponseObject postCreate(R r) {
        ContractEntity contractEntity = new ContractEntity();
        PaymentEntity paymentEntity = new PaymentEntity();

        ...
        
        // Get payment information
        String paidDate = r.equest.getParameter("txtPaidDate");
        paymentEntity.setPaidDate(DateUtils.stringToTime(paidDate));

        paymentEntity.setAmount(Float.parseFloat(r.equest.getParameter("txtAmount")));
        
        ...
        
    }

```

Sai vì:

- Xử lý business ở controller: ` diffDays = diff / (24 * 60 * 60 * 1000);`: nên chuyển vào Business.
- Tạo Entity mới và xử lý business của payment: `paymentEntity.setPaidDate(DateUtils.stringToTime(paidDate));`


# Business

Các việc **LÀM** trong business:

1. Nhận dữ liệu từ controller, tạo entity.
Nếu dữ liệu ít thì có thể nhận thông qua parameter, nếu dữ liệu nhiều thì có thể tạo DTO để chuyển dữ liệu.
2. Validate dữ liệu
3. Xử lý business
4. Gọi đến DAO để thao tác với database.
5. Trả kết quả về cho Controller.
Kết quả có thể đơn giản như `boolean` (true/false) hoặc nếu phức tạp thì có thể tạo DTO để chuyển dữ liệu.

