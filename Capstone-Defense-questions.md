1. ~~Tại sao ContractType không cho phép chỉnh sửa (edit)?~~

1. Tại sao lại chia customer và staff ra làm 2 bảng mà không gộp thành 1 bảng user?

1. Trong ERD: Từ CardInstance có thể suy ra Contract và tiếp tục suy ra Customer của Card Instance đó, vậy tại sao lại phải cần quan hệ giữa Customer và CardInstance?

1. Trong bảng mic_contract, field need_renew_payment dùng để làm gì?

1. Trong bảng mic_contract, field active_card_instance_id để làm gì?

1. Tại sao ERD có entity User mà database lại không có bảng User?

1. Có thể tồn tại một thực thể Card mà không gắn với bất kỳ KH nào hay không?

1. Hợp đồng có 6 trạng thái, tại sao không tạo thực thể Status mà lại ghi trực tiếp thuộc tính Status vào Contract?

1. Khi gia hạn, đồng thời yêu cầu thẻ mới và thanh toán. Hệ thống có ghi nhận điều đó vào thanh toán hay không?

1. Khi 1 hợp đồng được gia hạn, yêu cầu thẻ mới + phí vận chuyển. Vậy ghi nhận trạng thái bên trong hệ thống là payment đã được trả mấy lần? Làm sao phân biệt được hợp đồng bao nhiêu tiền, phí thẻ mới, phí vận chuyển là bao nhiêu?