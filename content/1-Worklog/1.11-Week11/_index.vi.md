---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

* Rà soát quyền truy cập và tìm hiểu cách AWS WAF bảo vệ OmniInbox qua CloudFront.
* Xây dựng kịch bản kiểm thử xác thực và phân biệt vai trò của CloudWatch và CloudTrail.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Rà soát quyền truy cập của AWS Lambda<br>&emsp;+ Execution Role<br>&emsp;+ Trust Policy<br>- Bổ sung quyền truy cập WebSocket API | 07/12/2026 | 07/12/2026 | [WebSocket IAM](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-control-access-iam.html) |
| 3 | - Tìm hiểu AWS WAF kết hợp CloudFront<br>&emsp;+ Web ACL<br>&emsp;+ Managed Rules<br>&emsp;+ Rate-based Rules<br>- Tìm hiểu cơ chế bảo vệ Origin | 08/12/2026 | 08/12/2026 | [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-associating-aws-resource.html)<br>[CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/add-origin-custom-headers.html) |
| 4 | - Tìm hiểu AWS CloudTrail<br>&emsp;+ Management Events<br>&emsp;+ Event History<br>- Phân biệt CloudTrail và CloudWatch | 09/12/2026 | 09/12/2026 | [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| 5 | - Xây dựng kịch bản kiểm thử xác thực<br>&emsp;+ Đăng nhập của người dùng<br>&emsp;+ Xác thực webhook<br>&emsp;+ Kết nối WebSocket<br>- Xác định kết quả mong đợi cho từng trường hợp | 10/12/2026 | 10/12/2026 | [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html)<br>[API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-control-access-iam.html) |
| 6 | - Rà soát kiến trúc bảo mật<br>&emsp;+ Quyền truy cập tài nguyên<br>&emsp;+ Quản lý thông tin nhạy cảm<br>&emsp;+ Giám sát hoạt động<br>- Đối chiếu cấu hình hệ thống với sơ đồ kiến trúc | 11/12/2026 | 11/12/2026 | [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |

### Kết quả đạt được tuần 11

* Xác định được các quyền cần thiết để AWS Lambda tương tác với WebSocket API.
  * Sử dụng quyền execute-api:ManageConnections để gửi dữ liệu đến các kết nối WebSocket.
  * Giới hạn quyền truy cập trong phạm vi API và môi trường triển khai tương ứng.
  * Xác định các chức năng cần cập nhật dữ liệu theo thời gian thực.

* Nắm được cách sử dụng **AWS WAF** kết hợp với Amazon CloudFront để bảo vệ ứng dụng web.
  * Web ACL quản lý tập hợp các quy tắc kiểm soát truy cập.
  * Managed Rules hỗ trợ phát hiện và ngăn chặn các yêu cầu có dấu hiệu bất thường.
  * Rate-based Rules hỗ trợ giới hạn tần suất gửi yêu cầu.
  * Phân biệt các hành động Allow, Block và Count.

* Hiểu được cơ chế bảo vệ Origin thông qua việc sử dụng Custom Header giữa CloudFront và API Gateway nhằm hạn chế các yêu cầu truy cập trực tiếp đến hệ thống Backend.

* Nắm được cách sử dụng **AWS CloudTrail** để theo dõi các hoạt động quản trị tài nguyên AWS.
  * Xác định người thực hiện thao tác.
  * Tra cứu thời gian và dịch vụ phát sinh sự kiện.
  * Theo dõi lịch sử tạo, thay đổi và xóa tài nguyên.
  * Hỗ trợ điều tra nguyên nhân khi xảy ra sự cố.

* Phân biệt được mục đích sử dụng của CloudWatch và CloudTrail.

  | Tiêu chí | CloudWatch | CloudTrail |
  | --- | --- | --- |
  | Mục đích | Giám sát hoạt động hệ thống | Theo dõi hoạt động quản trị |
  | Dữ liệu | Metrics, Logs | API Events |
  | Ứng dụng | Theo dõi hiệu năng, cảnh báo lỗi | Kiểm tra truy cập, lịch sử thay đổi tài nguyên |

* Xác định được các trường hợp cần kiểm thử đối với cơ chế xác thực của hệ thống OmniInbox.

  | Trường hợp kiểm thử | Kết quả mong đợi |
  | --- | --- |
  | Truy cập API yêu cầu xác thực khi chưa đăng nhập | 401 Unauthorized |
  | Gửi Webhook với khóa xác thực không hợp lệ | 403 Forbidden |
  | Kết nối WebSocket khi thiếu Ticket | 401 Unauthorized |
  | Sử dụng lại Ticket đã hết hạn hoặc đã sử dụng | 401 Unauthorized |

* Chuẩn bị cho phần kiểm thử AWS WAF ở [tuần 12](../1.12-week12/) bằng cách xác định chỉ số cần theo dõi trên CloudWatch và sự kiện cần tra cứu trong CloudTrail.
