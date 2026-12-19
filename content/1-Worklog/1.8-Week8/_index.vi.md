---
title: "Worklog Tuần 8"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

* Tìm hiểu cách giám sát hệ thống và dự toán chi phí trên AWS.
* Nắm được các nguyên tắc thiết kế kiến trúc AWS Well-Architected Framework.
* Làm quen với Infrastructure as Code (IaC) và AWS CDK.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Module 10 – Monitoring, Compliance and Governance<br>- Tìm hiểu Amazon CloudWatch<br>&emsp;+ Metrics và Logs<br>&emsp;+ Alarms và Dashboards<br>&emsp;+ Log Retention<br>- Tìm hiểu cách gửi cảnh báo qua Amazon SNS | 16/11/2026 | 16/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Amazon CloudWatch](https://000008.awsfcaj.com/) |
| 3 | - Tìm hiểu Module 11 – Pricing and Support<br>&emsp;+ AWS Pricing Models<br>&emsp;+ AWS Support Plans<br>&emsp;+ Cost Optimization<br>- Tìm hiểu cách sử dụng AWS Pricing Calculator | 17/11/2026 | 17/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[AWS Pricing Calculator](https://calculator.aws/) |
| 4 | - Tìm hiểu Module 12 – Migrating to the AWS Cloud<br>&emsp;+ AWS Cloud Adoption Framework<br>&emsp;+ 7 chiến lược Migration<br>- Tìm hiểu Module 13 – Well-Architected Solutions<br>&emsp;+ AWS Well-Architected Framework<br>&emsp;+ AWS Well-Architected Tool | 18/11/2026 | 18/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) |
| 5 | - Tìm hiểu Infrastructure as Code (IaC)<br>&emsp;+ AWS CloudFormation<br>&emsp;+ AWS Serverless Application Model (SAM)<br>&emsp;+ AWS Cloud Development Kit (CDK)<br>- So sánh triển khai thủ công và triển khai bằng IaC | 19/11/2026 | 19/11/2026 | [AWS CloudFormation](https://000037.awsfcaj.com/)<br>[AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html) |
| 6 | - Tìm hiểu AWS CDK với TypeScript<br>&emsp;+ App, Stack và Construct<br>&emsp;+ Cấu trúc dự án CDK<br>&emsp;+ Các câu lệnh CDK CLI<br>- Tổng hợp kiến thức AWS đã tìm hiểu để chuẩn bị cho dự án nhóm | 20/11/2026 | 20/11/2026 | [AWS CDK](https://000038.awsfcaj.com/)<br>[AWS Documentation](https://docs.aws.amazon.com/cdk/v2/guide/home.html) |

### Kết quả đạt được tuần 8

* Nắm được các thành phần chính của **Amazon CloudWatch**
  * **Metrics** ghi nhận các chỉ số hoạt động của tài nguyên AWS theo thời gian.
  * **Logs** lưu trữ nhật ký hoạt động của ứng dụng và dịch vụ.
  * **Log Group** tập hợp các Log Stream có chung cấu hình lưu trữ và phân quyền.
  * **Metric Filter** chuyển đổi các sự kiện trong nhật ký thành chỉ số có thể theo dõi.
  * **Alarms** cảnh báo khi chỉ số đạt điều kiện quy định.
  * **Dashboards** trực quan hóa các chỉ số hoạt động của hệ thống.

* Xác định được một số chỉ số quan trọng cần theo dõi đối với từng dịch vụ AWS.

  | Dịch vụ | Chỉ số | Ý nghĩa |
  | --- | --- | --- |
  | EC2 | CPUUtilization | Tỷ lệ sử dụng CPU |
  | Lambda | Invocations | Số lượt gọi hàm |
  | Lambda | Errors | Số lần thực thi gặp lỗi |
  | Lambda | Duration | Thời gian thực thi hàm |
  | API Gateway | 5XXError | Số lỗi phía máy chủ của REST API |
  | DynamoDB | ThrottledRequests | Số yêu cầu bị giới hạn |
  | SQS | ApproximateNumberOfMessagesVisible | Số tin nhắn ước tính đang chờ xử lý |

* Hiểu được quy trình thiết lập cảnh báo thông qua **CloudWatch Alarm và Amazon SNS**
  * Lựa chọn Metric cần theo dõi.
  * Thiết lập ngưỡng cảnh báo và khoảng thời gian đánh giá.
  * Tạo SNS Topic và đăng ký nhận thông báo qua email.
  * Xác nhận đăng ký thông qua email.
  * CloudWatch gửi thông báo đến SNS khi Alarm chuyển sang trạng thái được cấu hình.

* Nắm được ba trạng thái chính của CloudWatch Alarm
  * **OK** cho biết chỉ số nằm trong phạm vi cho phép.
  * **ALARM** cho biết chỉ số thỏa mãn điều kiện cảnh báo.
  * **INSUFFICIENT_DATA** cho biết chưa có đủ dữ liệu để đánh giá.

* Hiểu được cách sử dụng **AWS Pricing Calculator** để lập dự toán chi phí
  * Tạo một Estimate mới và lựa chọn Region triển khai.
  * Thêm các dịch vụ AWS cần sử dụng.
  * Xác định các thông số đầu vào như số lượng request, thời gian thực thi, dung lượng lưu trữ và lưu lượng truyền tải.
  * Xem chi phí dự kiến của từng dịch vụ và tổng chi phí hàng tháng.
  * So sánh các phương án cấu hình để lựa chọn giải pháp phù hợp với ngân sách.

* Phân biệt được **7 chiến lược di chuyển hệ thống lên AWS (7 Rs)**.

  | Chiến lược | Ý nghĩa |
  | --- | --- |
  | Rehost | Di chuyển ứng dụng lên AWS với ít thay đổi |
  | Replatform | Điều chỉnh một phần nền tảng để tận dụng dịch vụ đám mây |
  | Refactor | Thiết kế lại kiến trúc ứng dụng |
  | Repurchase | Thay thế bằng sản phẩm hoặc dịch vụ phần mềm khác |
  | Relocate | Di chuyển môi trường hạ tầng sang nền tảng tương thích |
  | Retain | Giữ lại hệ thống hiện tại |
  | Retire | Ngừng sử dụng hệ thống không còn cần thiết |

* Nắm được **6 trụ cột của AWS Well-Architected Framework**.

  | Trụ cột | Mục đích |
  | --- | --- |
  | Operational Excellence | Nâng cao hiệu quả vận hành và cải tiến hệ thống |
  | Security | Bảo vệ dữ liệu, tài nguyên và kiểm soát quyền truy cập |
  | Reliability | Đảm bảo độ tin cậy và khả năng phục hồi khi xảy ra sự cố |
  | Performance Efficiency | Sử dụng tài nguyên hiệu quả để đáp ứng yêu cầu hiệu năng |
  | Cost Optimization | Kiểm soát và tối ưu chi phí vận hành |
  | Sustainability | Giảm lãng phí tài nguyên và tác động đến môi trường |

* Hiểu được khái niệm **Infrastructure as Code (IaC)** và những lợi ích khi áp dụng
  * Tự động hóa quá trình khởi tạo và quản lý tài nguyên.
  * Đảm bảo tính nhất quán giữa các môi trường triển khai.
  * Hạn chế sai sót do cấu hình thủ công.
  * Quản lý phiên bản hạ tầng thông qua Git.
  * Dễ dàng tái tạo môi trường khi cần thiết.

* Phân biệt được các công cụ triển khai hạ tầng trên AWS.

  | Công cụ | Đặc điểm |
  | --- | --- |
  | AWS CloudFormation | Khai báo tài nguyên bằng template YAML hoặc JSON |
  | AWS SAM | Đơn giản hóa việc khai báo và triển khai ứng dụng Serverless |
  | AWS CDK | Định nghĩa hạ tầng bằng ngôn ngữ lập trình như TypeScript, Python và Java |

* Làm quen với các thành phần cơ bản của **AWS CDK**
  * **App** là thành phần gốc chứa các Stack của ứng dụng CDK.
  * **Stack** là đơn vị triển khai tập hợp các tài nguyên AWS.
  * **Construct** là thành phần đại diện cho một hoặc nhiều tài nguyên AWS.

* Nắm được chức năng của các câu lệnh CDK CLI cơ bản
  * cdk init – Khởi tạo dự án CDK.
  * cdk bootstrap – Chuẩn bị tài nguyên cần thiết cho môi trường triển khai.
  * cdk synth – Chuyển đổi mã nguồn CDK thành CloudFormation Template.
  * cdk diff – Kiểm tra sự khác biệt giữa cấu hình mới và hạ tầng đã triển khai.
  * cdk deploy – Triển khai Stack lên AWS.
  * cdk destroy – Xóa Stack đã triển khai.
