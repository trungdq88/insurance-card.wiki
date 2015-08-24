1.	**Question:** Làm thế nào nếu nhiều người cùng thao tác 1 hợp đồng 1 lúc, chuyện gì sẽ xảy ra với hợp đồng.
 
 **Answer**: Xử lý concurrency (kỹ thuật Timestamp Concurrency Control), thêm thuộc tính kiểu DateTime vào các bảng cần.

1. **Question:** Tính performance giữa 2 giải pháp thêm bảng hay thêm thuộc tính vào payment.

 **Answer**: Trùng lặp dữ liệu

1.	**Question:** Tại sao lại tách 2 bảng Customer & Staff mà không gộp lại thành User hay Account.

 **Answer**: Mục đích của việc thiết kế ERD và CSDL là để cho việc truy xuất dữ liệu nhanh hơn và tốt hơn. Theo quy tắc, trong mô hình conceptual, staff & customer là hai thực thể khác nhau. Một số hệ thống thì họ gộp lại vì nó có thuộc tính chung. Tuy nhiên ở trong hệ thống MIC, phần của Staff & Customer phân biệt với nhau. Do đó việc tách 2 phần ra sẽ có được thiết kế hệ thống rõ ràng, tách biệt giữa hai thành phần staff và customer.

1. ~~Tại sao ContractType không cho phép chỉnh sửa (edit)?~~

1. Tại sao lại chia customer và staff ra làm 2 bảng mà không gộp thành 1 bảng user?

1. Trong ERD: Từ CardInstance có thể suy ra Contract và tiếp tục suy ra Customer của Card Instance đó, vậy tại sao lại phải cần quan hệ giữa Customer và CardInstance?

1. Trong bảng mic_contract, field need_renew_payment dùng để làm gì?

 **Answer**: (để đánh dấu trạng thái khách hàng gia hạn hợp đồng và thanh toán trực tiếp, lúc này giao diện của NV sẽ hiển thị nút "Hoàn tất thanh toán")

1. Trong bảng mic_contract, field active_card_instance_id để làm gì?

 **Answer**: Dùng để truy xuất nhanh thông tin thẻ đang được cấp phát cho hợp đồng, chấp nhận trùng lặp dữ liệu nhưng hiệu suất truy xuất sẽ nhanh hơn.

1. Tại sao ERD có entity User mà database lại không có bảng User?

 **Answer**: Thực thể User là abstract và được thừa kế lại bởi Staff và Customer. Có nhiều cách để chuyển đổi abstract entity từ ERD sang database, tức là chúng tôi có thể tạo ra bảng User để lưu thông tin ở database. Tuy nhiên trong hệ thống này, các tác vụ giữa customer và staff là hoàn toàn tách biệt và khác nhau rất nhiều, nên chúng tôi nhận thấy bảng User là không cần thiết, việc bỏ bớt bảng User là hợp lý để có thể tăng tốc độ xử lý cho hệ thống. + 2 câu hỏi bonus có thể bị hỏi kèm theo sau khi hỏi câu trên:
“Tăng tốc độ xử lý cho hệ thống như thế nào" => khi query thì không cần phải join bảng User, bỏ bớt được 1 bước.
“Em nói là có nhiều cách chuyển abstract entity xuống database, vậy đó là những cách nào?” => Thưa hội đồng, kiến thức này em được học trong môn Advanced Database, em chỉ nhớ là có một số cách, nhưng hiện tại em không thể nhớ và liệt kê cho hội đồng biết được. (Ai muốn trả lời câu này luôn thì có thể tự ôn lại môn database, phần ERD => Logical, mandatory/ joint, disjoint relationship)

1. Có thể tồn tại một thực thể Card mà không gắn với bất kỳ KH nào hay không?

 **Answer**: Thực thể Card không được gắn trực tiếp cho KH mà thông qua thực thể CardInstance thể hiện lần cấp phát của Card đó. Khi 1 thẻ mới được cấp phát cho hợp đồng , rồi lại được thông báo mất hoặc được thay thế bởi 1 thẻ khác thì CardInstance hiện tại của thẻ đó sẽ bị deactivated. Như vậy có thể tồn tại TH 1 thẻ trong hệ thống ko thuộc quyền sở hữu của bất kỳ KH nào nếu thẻ đó ko có bất kỳ CardInstance nào đang activated

1. Hợp đồng có 6 trạng thái, tại sao không tạo thực thể Status mà lại ghi trực tiếp thuộc tính Status vào Contract?

 **Answer:** Thưa hội đồng, ở đây nếu tạo thực thể Status thì sẽ đạt được một số lợi ích như việc quản lý trạng thái sẽ linh động hơn, ví dụ sau này khi thêm một trạng thái hợp đồng mới. Tuy nhiên theo như scope hiện tại của đồ án, chúng tôi nhận thấy việc để status là một thuộc tính của Hợp đồng là đã đủ để có thể biểu diễn các trạng thái, và việc tạo thực thể Status là không cần thiết trong thời điểm hiện tại. Đó là lý do chúng tôi không tạo thực thể Status mà lại sử dụng thuộc tính Status trong thực thể contract.

1. Khi 1 hợp đồng được gia hạn, yêu cầu thẻ mới + phí vận chuyển. Vậy ghi nhận trạng thái bên trong hệ thống là payment đã được trả mấy lần? Làm sao phân biệt được hợp đồng bao nhiêu tiền, phí thẻ mới, phí vận chuyển là bao nhiêu?

 **Answer:** (Sẽ ghi nhận là 3 record trong bảng Payment: 1 payment gia hạn, 1 payment phí cấp thẻ, 1 payment phí vận chuyển).

1. Trong Conceptual Diagram và ERD có thực thể Notification liên kết với User để thể hiện 1 User có nhiều notification, vậy trong Class Diagram và Physical Diagram lại không thấy có User tồn tại, vậy quan hệ này thể hiện ở đâu trong Class Diagram và Physical Diagram?

**Answer ngắn:** Thưa hội đồng, trong bảng Notification có một thuộc tính là **receiver**, thuộc tính này quy định ai sẽ là người nhận được notification. Thuộc tính **receiver** chứa một **biểu thức chính quy**, tức là **regular expression**, những KH hoặc NV **có mã khớp với biểu thức này** thì sẽ nhận được thông báo.

**Answer dài:** Thưa hội đồng, trong các thiết kế phổ biến về notification, thường thì bảng notification sẽ có một **quan hệ khóa ngoại đến User** để thể hiện một User có nhiều notification. Tuy nhiên trong trường hợp này, **hệ thống của chúng tôi có sự khác biệt** dẫn đến chúng tôi đã thiết kế hệ thống notification khác với những kiểu thiết kế trước đây. Trong hệ thống của chúng tôi, VD khi một khách hàng đăng ký hợp đồng mới thì hệ thống sẽ gửi thông báo đến tất cả các nhân viên đang có trong hệ thống, như vậy thì với thiết kế kiểu khóa ngoại như cũ, chúng tôi phải tạo ra một số lượng record trong bảng notification bằng với số lượng staff đang có trong hệ thống, điều này gây ảnh hưởng lớn đến performance chung của hệ thống, ngoài ra, việc thể hiện quan hệ khi một notification được gửi đồng thời cho NV và KH cũng gây ra một số bất tiện (1). Do đó chúng tôi đã đề xuất một cách là sử dụng biểu thức chính quy tên kỹ thuật là Regular Expression để thể hiện quan hệ này, chúng tôi lưu biểu thức vào thuộc tính receiver của bảng notification, các KH hoặc NV nào có mã khớp với biểu thức thì sẽ nhận được thông báo từ hệ thống. Cách làm này có ưu điểm là: số lượng phép tính và thời gian tính toán ít hơn khi tiến hành query dữ liệu từ User đến Notification (2) (VD: liệt kê các notification của 1 user), tuy nhiên nhược điểm của nó là chậm khi tra cứu ngược lại từ Notification sang User (VD: liệt kê các user mà notification này đã gửi đến) (3). Chúng tôi nhận thấy nhược điểm của giải pháp này hoàn toàn không ảnh hưởng đến business trong hệ thống của chúng tôi, nên chúng tôi quyết định sử dụng phương pháp này cho hệ thống Notification.

**Reference:** TODO

13. Trong ERD, giữa Customer, Contract và Card là quan hệ ba ngôi, vậy cách biểu diễn quan hệ ba ngôi ở đây là như thế nào?

**Answer:** Giữa Customer, Contract và Card chính là quan hệ ba ngôi, quan hệ này được biểu diễn thông qua thực thể CardInstance. Một CardInstance thể hiện thẻ này thuộc về KH nào, và cấp phát cho hợp đồng nào.

1. Component diagram: Thành phần Web Application chứa gì trong đó? Mô hình MVC được thể hiện như thế nào qua component diagram?

**Answer:** Trong component diagram, MIC System chính là Model của mô hình MVC, trong Model chứa các Business Object và từng business khác nhau cho từng thành phần của hệ thống. Ở Web Application sẽ chứa các Servlet với vai trò là Controller và các trang JSP với vai trò là View. Ở Mobile Application sẽ chứa các Activity và Service và sử dụng chung Model chính là MIC System. Như vậy ở đây Component Diagram **thể hiện được điểm mạnh mô hình MVC** là có thể sử dụng lại Model, tức là các business object vào hệ thống Web và Mobile app.

1. Sequence diagram: 2 tác vụ xảy ra đồng thời thì ký hiệu như thế nào?

**Answer:** http://www.uml-diagrams.org/sequence-diagrams-combined-fragment.html#operator-par

1. Theo thứ tự thì phải có Conceptual trước, sau đó đến ERD, sau đó đến Class Diagram, tại sao trong document lại đưa class diagram lên trước ERD?

**Answer:** Trong document thứ tự sắp xếp có phần không hợp lý. Đúng ra là phải Conceptual > ERD > Class Diagram > Physical Diagram.

1. Em có thể mô tả cách hoạt động của kỹ thuật Timestamp Concurrency Control được không?

**Answer:** (Tự trả lời)

1. https://github.com/trungdq88/insurance-card/issues/471

**Answer:** (Nếu gặp các phần này thì lưu ý là document này bị sai, phát hiện sau khi nộp nên không sửa được)

1. Tự giải thích được các chỗ N/A trong hệ thống.

**Answer:** (Tự trả lời)