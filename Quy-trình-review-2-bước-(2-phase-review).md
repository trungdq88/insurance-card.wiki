# Nguyên nhân
Hiện tại em thấy quy trình review còn một số chỗ chưa hiệu quả: **review/fix lặp đi lặp lại quá nhiều lần**, mất nhiều thời gian. Khi task lớn thì sự lặp lại này là đáng, nhưng nếu chỉ là một số bug nhỏ thì quy trình sẽ gây mất thời gian.

Lý do trước giờ em không muốn đụng tay vào các phần của mọi người viết là vì:
1. Code của ai người đó phải tự nắm chắc, nếu không thì không thể bảo vệ trước hội đồng. Em chỉnh sửa vào rồi mọi người không biết thì sẽ rất có hại.
2. Em chỉnh sửa vào thì sẽ gây conflict file, mất thời gian ngồi merge, gây rủi ro mất code.

Vì thế trước đây có những phần cần chỉnh sửa rất nhỏ em cũng để cho mọi người tự fix, việc này làm mất thời gian vì **nhóm mình làm việc không đồng bộ** (mỗi người có 1 khung thời gian làm việc khác nhau), mất công chờ nhau commit, review... Cực kỳ mất thời gian mà lại không đáng so với những gì đạt được.

# Chi tiết quy trình
Do đó, để cho project đi đúng tiến độ bây giờ em sẽ đề xuất quy trình mới "Quy trình reivew 2 bước" dành cho CÁC TASK LỚN như sau:

![](https://dl.dropboxusercontent.com/u/134202655/Quy%20trinh%20review%202%20buoc.jpg)

Như vậy, những task làm theo quy trình review 2 bước sẽ có 2 deadline:
- **Deadline 1**: Commit và re-assign cho người review. (phải commit và re-assign trước deadline). Sau đó người review sẽ review và comment bugs.
- **Deadline 2**: Fix bugs và commit, close. (phải commit và close issue trước deadline)

Trong quy trình này có những điểm quan trọng như sau:
- **PHẢI CODE VÀ TỰ TEST CẨN THẬN**: Mọi người được **code 1 lần**, **review 1 lần** và **fix 1 lần**. Chỉ vậy thôi, nếu sau 1 lần code và 1 lần fix mà task vẫn chưa làm xong thì em sẽ tự làm luôn phần đó, đồng thời đưa ra đánh giá về **mức độ hiệu quả** của mọi người khi làm task (làm được bao nhiêu % task, nhiều lỗi không?). Dựa vào mức độ hiệu quả này em sẽ chia task hợp lý hơn sau này.
- **COMMIT, RE-ASSIGN, CLOSE ĐÚNG DEADLINE**: để quy trình diễn ra đúng và hiệu quả thì phải làm những cái này đúng hẹn, để tránh việc chờ đợi nhau. Nhận được task thì làm, làm xong thì **commit và re-assign** cho người review, review xong thì **re-assign lại** cho người làm, sau khi đọc được comment về các bug thì fix, fix xong thì **commit và close**.

Quy trình review 2 bước này chỉ dành cho những task lớn, còn những task bình thường hoặc bug/fix này nọ thì mình vẫn duy trì theo cách cũ.

Mọi người đọc và có thắc mắc gì thì comment. Mình sẽ áp dụng quy trình reivew 2 bước này lần đầu ở milestone [https://github.com/trungdq88/insurance-card/milestones/Implement%20server%20side%20validation](Server Side Validation).