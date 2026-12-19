---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Triển khai cơ chế xác thực, quản lý thông tin nhạy cảm và phân quyền truy cập cho hệ thống OmniInbox.
* Áp dụng các nguyên tắc bảo mật trên AWS vào dự án thực tế.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Triển khai Amazon Cognito<br>&emsp;+ User Pool<br>&emsp;+ App Client<br>&emsp;+ Phương thức xác thực | 30/11/2026 | 30/11/2026 | [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html) |
| 3 | - Quản lý tài khoản người dùng<br>&emsp;+ Khởi tạo tài khoản nhân viên<br>&emsp;+ Thiết lập chính sách mật khẩu<br>- Kiểm tra chức năng đăng nhập | 01/12/2026 | 01/12/2026 | [Cognito User Management](https://docs.aws.amazon.com/cognito/latest/developerguide/how-to-create-user-accounts.html) |
| 4 | - Triển khai SSM Parameter Store<br>&emsp;+ Quản lý thông tin nhạy cảm<br>&emsp;+ Mã hóa dữ liệu bằng AWS KMS<br>- Kiểm tra quyền truy cập tham số | 02/12/2026 | 02/12/2026 | [SSM Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/secure-string-parameter-kms-encryption.html) |
| 5 | - Xây dựng IAM Roles cho các dịch vụ AWS<br>&emsp;+ AWS Lambda<br>&emsp;+ Amazon API Gateway<br>- Cấu hình IAM Policies theo chức năng | 03/12/2026 | 03/12/2026 | [AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html) |
| 6 | - Rà soát cấu hình bảo mật<br>&emsp;+ Trust Policy<br>&emsp;+ Permission Policy<br>&emsp;+ Phạm vi truy cập tài nguyên<br>- Đối chiếu các tài nguyên đã triển khai với sơ đồ kiến trúc | 04/12/2026 | 04/12/2026 | [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |

### Kết quả đạt được tuần 10

* Triển khai các thành phần xác thực và phân quyền cho hệ thống OmniInbox tại Region **Asia Pacific (Sydney)**.

* Sử dụng **Amazon Cognito** để quản lý và xác thực tài khoản nhân viên.
  * Thiết lập cơ chế đăng nhập bằng email và mật khẩu.
  * Giới hạn quyền tạo tài khoản cho quản trị viên.
  * Khởi tạo hai tài khoản nhân viên phục vụ thử nghiệm.
  * Kiểm tra khả năng đăng nhập và trạng thái xác thực của người dùng.

* Hiểu được vai trò của các loại token trong quá trình xác thực và duy trì phiên đăng nhập.
  * **ID Token** chứa thông tin định danh người dùng.
  * **Access Token** phục vụ việc kiểm soát quyền truy cập.
  * **Refresh Token** cho phép làm mới phiên xác thực.

* Sử dụng **SSM Parameter Store** để quản lý tập trung các thông tin nhạy cảm của hệ thống, bao gồm khóa xác thực Webhook, khóa xác thực Origin và Telegram Bot Token.
  * Mã hóa thông tin nhạy cảm bằng SecureString kết hợp AWS KMS.
  * Hạn chế nguy cơ lộ thông tin xác thực trong mã nguồn.
  * Quản lý quyền truy cập thông qua IAM Policies.

* Xây dựng hệ thống phân quyền cho các dịch vụ AWS.

  | Dịch vụ | Số lượng IAM Role | Mục đích |
  | --- | ---: | --- |
  | AWS Lambda | 5 | Phân quyền riêng cho từng chức năng xử lý nghiệp vụ |
  | Amazon API Gateway | 1 | Cho phép ghi nhật ký hoạt động lên CloudWatch |

* Áp dụng nguyên tắc **Least Privilege** trong quá trình xây dựng IAM Policies.
  * Chỉ cấp các quyền cần thiết cho từng chức năng.
  * Giới hạn phạm vi truy cập theo tài nguyên cụ thể.
  * Phân biệt vai trò của Trust Policy và Permission Policy.
  * Hạn chế sử dụng các chính sách cấp quyền toàn phần.

* Nắm được cách kết hợp Amazon Cognito, IAM, SSM Parameter Store và AWS KMS để xây dựng cơ chế bảo mật cho ứng dụng Serverless.
