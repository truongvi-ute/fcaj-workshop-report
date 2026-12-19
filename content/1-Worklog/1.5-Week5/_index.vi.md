---
title: "Worklog Tuần 5"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

* Tìm hiểu cách phân phối nội dung và bảo vệ ứng dụng web với Amazon CloudFront và AWS WAF.
* Nắm được kiến thức cơ bản về cơ sở dữ liệu trên AWS và cách tổ chức dữ liệu trong Amazon DynamoDB.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon CloudFront<br>&emsp;+ Content Delivery Network (CDN)<br>&emsp;+ Distribution và Origin<br>&emsp;+ Cache Behavior<br>&emsp;+ Origin Access Control (OAC)<br>- Tìm hiểu cách kết hợp CloudFront với Amazon S3 | 26/10/2026 | 26/10/2026 | [Amazon CloudFront](https://000094.awsfcaj.com/) |
| 3 | - Tìm hiểu AWS WAF<br>&emsp;+ Web Access Control List (Web ACL)<br>&emsp;+ AWS Managed Rules<br>&emsp;+ IP Set<br>&emsp;+ Rate-based Rules<br>- Tìm hiểu cách tích hợp AWS WAF với CloudFront | 27/10/2026 | 27/10/2026 | [AWS WAF](https://000026.awsfcaj.com/) |
| 4 | - Tìm hiểu Module 7 – Databases<br>&emsp;+ Amazon RDS<br>&emsp;+ Amazon Aurora<br>&emsp;+ Amazon DynamoDB<br>&emsp;+ Amazon ElastiCache<br>- So sánh cơ sở dữ liệu SQL và NoSQL | 28/10/2026 | 28/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials) |
| 5 | - Tìm hiểu Amazon DynamoDB<br>&emsp;+ Table, Item và Attribute<br>&emsp;+ Partition Key và Sort Key<br>&emsp;+ Global Secondary Index (GSI)<br>- So sánh On-Demand và Provisioned Capacity | 29/10/2026 | 29/10/2026 | [Amazon DynamoDB](https://000060.awsfcaj.com/) |
| 6 | - Tìm hiểu các thao tác trên DynamoDB<br>&emsp;+ Create, Read, Update, Delete (CRUD)<br>&emsp;+ Query và Scan<br>&emsp;+ Conditional Write<br>&emsp;+ Time to Live (TTL)<br>- Tìm hiểu cách kết nối Lambda với DynamoDB | 30/10/2026 | 30/10/2026 | [Amazon DynamoDB](https://000060.awsfcaj.com/)<br>[AWS Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |

### Kết quả đạt được tuần 5

* Hiểu được nguyên lý hoạt động của **Amazon CloudFront** thông qua cơ chế phân phối nội dung CDN
  * Người dùng gửi yêu cầu truy cập nội dung đến CloudFront.
  * CloudFront định tuyến yêu cầu đến Edge Location phù hợp.
  * **Cache Hit** xảy ra khi CloudFront có thể trả về nội dung đã được lưu trong bộ nhớ đệm.
  * **Cache Miss** xảy ra khi CloudFront cần truy xuất nội dung từ các tầng cache phía trên hoặc Origin, sau đó lưu vào bộ nhớ đệm theo cấu hình và trả về cho người dùng.

* Nắm được cách kết hợp **Amazon CloudFront với Amazon S3** để phân phối website tĩnh
  * Sử dụng S3 Bucket để lưu trữ các tệp HTML, CSS, JavaScript và hình ảnh.
  * Cấu hình CloudFront Distribution với S3 Bucket làm Origin.
  * Sử dụng Origin Access Control (OAC) để xác thực yêu cầu từ CloudFront đến S3.
  * Duy trì Block Public Access và cấu hình Bucket Policy để giới hạn quyền đọc nội dung cho CloudFront Distribution được chỉ định.

* Hiểu được vai trò của **AWS WAF** trong việc bảo vệ ứng dụng web
  * **Web ACL** là tập hợp các quy tắc kiểm soát yêu cầu truy cập.
  * **AWS Managed Rules** là các nhóm quy tắc được AWS xây dựng và cập nhật để hỗ trợ phòng chống các mối đe dọa phổ biến.
  * **IP Set** là tập hợp địa chỉ IP dùng để thiết lập quy tắc cho phép hoặc chặn truy cập.
  * **Rate-based Rules** giới hạn các yêu cầu vượt ngưỡng tần suất đã thiết lập.
  * Có thể kết hợp AWS WAF với CloudFront để kiểm tra và lọc yêu cầu trước khi chuyển đến Origin.

* Phân biệt được cơ sở dữ liệu quan hệ và phi quan hệ.

  | Tiêu chí | SQL | NoSQL |
  | --- | --- | --- |
  | Cấu trúc dữ liệu | Bảng, hàng và cột | Key-value, Document, Graph |
  | Schema | Thường xác định trước | Linh hoạt |
  | Quan hệ dữ liệu | Hỗ trợ JOIN | Tùy thuộc mô hình dữ liệu |
  | Dịch vụ AWS | Amazon RDS, Aurora | DynamoDB, DocumentDB |
  | Ứng dụng | Quản lý đơn hàng, kế toán | Tin nhắn, phiên đăng nhập, dữ liệu sự kiện |

* Nắm được chức năng của các dịch vụ cơ sở dữ liệu trên AWS
  * **Amazon RDS** là dịch vụ quản lý cơ sở dữ liệu quan hệ, hỗ trợ MySQL, PostgreSQL, SQL Server và các hệ quản trị khác.
  * **Amazon Aurora** là cơ sở dữ liệu quan hệ tương thích với MySQL và PostgreSQL.
  * **Amazon DynamoDB** là cơ sở dữ liệu NoSQL được AWS quản lý, hỗ trợ mô hình Serverless.
  * **Amazon ElastiCache** lưu trữ dữ liệu trong bộ nhớ nhằm giảm thời gian truy xuất và tải cho cơ sở dữ liệu chính.

* Hiểu được các thành phần cơ bản trong **Amazon DynamoDB**.

  | Thành phần | Chức năng |
  | --- | --- |
  | Table | Tập hợp các bản ghi |
  | Item | Một bản ghi dữ liệu |
  | Attribute | Thuộc tính của bản ghi |
  | Partition Key (PK) | Xác định phân vùng dữ liệu |
  | Sort Key (SK) | Phân biệt và sắp xếp các bản ghi có cùng Partition Key |
  | Global Secondary Index (GSI) | Hỗ trợ truy vấn theo khóa khác với khóa chính của bảng |

* Phân biệt được hai chế độ quản lý năng lực đọc và ghi của DynamoDB
  * **On-Demand** tính phí theo số lượng yêu cầu đọc và ghi, phù hợp với ứng dụng có lưu lượng khó dự đoán.
  * **Provisioned** cho phép thiết lập trước năng lực đọc (RCU) và ghi (WCU), phù hợp với ứng dụng có lưu lượng tương đối ổn định.

* Hiểu được các thao tác truy xuất và quản lý dữ liệu trong DynamoDB
  * **GetItem** lấy một bản ghi dựa trên khóa chính.
  * **PutItem** thêm mới hoặc thay thế một bản ghi.
  * **UpdateItem** cập nhật thuộc tính của bản ghi.
  * **DeleteItem** xóa bản ghi.
  * **Query** truy vấn dữ liệu theo Partition Key và có thể bổ sung điều kiện cho Sort Key.
  * **Scan** duyệt dữ liệu trong bảng hoặc chỉ mục.
  * **Conditional Write** chỉ thực hiện thao tác ghi khi thỏa mãn điều kiện, hỗ trợ ngăn ghi trùng dữ liệu.
  * **Time to Live (TTL)** tự động dọn dẹp các bản ghi hết hạn theo cơ chế bất đồng bộ.
