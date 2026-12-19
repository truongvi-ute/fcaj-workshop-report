---
title: "Worklog Tuần 9"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Lên ý tưởng và phân công công việc cho dự án nhóm.
* Thiết kế kiến trúc hệ thống, lập dự toán chi phí và đánh giá rủi ro vận hành của OmniInbox.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thảo luận và lên ý tưởng dự án<br>- Thống nhất đề tài và phạm vi thực hiện<br>- Phân công công việc cho các thành viên | 23/11/2026 | 23/11/2026 | [AWS Serverless Architecture](https://aws.amazon.com/architecture/serverless/) |
| 3 | - Phân tích yêu cầu hệ thống<br>&emsp;+ Xác định các chức năng chính<br>&emsp;+ Lựa chọn các dịch vụ AWS phù hợp<br>&emsp;+ Xác định yêu cầu bảo mật<br>- Lựa chọn mô hình kiến trúc triển khai | 24/11/2026 | 24/11/2026 | [AWS Architecture Center](https://aws.amazon.com/architecture/) |
| 4 | - Thiết kế sơ đồ kiến trúc trên draw.io<br>&emsp;+ Xác định các thành phần hệ thống<br>&emsp;+ Xác định luồng xử lý dữ liệu<br>&emsp;+ Bổ sung các thành phần bảo mật và giám sát<br>- Rà soát và hoàn thiện sơ đồ kiến trúc | 25/11/2026 | 25/11/2026 | [Draw.io](https://app.diagrams.net/)<br>[AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| 5 | - Lập dự toán chi phí bằng AWS Pricing Calculator<br>&emsp;+ Xác định quy mô sử dụng<br>&emsp;+ Ước tính lưu lượng truy cập<br>&emsp;+ Tính toán chi phí từng dịch vụ<br>- Xác định ngân sách vận hành | 26/11/2026 | 26/11/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 6 | Đánh giá rủi ro khi mất kết nối, xử lý tin nhắn lỗi hoặc vượt ngân sách. Đề xuất phương án xử lý cho từng trường hợp. | 27/11/2026 | 27/11/2026 | [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) |

### Kết quả đạt được tuần 9

* Thống nhất ý tưởng thực hiện dự án **OmniInbox – Hệ thống chăm sóc khách hàng đa kênh** và phân công công việc cho các thành viên.

* Xác định được các nhiệm vụ cá nhân trong quá trình thực hiện dự án
  * Thiết kế và quản lý kiến trúc hệ thống.
  * Triển khai các dịch vụ bảo mật và phân quyền truy cập.
  * Lập dự toán, theo dõi và tối ưu chi phí sử dụng AWS.
  * Đánh giá rủi ro và hỗ trợ tích hợp các thành phần hệ thống.

* Phân tích và lựa chọn mô hình **Serverless kết hợp Event-Driven Architecture** cho hệ thống OmniInbox với các ưu điểm
  * Giảm công việc quản lý và vận hành máy chủ.
  * Tự động mở rộng tài nguyên theo nhu cầu sử dụng.
  * Hỗ trợ xử lý tin nhắn bất đồng bộ.
  * Giảm sự phụ thuộc giữa các thành phần hệ thống.
  * Tối ưu chi phí đối với ứng dụng có lưu lượng truy cập thấp và không ổn định.

* Xác định các dịch vụ AWS phù hợp với từng thành phần của hệ thống.

  | Thành phần | Dịch vụ AWS |
  | --- | --- |
  | Frontend và phân phối nội dung | Amazon S3, CloudFront |
  | API và xử lý nghiệp vụ | API Gateway, Lambda |
  | Hàng đợi tin nhắn | Amazon SQS |
  | Cơ sở dữ liệu | Amazon DynamoDB |
  | Xác thực và phân quyền | Amazon Cognito, IAM |
  | Quản lý thông tin nhạy cảm | SSM Parameter Store |
  | Bảo vệ ứng dụng web | AWS WAF |
  | Giám sát và cảnh báo | CloudWatch, SNS, CloudTrail |
  | AI hỗ trợ trả lời tin nhắn (tùy chọn) | Amazon Bedrock |

* Hoàn thiện sơ đồ kiến trúc hệ thống bằng **draw.io**, sử dụng bộ AWS Architecture Icons và thể hiện đầy đủ các luồng xử lý
  * Luồng truy cập website.
  * Luồng đăng nhập và xác thực người dùng.
  * Luồng tiếp nhận và xử lý tin nhắn.
  * Luồng cập nhật dữ liệu theo thời gian thực.
  * Luồng gửi phản hồi đến khách hàng.
  * Luồng giám sát và cảnh báo hệ thống.

* Xác định phương án bảo mật cho hệ thống
  * Sử dụng Amazon Cognito để xác thực tài khoản nhân viên.
  * Áp dụng nguyên tắc Least Privilege khi thiết kế IAM Roles cho Lambda.
  * Sử dụng Parameter Store với kiểu dữ liệu SecureString để quản lý thông tin nhạy cảm.
  * Kết hợp AWS WAF với CloudFront để kiểm soát các yêu cầu truy cập.
  * Sử dụng CloudTrail để theo dõi lịch sử thay đổi tài nguyên.

* Xây dựng bảng dự toán chi phí vận hành hệ thống tại Region **Asia Pacific (Sydney)** với các giả định sau.

  | Thông số | Giá trị dự kiến |
  | --- | ---: |
  | Số lượng nhân viên | 2 |
  | Số lượng tin nhắn | 6.000/tháng |
  | REST API và Webhook | 12.000 request/tháng |
  | Truy cập nội dung tĩnh | 10.000 request/tháng |
  | Chi phí vận hành cơ sở | **8,45 USD/tháng** |
  | Ngân sách dự kiến | **10 USD/tháng** |

* Đề xuất sử dụng AWS Budgets để theo dõi chi phí với hai ngưỡng cảnh báo
  * **80% ngân sách** tương ứng với 8 USD.
  * **100% ngân sách** tương ứng với 10 USD.

* Xác định phương án xử lý khi luồng tin nhắn bị gián đoạn.
  * Khi mất kết nối WebSocket, nhân viên có thể tải lại hội thoại để xem các tin nhắn đã lưu.
  * Khi xử lý tin nhắn thất bại nhiều lần, chuyển tin sang hàng đợi lỗi để xử lý lại sau khi khắc phục nguyên nhân.
