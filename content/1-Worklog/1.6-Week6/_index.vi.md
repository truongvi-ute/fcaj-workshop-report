---
title: "Worklog Tuần 6"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

* Tìm hiểu các cơ chế bảo mật và mã hóa dữ liệu trên AWS.
* Nắm được cách quản lý thông tin nhạy cảm, xác thực người dùng và theo dõi hoạt động trên tài khoản AWS.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Module 9 – Security<br>&emsp;+ Data Protection<br>&emsp;+ Encryption at Rest<br>&emsp;+ Encryption in Transit<br>- Tìm hiểu AWS Key Management Service (KMS) | 02/11/2026 | 02/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[AWS KMS](https://000033.awsfcaj.com/) |
| 3 | - Tìm hiểu AWS Systems Manager Parameter Store<br>&emsp;+ String, StringList và SecureString<br>&emsp;+ Standard và Advanced Parameters<br>&emsp;+ Phân quyền truy cập Parameter<br>- So sánh Parameter Store và AWS Secrets Manager | 03/11/2026 | 03/11/2026 | [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html) |
| 4 | - Tìm hiểu Amazon Cognito<br>&emsp;+ User Pool và Identity Pool<br>&emsp;+ App Client<br>&emsp;+ Password Policy<br>&emsp;+ Multi-Factor Authentication (MFA)<br>- Tìm hiểu quy trình quản lý tài khoản người dùng | 04/11/2026 | 04/11/2026 | [Amazon Cognito](https://000141.awsfcaj.com/) |
| 5 | - Tìm hiểu JSON Web Token (JWT)<br>&emsp;+ Header, Payload và Signature<br>&emsp;+ ID Token và Access Token<br>&emsp;+ Refresh Token<br>- Tìm hiểu quy trình đăng nhập và duy trì phiên đăng nhập với Cognito | 05/11/2026 | 05/11/2026 | [Cognito Tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| 6 | - Tìm hiểu AWS CloudTrail<br>&emsp;+ Event History<br>&emsp;+ Management Events<br>&emsp;+ Data Events<br>&emsp;+ Trail<br>- Tìm hiểu cách tra cứu lịch sử hoạt động trên tài khoản AWS | 06/11/2026 | 06/11/2026 | [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |

### Kết quả đạt được tuần 6

* Phân biệt được hai hình thức mã hóa dữ liệu trên AWS
  * **Encryption at Rest** bảo vệ dữ liệu khi lưu trữ trên Amazon S3, Amazon EBS và Amazon DynamoDB.
  * **Encryption in Transit** bảo vệ dữ liệu trong quá trình truyền tải thông qua HTTPS và TLS.

* Hiểu được chức năng của **AWS Key Management Service (KMS)** trong việc tạo, quản lý và kiểm soát quyền sử dụng khóa mã hóa.
  * **AWS Owned Keys** là khóa do AWS sở hữu và quản lý.
  * **AWS Managed Keys** là khóa được dịch vụ AWS tạo và quản lý trong tài khoản khách hàng.
  * **Customer Managed Keys** là khóa do khách hàng chủ động tạo, cấu hình và quản lý quyền sử dụng.

* Nắm được các kiểu dữ liệu trong **AWS Systems Manager Parameter Store**.

  | Kiểu dữ liệu | Chức năng |
  | --- | --- |
  | String | Lưu trữ chuỗi văn bản thông thường |
  | StringList | Lưu trữ danh sách giá trị phân cách bằng dấu phẩy |
  | SecureString | Lưu trữ giá trị được mã hóa bằng AWS KMS |

* Phân biệt được **Parameter Store và AWS Secrets Manager**.

  | Tiêu chí | Parameter Store | Secrets Manager |
  | --- | --- | --- |
  | Mục đích | Quản lý tham số cấu hình | Quản lý thông tin bí mật |
  | Mã hóa | AWS KMS với SecureString | AWS KMS |
  | Tự động xoay vòng bí mật | Không tích hợp sẵn | Có hỗ trợ |
  | Chi phí | Miễn phí lưu trữ tham số Standard | Tính phí theo số lượng secret và lượt gọi API |

* Hiểu được các thành phần và tính năng của **Amazon Cognito**
  * **User Pool** quản lý tài khoản và xác thực người dùng.
  * **Identity Pool** cung cấp thông tin xác thực AWS tạm thời để truy cập tài nguyên được cấp quyền.
  * **App Client** cấu hình cách ứng dụng tương tác với User Pool.
  * **Password Policy** quy định độ dài và độ phức tạp của mật khẩu.
  * **MFA** bổ sung bước xác thực nhằm tăng cường bảo mật tài khoản.

* Nắm được cấu trúc của **JSON Web Token (JWT)** do Cognito ký gồm ba thành phần
  * **Header** chứa thông tin về loại token và thuật toán ký.
  * **Payload** chứa các thông tin như định danh người dùng, quyền truy cập và thời gian hết hạn, tùy loại token.
  * **Signature** là chữ ký giúp kiểm tra tính toàn vẹn và nguồn gốc của token.

* Phân biệt được ba loại token trong Amazon Cognito.

  | Loại token | Chức năng |
  | --- | --- |
  | ID Token | Chứa thông tin định danh của người dùng |
  | Access Token | Cho phép truy cập các tài nguyên được cấp quyền |
  | Refresh Token | Sử dụng để lấy ID Token và Access Token mới |

* Hiểu được quy trình xác thực người dùng với Amazon Cognito
  * Người dùng nhập thông tin đăng nhập trên ứng dụng.
  * Cognito kiểm tra thông tin và thực hiện xác thực.
  * Sau khi xác thực thành công, Cognito trả về các token.
  * Ứng dụng sử dụng Access Token để gửi yêu cầu đến API được bảo vệ.
  * Khi token hết hạn, ứng dụng có thể sử dụng Refresh Token còn hiệu lực để duy trì phiên đăng nhập.

* Nắm được chức năng của **AWS CloudTrail**
  * **Event History** hỗ trợ tra cứu các sự kiện quản trị trong 90 ngày gần nhất theo từng Region.
  * **Management Events** ghi nhận các thao tác quản trị tài nguyên AWS.
  * **Data Events** ghi nhận các thao tác trên dữ liệu khi được cấu hình.
  * **Trail** cho phép lưu trữ nhật ký hoạt động lâu dài trên Amazon S3.
