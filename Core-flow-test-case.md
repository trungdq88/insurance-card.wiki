## Cách chạy bộ test case:
- Làm theo các bước từ trên xuống dưới, tuần tự. 
- Mỗi role (ví dụ [Staff], [Admin], [Customer]) phải được chạy **trên các trình duyệt khác nhau** để đảm bảo các session không bị xung đột.

### 1. [Admin] Cài đặt ban đầu

1. Drop database cũ, chạy file sql schema mới nhất
1. Thêm dummy data cho 2 bảng **contract_type** và **business_rule**
1. Truy cập **/admin** vào mục **Nhân viên** thêm một nhân viên mới: tên: Nguyễn Văn Nhân Viên


### 2. [Customer] Đăng ký hợp đồng mới

1. Truy cập trang **/public**, ở mục đăng ký hợp đồng mới, nhập thông tin khách hàng. (TODO: bổ sung test case cụ thể)
1. Nhấn tiếp theo. Nhập thông tin xe.
1. Nhấn tiếp theo. Kiểm tra thông tin đã nhập.
1. Nhấn Tạo hợp đồng và thanh toán => Hiển thị trang thông tin KH (mã khách hàng là **KH0001**) và nút thanh toán.
1. Nhấn Thanh toán ngay bây giờ => Hiện số tiền cần thanh toán và phương thức thanh toán.
1. Nhấn Thanh toán Paypal => Hiện popup Paypal
1. Hoàn tất quy trình thanh toán Paypal => Hiển thị "**Thanh toán thành công**", mã thanh toán và số tiền thanh toán.
1. Nhấn trở về trang trước đó => Quay lại trang **/public**
1. Truy cập **email đã đăng ký** để lấy mật khẩu.
1. Tại trang **/publi**c, ở khung đăng nhập bên trên, đăng nhập bằng mã KH (**KH0001**) và mật khẩu nhận được trong email. => chuyển sang trang thông tin cá nhân kèm hộp thoại đổi mật khẩu.
1. Thực hiện quy trình đổi mật khẩu.
1. Ở thanh sidebar, click mục Hợp đồng => thấy một hợp đồng **HD0001** ở trạng thái "**Chưa kích hoạt**".

### 3. [Staff] Ghi thẻ cho hợp đồng mới
1. Staff bật **Printer App** => Hiển thị 1 hợp đồng **HD0001** trong danh sách.
1. Staff click vào **HD0001**, click "**Lưu thông tin vào thẻ**", áp sát điện thoại và thẻ **1111** (ID: 1111) => ứng dụng thông báo **đã in thẻ thành công**.

### 4. [Customer] Kiểm tra thông tin hợp đồng
1. Vào trang xem chi tiết hợp đồng **HD0001** => Trạng thái hợp đồng là "**sẵn sàng**", "Thông tin thẻ đang hoạt động" là thẻ "**1111**". Ngày bắt đầu hiệu lực: **16/07/2015**, ngày hết hạn: **16/07/2015**.

### 5. [Police] Kiểm tra thẻ hợp lệ.
1. Dùng **Checker App**, áp sát thẻ **1111** vào điện thoại => ứng dụng hiển thị "**Thẻ hợp lệ**".

### 6. [System] Đổi ngày hệ thống.
1. Đổi ngày hệ thống đến ngày **10/07/2016** (còn **6 ngày** nữa hết hạn)

### 7. [Customer] Nhận thông báo thẻ sắp hết hạn.
1. Khách hàng nhận được notification thông báo **hợp đồng sẽ hết hạn trong 6 ngày**.
1. Khách hàng nhận được email thông báo **hợp đồng sẽ hết hạn trong 6 ngày**.

### 8. [Police] Kiểm tra thẻ.
1. Dùng **Checker App**, áp sát thẻ **1111** vào điện thoại => ứng dụng hiển thị **Thẻ sắp hết hạn**.

### 9. [System] Đổi ngày hệ thống
1. Đổi ngày hệ thống đến ngày **17/07/2016** (hợp đồng quá hạn 1 ngày)

### 10. [Customer] Nhận thông báo thẻ sắp hết hạn.
1. Khách hàng nhận được notification thông báo **hợp đồng đã hết hạn**.
1. Khách hàng nhận được email thông báo **hợp đồng đã hết hạn**.
1. Truy cập trang chi tiết hợp đồng **HD0001** => trạng thái hợp đồng: **Hết hạn**

### 11. [Police] Kiểm tra thẻ.
1. Dùng **Checker App**, áp sát thẻ **1111** vào điện thoại => ứng dụng hiển thị **Thẻ hết hạn**.

### 12. [Customer] Gia hạn hợp đồng
1. Truy cập trang chi tiết hợp đồng **HD0001**, click gia hạn => hiển thị modal
1. Kiểm tra thông tin gia hạn, nhấn nút xác nhận, thanh toán PayPal.
1. Hoàn tất quá trình thanh toán PayPal, hiển thị "**Thanh toán thành công**", mã thanh toán và số tiền thanh toán.
1. Quay lại trang chi tiết hợp đồng **HD0001**, trạng thái hợp đồng là **Sẵn sàng**

### 13. [Police] Kiểm tra thẻ.
1. Dùng **Checker App**, áp sát thẻ **1111** vào điện thoại => ứng dụng hiển thị **Thẻ hợp lệ**.
