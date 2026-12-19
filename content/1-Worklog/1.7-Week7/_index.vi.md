---
title: "Worklog Tuần 7"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

* Tìm hiểu kiến trúc hướng sự kiện và cơ chế xử lý bất đồng bộ trên AWS.
* Nắm được nguyên lý hoạt động của REST API và WebSocket API thông qua Amazon API Gateway.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Event-Driven Architecture<br>&emsp;+ Synchronous và Asynchronous Communication<br>&emsp;+ Tight Coupling và Loose Coupling<br>- Tìm hiểu Amazon SQS và Amazon SNS<br>- So sánh SQS và SNS | 09/11/2026 | 09/11/2026 | [Amazon SQS & SNS](https://000077.awsfcaj.com/) |
| 3 | - Tìm hiểu các thành phần của Amazon SQS<br>&emsp;+ Standard Queue và FIFO Queue<br>&emsp;+ Visibility Timeout<br>&emsp;+ Message Retention Period<br>&emsp;+ Dead-Letter Queue (DLQ)<br>- Tìm hiểu cách tích hợp SQS với Lambda | 10/11/2026 | 10/11/2026 | [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)<br>[Lambda với SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| 4 | - Tìm hiểu Amazon API Gateway<br>&emsp;+ REST API và HTTP API<br>&emsp;+ Resource và Method<br>&emsp;+ Lambda Proxy Integration<br>&emsp;+ Stage và Deployment<br>- Tìm hiểu CORS và Cognito Authorizer | 11/11/2026 | 11/11/2026 | [Amazon API Gateway](https://000066.awsfcaj.com/)<br>[Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| 5 | - Tìm hiểu WebSocket API<br>&emsp;+ Cơ chế kết nối hai chiều<br>&emsp;+ WebSocket Routes<br>&emsp;+ Connection ID<br>- So sánh REST API và WebSocket API | 12/11/2026 | 12/11/2026 | [WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api.html) |
| 6 | - Tìm hiểu cách kết hợp WebSocket với các dịch vụ AWS<br>&emsp;+ Quản lý kết nối bằng DynamoDB<br>&emsp;+ Xử lý sự kiện bằng Lambda<br>&emsp;+ Gửi thông báo đến Client<br>&emsp;+ Xử lý kết nối hết hiệu lực | 13/11/2026 | 13/11/2026 | [API Gateway Management API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-how-to-call-websocket-api-connections.html) |

### Kết quả đạt được tuần 7

* Hiểu được nguyên lý hoạt động của **Event-Driven Architecture** với ba thành phần chính
  * **Event Producer** là thành phần phát sinh sự kiện.
  * **Event Router** tiếp nhận và chuyển tiếp sự kiện đến các thành phần xử lý.
  * **Event Consumer** tiếp nhận và xử lý sự kiện.

* Phân biệt được hai phương thức giao tiếp giữa các thành phần trong hệ thống
  * **Synchronous** yêu cầu bên gửi chờ kết quả xử lý từ bên nhận trước khi tiếp tục.
  * **Asynchronous** cho phép bên gửi tiếp tục thực hiện công việc khác trong khi yêu cầu được xử lý.
  * Việc sử dụng hàng đợi giúp giảm sự phụ thuộc giữa các thành phần và hỗ trợ xử lý khi lưu lượng tăng đột biến.

* Phân biệt được chức năng của **Amazon SQS và Amazon SNS**.

  | Tiêu chí | Amazon SQS | Amazon SNS |
  | --- | --- | --- |
  | Tên đầy đủ | Simple Queue Service | Simple Notification Service |
  | Mô hình | Message Queue | Publish/Subscribe |
  | Cơ chế hoạt động | Consumer lấy tin từ hàng đợi | Phân phối thông báo đến các Subscriber |
  | Mục đích | Xử lý công việc bất đồng bộ | Phát thông báo đến nhiều bên nhận |
  | Trường hợp sử dụng | Xử lý đơn hàng, tin nhắn | Cảnh báo hệ thống, thông báo qua email |

* Nắm được các thành phần và thông số quan trọng của **Amazon SQS**
  * **Standard Queue** hỗ trợ thông lượng cao, có khả năng nhận tin trùng hoặc không đúng thứ tự.
  * **FIFO Queue** đảm bảo thứ tự trong từng Message Group và hỗ trợ chống gửi trùng.
  * **Visibility Timeout** là khoảng thời gian một tin nhắn tạm thời bị ẩn sau khi được Consumer nhận.
  * **Message Retention Period** là thời gian lưu giữ tin nhắn trong hàng đợi.
  * **Dead-Letter Queue (DLQ)** lưu trữ những tin nhắn không được xử lý thành công sau số lần nhận quy định.
  * **Redrive Policy** xác định DLQ và số lần nhận tối đa trước khi chuyển tin nhắn sang DLQ.

* Hiểu được quy trình tích hợp **Amazon SQS với AWS Lambda**
  * Producer gửi tin nhắn vào hàng đợi SQS.
  * Lambda sử dụng Event Source Mapping để lấy các tin nhắn theo từng batch.
  * Lambda thực hiện xử lý dữ liệu.
  * Lambda xóa các tin nhắn khỏi hàng đợi khi xử lý thành công cả batch.
  * Tin nhắn xử lý thất bại có thể được thử lại và chuyển sang DLQ khi vượt ngưỡng cấu hình.
  * Có thể bật ReportBatchItemFailures và trả về danh sách tin nhắn lỗi để chỉ thử lại những tin nhắn thất bại trong batch.

* Nắm được các thành phần cơ bản của **Amazon API Gateway**
  * **Resource** xác định đường dẫn tài nguyên API.
  * **Method** xác định phương thức HTTP như GET, POST, PUT, PATCH và DELETE.
  * **Integration** kết nối API Gateway với dịch vụ xử lý phía sau.
  * **Stage** là môi trường triển khai API như dev, test và prod.
  * **CORS** kiểm soát việc trình duyệt cho phép ứng dụng web truy cập tài nguyên khác nguồn.
  * **Cognito Authorizer** xác thực token do Cognito cấp trước khi cho phép truy cập API được bảo vệ.

* Phân biệt được **REST API và WebSocket API**.

  | Tiêu chí | REST API | WebSocket API |
  | --- | --- | --- |
  | Kiểu giao tiếp | Request – Response | Hai chiều |
  | Kết nối | Theo từng yêu cầu | Duy trì kết nối |
  | Giao thức | HTTP/HTTPS | WS/WSS |
  | Cập nhật dữ liệu | Client chủ động gửi yêu cầu | Server có thể chủ động gửi dữ liệu |
  | Ứng dụng | CRUD, quản lý dữ liệu | Chat, thông báo thời gian thực |

* Hiểu được chức năng của ba Route mặc định trong **WebSocket API**
  * $connect xử lý khi Client thiết lập kết nối.
  * $disconnect xử lý khi Client ngắt kết nối.
  * $default xử lý tin nhắn không khớp với các Route đã định nghĩa.

* Nắm được quy trình xây dựng chức năng gửi thông báo thời gian thực thông qua **API Gateway WebSocket, Lambda và DynamoDB**
  * Client thiết lập kết nối WebSocket với API Gateway.
  * Lambda tiếp nhận và lưu connectionId vào DynamoDB.
  * Khi có dữ liệu mới, Lambda truy vấn danh sách kết nối cần nhận thông báo.
  * Sử dụng PostToConnection để gửi dữ liệu đến Client tương ứng.
  * Xóa thông tin kết nối khi Client ngắt kết nối hoặc khi xác định kết nối không còn hiệu lực.
