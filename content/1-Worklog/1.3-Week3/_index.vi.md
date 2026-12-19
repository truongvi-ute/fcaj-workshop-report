---
title: "Worklog Tuần 3"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

* Nắm được kiến trúc hạ tầng toàn cầu của AWS.
* Tìm hiểu cách thiết kế và quản lý mạng riêng ảo Amazon VPC.
* Làm quen với AWS CLI và AWS CloudShell.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học Module 4 – Going Global<br>&emsp;+ AWS Regions<br>&emsp;+ Availability Zones<br>&emsp;+ Edge Locations<br>- Tìm hiểu các tiêu chí lựa chọn Region | 12/10/2026 | 12/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials) |
| 3 | - Học Module 5 – Networking<br>&emsp;+ Amazon VPC<br>&emsp;+ CIDR Block<br>&emsp;+ Public và Private Subnet<br>&emsp;+ Route Table<br>&emsp;+ Internet Gateway và NAT Gateway | 13/10/2026 | 13/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials) |
| 4 | - Tìm hiểu quy trình xây dựng Amazon VPC<br>&emsp;+ Khởi tạo VPC<br>&emsp;+ Phân chia các Subnet<br>&emsp;+ Khởi tạo Internet Gateway<br>&emsp;+ Cấu hình Route Table | 14/10/2026 | 14/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| 5 | - Tìm hiểu các cơ chế bảo mật mạng<br>&emsp;+ Security Group<br>&emsp;+ Network ACL<br>- Phân biệt Stateful và Stateless<br>- Tìm hiểu AWS Site-to-Site VPN và AWS Direct Connect | 15/10/2026 | 15/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| 6 | - Tìm hiểu AWS CLI và AWS CloudShell<br>- Tìm hiểu các câu lệnh cơ bản<br>&emsp;+ Kiểm tra thông tin tài khoản<br>&emsp;+ Liệt kê EC2 Instances<br>&emsp;+ Liệt kê S3 Buckets | 16/10/2026 | 16/10/2026 | [AWS CLI](https://000011.awsfcaj.com/)<br>[AWS CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html) |

### Kết quả đạt được tuần 3

* Nắm được các thành phần trong **AWS Global Infrastructure**
  * **Region** là khu vực địa lý chứa nhiều Availability Zone.
  * **Availability Zone (AZ)** gồm một hoặc nhiều trung tâm dữ liệu có hạ tầng điện, mạng và làm mát độc lập.
  * **Edge Location** là địa điểm phân phối nội dung gần người dùng cuối, giúp giảm độ trễ truy cập.

* Xác định được 4 tiêu chí quan trọng khi lựa chọn AWS Region
  * Tuân thủ các quy định về lưu trữ dữ liệu.
  * Khoảng cách địa lý đến người dùng.
  * Khả năng cung cấp các dịch vụ AWS cần thiết.
  * Chi phí sử dụng dịch vụ tại từng Region.

* Hiểu được chức năng của các thành phần trong **Amazon VPC**
  * **VPC** cung cấp môi trường mạng riêng biệt trên AWS.
  * **CIDR Block** xác định phạm vi địa chỉ IP của mạng.
  * **Subnet** phân chia VPC thành các mạng con.
  * **Route Table** quy định đường đi của lưu lượng mạng.
  * **Internet Gateway** cho phép VPC kết nối với Internet.
  * **Public NAT Gateway** cho phép tài nguyên trong Private Subnet truy cập Internet mà không cần gán địa chỉ IPv4 công cộng trực tiếp cho từng tài nguyên.

* Hiểu được cách phân chia địa chỉ IP trong một VPC có dải mạng 10.0.0.0/16 trên hai Availability Zone thông qua ví dụ sau.

  | Subnet | CIDR Block | Availability Zone |
  | --- | --- | --- |
  | Public Subnet 1 | 10.0.1.0/24 | AZ 1 |
  | Public Subnet 2 | 10.0.2.0/24 | AZ 2 |
  | Private Subnet 1 | 10.0.3.0/24 | AZ 1 |
  | Private Subnet 2 | 10.0.4.0/24 | AZ 2 |

* Phân biệt được hai cơ chế kiểm soát lưu lượng mạng trong VPC.

  | Tiêu chí | Security Group | Network ACL |
  | --- | --- | --- |
  | Phạm vi áp dụng | Cấp tài nguyên | Cấp Subnet |
  | Cơ chế hoạt động | Stateful | Stateless |
  | Quy tắc | Allow | Allow và Deny |
  | Lưu lượng phản hồi | Tự động cho phép đối với kết nối hợp lệ | Cần cấu hình quy tắc cho cả hai chiều |

* Phân biệt được hai phương thức kết nối hệ thống tại doanh nghiệp với AWS
  * **AWS Site-to-Site VPN** thiết lập kết nối được mã hóa thông qua Internet.
  * **AWS Direct Connect** sử dụng đường truyền mạng chuyên dụng giữa doanh nghiệp và AWS.

* Làm quen với **AWS CloudShell** và cú pháp các câu lệnh AWS CLI cơ bản
  * aws sts get-caller-identity – Kiểm tra thông tin danh tính đang sử dụng.
  * aws ec2 describe-instances – Xem thông tin các EC2 Instance trong Region hiện tại.
  * aws s3 ls – Liệt kê các S3 Bucket của tài khoản.
