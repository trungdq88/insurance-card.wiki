1.	Question: Làm thế nào nếu nhiều người cùng thao tác 1 hợp đồng 1 lúc, chuyện gì sẽ xảy ra với hợp đồng.
**Answer**: Xử lý concurrency (kỹ thuật Timestamp Concurrency Control), thêm thuộc tính kiểu DateTime vào các bảng cần.

1. Question: Tính performance giữa 2 giải pháp thêm bảng hay thêm thuộc tính vào payment.
**Answer**: Trùng lặp dữ liệu

1.	Question: Tại sao lại tách 2 bảng Customer & Staff mà không gộp lại thành User hay Account.
**Answer**: Mục đích của việc thiết kế ERD và CSDL là để cho việc truy xuất dữ liệu nhanh hơn và tốt hơn. Theo quy tắc, trong mô hình conceptual, staff & customer là hai thực thể khác nhau. Một số hệ thống thì họ gộp lại vì nó có thuộc tính chung. Tuy nhiên ở trong hệ thống MIC, phần của Staff & Customer phân biệt với nhau. Do đó việc tách 2 phần ra sẽ có được thiết kế hệ thống rõ ràng, tách biệt giữa hai thành phần staff và customer.


1. ~~Tại sao ContractType không cho phép chỉnh sửa (edit)?~~

1. Tại sao lại chia customer và staff ra làm 2 bảng mà không gộp thành 1 bảng user?

1. Trong ERD: Từ CardInstance có thể suy ra Contract và tiếp tục suy ra Customer của Card Instance đó, vậy tại sao lại phải cần quan hệ giữa Customer và CardInstance?

1. Trong bảng mic_contract, field need_renew_payment dùng để làm gì?

1. Trong bảng mic_contract, field active_card_instance_id để làm gì?

1. Tại sao ERD có entity User mà database lại không có bảng User?

1. Có thể tồn tại một thực thể Card mà không gắn với bất kỳ KH nào hay không?

1. Hợp đồng có 6 trạng thái, tại sao không tạo thực thể Status mà lại ghi trực tiếp thuộc tính Status vào Contract? **Answer:** Thưa hội đồng, ở đây nếu tạo thực thể Status thì sẽ đạt được một số lợi ích như việc quản lý trạng thái sẽ linh động hơn, ví dụ sau này khi thêm một trạng thái hợp đồng mới. Tuy nhiên theo như scope hiện tại của đồ án, chúng tôi nhận thấy việc để status là một thuộc tính của Hợp đồng là đã đủ để có thể biểu diễn các trạng thái, và việc tạo thực thể Status là không cần thiết trong thời điểm hiện tại. Đó là lý do chúng tôi không tạo thực thể Status mà lại sử dụng thuộc tính Status trong thực thể contract.

1. Khi 1 hợp đồng được gia hạn, yêu cầu thẻ mới + phí vận chuyển. Vậy ghi nhận trạng thái bên trong hệ thống là payment đã được trả mấy lần? Làm sao phân biệt được hợp đồng bao nhiêu tiền, phí thẻ mới, phí vận chuyển là bao nhiêu? **Answer:** (Sẽ ghi nhận là 3 record trong bảng Payment: 1 payment gia hạn, 1 payment phí cấp thẻ, 1 payment phí vận chuyển).