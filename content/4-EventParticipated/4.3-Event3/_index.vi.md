---
title: "Event 3"
date: 2026-12-05
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

## Bài thu hoạch “AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City”

### Mục đích của sự kiện

- Cập nhật các công cụ phát triển phần mềm được giới thiệu tại AWS re:Invent 2026.
- Tìm hiểu Kiro và cách ứng dụng AI trong vòng đời phát triển phần mềm.
- Thực hành xây dựng ứng dụng fullstack trong thời gian giới hạn.
- Rèn luyện kỹ năng phân tích yêu cầu, giải quyết vấn đề và quản lý thời gian.

### Đơn vị tổ chức và diễn giả

- AWS First Cloud AI Journey.
- AWS Student Builder Group HUFLIT và cộng đồng AWS Student Builder Group.
- Đại diện AWS Community Builder chia sẻ chuyên đề về Kiro và AI-SDLC.

### Nội dung nổi bật

#### Watch Party – AWS re:Invent 2026

Mở đầu chương trình, người tham dự cùng xem những nội dung nổi bật về Kiro tại AWS re:Invent 2026. Phần giới thiệu giúp em hình dung cách sử dụng AI để hỗ trợ lập trình, tổ chức công việc và theo dõi tiến độ của một dự án phần mềm.

#### Kiro và vòng đời phát triển phần mềm với AI

Phiên chuyên đề giới thiệu cách sử dụng AI trong các giai đoạn phát triển phần mềm, từ phân tích yêu cầu, lập kế hoạch, thiết kế và lập trình đến kiểm thử, triển khai và bảo trì.

Điều em quan tâm là cách cung cấp ngữ cảnh cho Kiro. Khi làm việc với một dự án có sẵn, em cần mô tả cấu trúc mã nguồn, yêu cầu nghiệp vụ và những quy tắc công cụ phải tuân thủ khi đề xuất thay đổi.

#### Build Time – Mini-Hackathon

Trong 90 phút, người tham dự sử dụng Kiro kết hợp với quy trình AgentWorks để xây dựng **Take Ownership**, một website bán laptop, điện thoại và máy tính bảng tân trang.

Ứng dụng gồm hai phần chính.

- **Cửa hàng** cho phép khách hàng tìm kiếm, lọc sản phẩm theo danh mục và tình trạng thiết bị, xem thông tin chi tiết, quản lý giỏ hàng và đặt hàng.
- **Trang quản trị** cho phép người quản lý thêm, chỉnh sửa sản phẩm và theo dõi danh sách đơn hàng.

#### Thực hành phát triển backend

Trong phần thi Build Time, em phụ trách phát triển backend cho [Take Ownership](https://github.com/truongvi-ute/take-ownership). Em tập trung vào các API phục vụ hai nhóm chức năng.

**Quản lý sản phẩm**

- Cung cấp danh sách và thông tin chi tiết sản phẩm.
- Xử lý yêu cầu tìm kiếm và lọc sản phẩm.
- Quản lý số lượng tồn kho, tình trạng thiết bị và tỷ lệ phần trăm pin.
- Hỗ trợ thêm và cập nhật sản phẩm.

**Xử lý đơn hàng**

- Tiếp nhận thông tin đặt hàng và kiểm tra số lượng sản phẩm còn lại.
- Tính giá trị đơn hàng và phí vận chuyển.
- Tạo đơn hàng, trả về mã đơn và cập nhật tồn kho.
- Cung cấp danh sách đơn hàng cho quản trị viên.

Em kiểm tra các quy tắc nghiệp vụ sau tại backend.

| Trường hợp | Cách xử lý |
| --- | --- |
| Tiền hàng từ 500.000 đồng trở lên | Miễn phí vận chuyển |
| Tiền hàng dưới 500.000 đồng | Tính phí vận chuyển 30.000 đồng |
| Sản phẩm đã hết hàng | Từ chối đặt hàng |
| Số lượng đặt vượt quá tồn kho | Trả về thông báo lỗi |
| Đặt hàng thành công | Trừ số lượng đã bán khỏi tồn kho |

#### Kết quả thực hành

- Xây dựng ứng dụng với các chức năng mua hàng và quản trị cơ bản.
- Hoàn thiện các API phục vụ quá trình đặt hàng và tích hợp với giao diện người dùng.
- Xây dựng 20 trường hợp kiểm thử backend bằng pytest cho các quy tắc tính phí vận chuyển và quản lý tồn kho.
- Sử dụng GitHub để quản lý mã nguồn và ghi nhận các thay đổi trong quá trình phát triển.

### Những kiến thức học được

#### Phát triển phần mềm với AI

- Cung cấp ngữ cảnh và các quy tắc nghiệp vụ trước khi yêu cầu AI hỗ trợ lập trình.
- Chia nhỏ yêu cầu phức tạp thành các nhiệm vụ có kết quả cụ thể.
- Đọc lại mã nguồn và kiểm tra hành vi của ứng dụng sau mỗi thay đổi.

#### Phát triển backend

- Xác định dữ liệu đầu vào, kết quả trả về và các trường hợp lỗi của từng API.
- Kiểm tra tính hợp lệ của đơn hàng và đảm bảo số liệu tồn kho nhất quán.
- Sử dụng kiểm thử tự động để kiểm tra các quy tắc nghiệp vụ quan trọng.

#### Quản lý thời gian

- Ưu tiên các chức năng bắt buộc trước khi phát triển tính năng mở rộng.
- Dành thời gian cho việc tích hợp và kiểm thử trong kế hoạch thực hiện.

### Ứng dụng vào công việc

Trong các dự án tiếp theo, em có thể dùng Kiro để phân tích yêu cầu và lập kế hoạch phát triển. Với mỗi quy tắc nghiệp vụ, em sẽ viết trước một vài ví dụ về dữ liệu đầu vào và kết quả mong đợi. Các ví dụ này vừa giúp AI hiểu yêu cầu, vừa giúp em kiểm tra tính chính xác của mã nguồn trước khi tích hợp.

### Trải nghiệm khi tham gia sự kiện

Trong ba sự kiện đã tham gia, Watch & Build Party là dịp em dành nhiều thời gian nhất để trực tiếp xây dựng sản phẩm. Với giới hạn 90 phút, em phải nhanh chóng xác định những API cần ưu tiên để giao diện có thể hoàn thành luồng đặt hàng.

Một chi tiết em nhớ nhất là mốc miễn phí vận chuyển. Hai giỏ hàng có giá trị 499.999 đồng và 500.000 đồng chỉ chênh nhau một đồng nhưng phí vận chuyển lại khác nhau 30.000 đồng. Ví dụ này giúp em thấy vì sao cần kiểm thử cả trường hợp giá trị vừa đúng ngưỡng. Với tồn kho, em cũng cần kiểm tra tại backend để tránh chấp nhận đơn hàng vượt quá số lượng còn lại.

Khi hết thời gian, một số tính năng mở rộng vẫn chưa hoàn thiện. Qua trải nghiệm này, em học được cách giới hạn phạm vi công việc và dành thời gian kiểm tra những chức năng ảnh hưởng trực tiếp đến khách hàng. Kiro hỗ trợ em triển khai nhanh hơn, còn em chịu trách nhiệm đối chiếu kết quả với yêu cầu nghiệp vụ.

<img src="/images/4-EventParticipated/aws-reinvent-2026-watch-and-build-hcmc.png" alt="Ảnh chụp nhóm tại AWS re:Invent 2026 Watch &amp; Build Party ở TP. Hồ Chí Minh" width="800" height="600" loading="lazy" style="max-width: 100%; height: auto;">
