---
title: "Event 1"
date: 2026-10-31
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

## Bài thu hoạch “FCAJ Community Day”

### Mục đích của sự kiện

- Giới thiệu lộ trình học AWS cho sinh viên mới tiếp cận điện toán đám mây.
- Chia sẻ kinh nghiệm ứng dụng AI trong phát triển phần mềm.
- Cập nhật kiến thức về kiến trúc Serverless và xử lý bất đồng bộ.
- Chia sẻ kinh nghiệm thực tập và xây dựng dự án trên AWS.
- Khuyến khích sinh viên đóng góp cho các dự án mã nguồn mở.

### Danh sách diễn giả

| Diễn giả | Đơn vị |
| --- | --- |
| Minh Tuấn | FCAJ |
| Henry (Duc) Bui | CloudThinker |
| Dương Phúc Khang | FCAJ |
| Thịnh Nguyễn | STYL Solutions |
| Lương Cẩm Đào | FCAJ |
| Hung Tran | NAB |

### Nội dung nổi bật

#### Lộ trình học AWS dành cho người mới bắt đầu

Minh Tuấn giới thiệu cách kết hợp ba nền tảng trong quá trình học AWS.

- **AWS Cloud Journey** cung cấp các bài thực hành theo từng chủ đề và dịch vụ AWS.
- **AWS Skill Builder** có các khóa học, bài kiểm tra kiến thức và tài liệu ôn thi chứng chỉ.
- **AWS Builder Center** là nơi người học chia sẻ kinh nghiệm, đặt câu hỏi và kết nối với cộng đồng.

Qua phần chia sẻ này, em hình dung được cách tự học một dịch vụ mới. Em có thể bắt đầu bằng một học phần trên Skill Builder, thực hành theo hướng dẫn trên Cloud Journey rồi ghi lại những vấn đề gặp phải để trao đổi trên Builder Center.

#### Lessons Learned from Building Software Factories

Anh Henry Bui chia sẻ kinh nghiệm của CloudThinker khi đưa AI vào quy trình phát triển phần mềm. Khi nhiều AI Agent có thể thực hiện công việc song song, lập trình viên cần xác định rõ yêu cầu và có cách đánh giá kết quả của từng tác vụ.

- Cung cấp cho AI thông tin về dự án, yêu cầu nghiệp vụ và phạm vi thay đổi.
- Tự động hóa các tác vụ lặp lại trong quá trình lập trình và kiểm thử.
- Rà soát mã nguồn và đối chiếu kết quả với hành vi mong đợi của ứng dụng.

#### Hành trình ba tháng thực tập tại FCAJ

Dương Phúc Khang kể lại quá trình xây dựng một trò chơi thẻ bài trực tuyến nhiều người chơi trên AWS. Qua ví dụ về một trận đấu, em thấy cách các dịch vụ phối hợp trong từng giai đoạn.

- Amazon Cognito xác thực người chơi.
- Amazon API Gateway và AWS Lambda tiếp nhận và xử lý yêu cầu.
- Amazon DynamoDB lưu trữ dữ liệu trò chơi.
- Amazon EventBridge Scheduler kích hoạt các tác vụ theo lịch.
- Amazon SQS chuyển các tác vụ sau trận đấu sang bước xử lý bất đồng bộ.

Phần chia sẻ cũng đề cập đến những khó khăn khi lựa chọn dịch vụ và kiểm soát chi phí vận hành trong quá trình phát triển trò chơi.

#### AWS Lambda Web Functions

Anh Thịnh Nguyễn giới thiệu cách xử lý yêu cầu HTTP bằng Lambda Web Functions và so sánh với cách triển khai ứng dụng web bằng container. Những điểm em quan tâm là khả năng xử lý nhiều yêu cầu đồng thời, thời gian phản hồi và chi phí thực thi khi lưu lượng thay đổi.

#### Amazon SQS và xử lý bất đồng bộ

Lương Cẩm Đào minh họa cách xử lý một yêu cầu tạo nội dung bằng AI. Khi gọi trực tiếp dịch vụ AI, người dùng phải chờ đến khi nội dung được tạo xong. Với Amazon SQS, API có thể đưa yêu cầu vào hàng đợi và trả về trạng thái đang chờ. Một dịch vụ khác nhận yêu cầu từ hàng đợi và gọi Amazon Bedrock để tạo nội dung.

Qua phần trình diễn, em hiểu thêm về cách gửi, nhận và xóa tin nhắn, vai trò của Visibility Timeout và Long Polling, cách xử lý tin nhắn gặp lỗi và cách kết hợp Amazon SQS với Amazon SNS.

#### Duy trì thói quen đóng góp cho dự án mã nguồn mở

Anh Hung Tran chia sẻ cách tìm dự án phù hợp, đọc tài liệu, bắt đầu từ những thay đổi nhỏ và tiếp nhận phản hồi khi gửi pull request. Em đặc biệt chú ý đến gợi ý dành một khoảng thời gian ngắn mỗi ngày để duy trì việc đóng góp lâu dài.

### Những kiến thức học được

#### Kiến trúc hệ thống

- Phân biệt các tác vụ cần phản hồi ngay với những tác vụ có thể xử lý sau.
- Hiểu cách hàng đợi giúp dịch vụ tiếp nhận yêu cầu hoạt động độc lập với dịch vụ xử lý.
- Cân nhắc thời gian phản hồi, lưu lượng và chi phí khi lựa chọn dịch vụ AWS.

#### Phát triển phần mềm với AI

- Mô tả yêu cầu và tiêu chí hoàn thành trước khi giao tác vụ cho AI.
- Kiểm tra mã nguồn và kết quả thực thi trước khi tích hợp vào ứng dụng.

#### Phương pháp học tập

- Kết hợp tài liệu chính thức với các bài thực hành và dự án cá nhân.
- Ghi lại khó khăn, cách giải quyết và những điều còn chưa rõ để trao đổi với cộng đồng.

### Ứng dụng vào công việc

Khi thiết kế luồng tiếp nhận tin nhắn cho OmniInbox, em có thể tách bước nhận Webhook khỏi bước xử lý nội dung. Sau khi đưa tin nhắn vào Amazon SQS thành công, API có thể phản hồi cho bên gửi. Hàm Lambda ở bước tiếp theo sẽ chuẩn hóa và lưu tin nhắn.

Cách phân chia này cũng giúp em xác định rõ những trường hợp cần kiểm tra, chẳng hạn khi bước lưu dữ liệu gặp lỗi hoặc cùng một tin nhắn được chuyển đến nhiều lần.

### Trải nghiệm khi tham gia sự kiện

Điều em ấn tượng nhất là phần trình bày của các bạn thực tập sinh tại FCAJ. Qua câu chuyện xây dựng trò chơi thẻ bài, em thấy rõ một quyết định kỹ thuật có thể ảnh hưởng đến cả trải nghiệm người chơi lẫn chi phí vận hành.

Phần trình diễn Amazon SQS giúp em hiểu rõ hơn vì sao một ứng dụng có thể xác nhận đã nhận yêu cầu trong khi tác vụ vẫn đang được xử lý. Từ đó, khi xem xét một chức năng của dự án, em chú ý hơn đến việc xác định bước nào phải hoàn thành trước khi người dùng nhận được phản hồi.

<img src="/images/4-EventParticipated/fcaj-community-day.png" alt="Người tham dự đứng trước màn hình trình chiếu tại FCAJ Community Day" width="480" height="640" loading="lazy" style="max-width: 100%; height: auto;">
