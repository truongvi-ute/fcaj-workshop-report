---
title: "Worklog Tuần 4"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

* Tìm hiểu khả năng mở rộng hệ thống và kiến trúc Serverless trên AWS.
* Nắm được nguyên lý hoạt động của AWS Lambda và các dịch vụ lưu trữ trên AWS.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học tiếp Module 2 – Compute in the Cloud<br>&emsp;+ Scalability và Elasticity<br>&emsp;+ Amazon EC2 Auto Scaling<br>&emsp;+ Elastic Load Balancing<br>- Tìm hiểu các loại Load Balancer | 19/10/2026 | 19/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials) |
| 3 | - Học Module 3 – Exploring Compute Services<br>&emsp;+ Serverless Computing<br>&emsp;+ AWS Lambda<br>&emsp;+ Amazon ECS và Amazon EKS<br>&emsp;+ AWS Fargate<br>- So sánh EC2, Container và Serverless | 20/10/2026 | 20/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials) |
| 4 | - Tìm hiểu quy trình xây dựng AWS Lambda<br>&emsp;+ Khởi tạo Lambda Function<br>&emsp;+ Cấu hình Runtime và Execution Role<br>&emsp;+ Thiết lập Environment Variables<br>&emsp;+ Tạo Test Event<br>&emsp;+ Xem kết quả thực thi và Logs | 21/10/2026 | 21/10/2026 | [AWS Lambda](https://000022.awsfcaj.com/)<br>[AWS Documentation](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html) |
| 5 | - Tìm hiểu Module 6 – Storage<br>&emsp;+ Amazon EBS<br>&emsp;+ Amazon EFS<br>&emsp;+ Amazon FSx<br>&emsp;+ Amazon S3<br>- Phân biệt Block, File và Object Storage | 22/10/2026 | 22/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials) |
| 6 | - Tìm hiểu cách sử dụng Amazon S3<br>&emsp;+ Khởi tạo S3 Bucket<br>&emsp;+ Upload và Download Object<br>&emsp;+ S3 Storage Classes<br>&emsp;+ S3 Versioning và Lifecycle<br>&emsp;+ Block Public Access và Bucket Policy | 23/10/2026 | 23/10/2026 | [Amazon S3](https://000057.awsfcaj.com/) |

### Kết quả đạt được tuần 4

* Phân biệt được hai khái niệm **Scalability và Elasticity**
  * **Scalability** là khả năng mở rộng tài nguyên để đáp ứng nhu cầu ngày càng tăng của hệ thống.
  * **Elasticity** là khả năng tự động tăng hoặc giảm tài nguyên tùy theo nhu cầu sử dụng thực tế.
  * **Vertical Scaling (Scale Up/Down)** thay đổi cấu hình CPU, RAM của máy chủ.
  * **Horizontal Scaling (Scale Out/In)** tăng hoặc giảm số lượng máy chủ.

* Hiểu được cơ chế hoạt động của **Amazon EC2 Auto Scaling** với ba thông số chính
  * **Minimum Capacity** là số lượng instance tối thiểu.
  * **Desired Capacity** là số lượng instance mong muốn.
  * **Maximum Capacity** là số lượng instance tối đa.
  * Khi kết hợp với Elastic Load Balancing, hệ thống có thể phân phối lưu lượng truy cập giữa các instance và nâng cao tính sẵn sàng.

* Phân biệt được chức năng của các loại **Elastic Load Balancing**
  * **Application Load Balancer (ALB)** phân phối lưu lượng HTTP/HTTPS ở tầng ứng dụng.
  * **Network Load Balancer (NLB)** phân phối lưu lượng TCP, UDP và TLS với độ trễ thấp.
  * **Gateway Load Balancer (GWLB)** phân phối lưu lượng đến các thiết bị mạng ảo như tường lửa.

* Hiểu được sự khác nhau giữa các mô hình triển khai ứng dụng trên AWS.

  | Tiêu chí | EC2 | Container (ECS/EKS) | Lambda |
  | --- | --- | --- | --- |
  | Đơn vị triển khai | Máy chủ ảo | Container | Function |
  | Quản lý hạ tầng | Người dùng | Tùy cấu hình EC2 hoặc Fargate | AWS |
  | Khả năng mở rộng | Auto Scaling | Container Scaling | Tự động |
  | Trường hợp sử dụng | Ứng dụng cần kiểm soát máy chủ | Microservices | Xử lý theo sự kiện |

* Nắm được nguyên lý hoạt động của **AWS Lambda** và các thành phần cơ bản
  * **Trigger** là nguồn sự kiện kích hoạt Lambda Function.
  * **Event** là dữ liệu đầu vào của hàm.
  * **Handler** là hàm tiếp nhận và xử lý sự kiện.
  * **Context** cung cấp thông tin về môi trường thực thi và lần gọi hàm.
  * **Execution Role** cấp quyền cho Lambda truy cập các dịch vụ AWS khác.
  * **Environment Variables** lưu trữ các thông số cấu hình của hàm.

* Biết cách đọc các thông số trong báo cáo thực thi Lambda trên CloudWatch Logs
  * **Duration** là thời gian thực thi hàm.
  * **Billed Duration** là thời gian được sử dụng để tính phí.
  * **Memory Size** là dung lượng bộ nhớ được cấp phát.
  * **Max Memory Used** là mức sử dụng bộ nhớ cao nhất được ghi nhận.

* Phân biệt được ba hình thức lưu trữ dữ liệu trên AWS.

  | Loại lưu trữ | Dịch vụ | Trường hợp sử dụng |
  | --- | --- | --- |
  | Block Storage | Amazon EBS | Ổ đĩa cho EC2, cơ sở dữ liệu |
  | File Storage | Amazon EFS, FSx | Chia sẻ tệp giữa nhiều máy chủ |
  | Object Storage | Amazon S3 | Hình ảnh, video, tài liệu, website tĩnh |

* Hiểu được các tính năng cơ bản của **Amazon S3**
  * **Bucket** là nơi chứa các đối tượng dữ liệu.
  * **Object** là dữ liệu được lưu trữ trong Bucket.
  * **Storage Classes** cho phép lựa chọn lớp lưu trữ phù hợp với tần suất truy cập và chi phí.
  * **Versioning** lưu trữ nhiều phiên bản của cùng một Object, hỗ trợ khôi phục khi ghi đè hoặc xóa nhầm.
  * **Lifecycle** tự động chuyển đổi lớp lưu trữ hoặc xóa dữ liệu theo quy tắc.
  * **Block Public Access** hỗ trợ ngăn chặn việc cấp quyền truy cập công khai ngoài ý muốn.
  * **Bucket Policy** quản lý quyền truy cập tài nguyên trong Bucket.
