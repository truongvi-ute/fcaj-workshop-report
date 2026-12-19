---
title: "Worklog Tuần 12"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12

* Áp dụng kiến thức từ [tuần 11](../1.11-week11/) để kiểm thử AWS WAF trên CloudFront và truy vết thay đổi cấu hình của OmniInbox.
* Phân tích chi phí AWS WAF, xác định cách tách môi trường thử nghiệm AWS CDK và rà soát quy trình dọn dẹp tài nguyên.

### Công việc trong tuần

| Thứ | Công việc | Ngày theo kế hoạch | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Rà soát luồng truy cập từ CloudFront đến S3 và REST API. | 14/12/2026 | 14/12/2026 | [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/add-origin-custom-headers.html) |
| 3 | Kiểm thử AWS WAF, đối chiếu kết quả trên CloudWatch và tra cứu sự kiện trong CloudTrail. | 15/12/2026 | 15/12/2026 | [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-associating-aws-resource.html)<br>[AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| 4 | Tính tỷ trọng chi phí AWS WAF trong tổng dự toán và so sánh chi phí vận hành với ngân sách tháng. | 16/12/2026 | 16/12/2026 | [Đề xuất dự án](../../2-proposal/)<br>[AWS Pricing Calculator](https://calculator.aws/#/estimate?id=2ec318ee48e87a4d9bcf951d3d545e9e7c58b79f) |
| 5 | Rà soát cách phân biệt tài nguyên của môi trường thử nghiệm AWS CDK với bản demo triển khai thủ công. | 17/12/2026 | 16/12/2026 | [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/stacks.html) |
| 6 | Rà soát thứ tự dọn dẹp sau buổi demo và xác định các tài nguyên dùng chung cần giữ lại. | 18/12/2026 | 16/12/2026 | [Quản lý tài nguyên AWS](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/checklistforunwantedcharges.html) |

### Kết quả đạt được tuần 12

* Kiểm tra được cách CloudFront chuyển yêu cầu tải giao diện đến S3 và yêu cầu gọi API đến API Gateway.
* Đối chiếu phản hồi HTTP với chỉ số trên CloudWatch để xác định nhóm quy tắc AWS WAF đã chặn yêu cầu.
* Tra cứu thời điểm tạo Web ACL trong CloudTrail và xác nhận nhật ký được lưu trên S3.
* Trong [dự toán tuần 9](../1.9-week9/), AWS WAF chiếm **7,01 USD trên 8,45 USD/tháng** (khoảng 83,0%). Tổng dự toán thấp hơn ngân sách 10 USD/tháng là **1,55 USD**, chưa tính Amazon Bedrock và thuế.
* Xác định cách phân biệt hai môi trường bằng tên và thẻ tài nguyên. Môi trường thử nghiệm CDK cần có bảng dữ liệu, đường dẫn Parameter Store và bot Telegram riêng để tránh ảnh hưởng đến bản demo.
* Xác định thứ tự dọn dẹp sau khi kết thúc demo. Trước tiên cần lưu dữ liệu cần thiết, dừng nguồn gửi tin và kiểm tra các tin còn trong hàng đợi. Các tài nguyên dùng chung như bucket lưu nhật ký và chủ đề SNS cần được giữ lại.
