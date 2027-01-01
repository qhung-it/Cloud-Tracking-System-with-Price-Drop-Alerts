# Product Price Tracker with Price-Drop Alerts

Ứng dụng theo dõi giá sản phẩm trên AWS. Người dùng có thể lưu sản phẩm và giá mục tiêu, xem lịch sử giá; tiến trình chạy định kỳ kiểm tra giá và gửi email khi giá mới đạt ngưỡng đã đặt.

## Tổng quan dự án

| Thuộc tính | Giá trị |
|---|---|
| Môn học | Điện toán đám mây (Cloud Computing) |
| Giảng viên hướng dẫn | TS. Huỳnh Xuân Phụng |
| Loại ứng dụng | Serverless web application |
| Nền tảng | Amazon Web Services (AWS) |
| Region triển khai | `us-east-1` |
| Thời gian thực hiện | 4 tuần |

**Sinh viên thực hiện**

- Lê Quang Hưng — 24110230
- Đàng Trung Kiên — 24110261

## Tính năng

- Thêm sản phẩm cần theo dõi gồm tên, URL, giá mục tiêu và email nhận thông báo.
- Xem danh sách sản phẩm và lịch sử giá.
- Cập nhật giá mục tiêu.
- Tự động lấy giá theo lịch 6 giờ/lần, cập nhật giá hiện tại và lưu lịch sử.
- Gửi email qua Amazon SNS khi giá giảm qua ngưỡng mục tiêu.

## Kiến trúc

![Sơ đồ kiến trúc và hai luồng hoạt động](docs/architecture.png)

### Luồng quản lý sản phẩm

1. Người dùng thao tác trên giao diện web tĩnh được lưu trên Amazon S3.
2. Giao diện gọi HTTP API trên Amazon API Gateway.
3. Lambda `ProductAPI` xử lý yêu cầu và đọc/ghi dữ liệu trong DynamoDB.
4. API trả kết quả để giao diện hiển thị danh sách, cập nhật giá mục tiêu hoặc lịch sử.

### Luồng theo dõi giá và cảnh báo

1. Amazon EventBridge Scheduler gọi Lambda `PriceCrawler` theo lịch `rate(6 hours)`.
2. `PriceCrawler` lấy danh sách sản phẩm, truy xuất giá từ URL nguồn và so sánh với giá đã lưu cùng giá mục tiêu.
3. Lambda cập nhật bảng `Products` và ghi lần kiểm tra vào `PriceHistory`.
4. Khi giá cũ còn cao hơn giá mục tiêu và giá mới giảm xuống bằng hoặc thấp hơn ngưỡng, Lambda publish thông báo lên Amazon SNS để gửi email cho subscriber đã xác nhận.
5. Amazon CloudWatch lưu log và metrics phục vụ theo dõi, xử lý lỗi.

## Dịch vụ AWS

| Dịch vụ | Vai trò |
|---|---|
| Amazon S3 | Lưu trữ và phục vụ giao diện web tĩnh |
| Amazon API Gateway | Cung cấp HTTP API cho giao diện |
| AWS Lambda | Chạy `ProductAPI` và `PriceCrawler` |
| Amazon DynamoDB | Lưu sản phẩm và lịch sử giá |
| Amazon EventBridge Scheduler | Kích hoạt crawler định kỳ |
| Amazon SNS | Gửi email cảnh báo |
| Amazon CloudWatch | Log và metrics của các hàm Lambda |

## Dữ liệu

### `Products`

Partition key: `product_id` (String).

| Thuộc tính | Kiểu | Ý nghĩa |
|---|---|---|
| `product_id` | String | Mã duy nhất của sản phẩm |
| `name` | String | Tên sản phẩm |
| `url` | String | URL nguồn giá |
| `current_price` | Number | Giá mới nhất đã kiểm tra |
| `target_price` | Number | Giá mục tiêu của người dùng |
| `email` | String | Email gắn với sản phẩm |
| `last_checked` | String | Thời điểm kiểm tra gần nhất |

### `PriceHistory`

Partition key: `product_id` (String); sort key: `checked_at` (String).

| Thuộc tính | Kiểu | Ý nghĩa |
|---|---|---|
| `product_id` | String | Mã sản phẩm |
| `checked_at` | String | Thời điểm ghi nhận giá |
| `price` | Number | Giá ghi nhận tại thời điểm đó |

## API

| Method | Route | Tác vụ |
|---|---|---|
| `POST` | `/products` | Thêm sản phẩm |
| `GET` | `/products` | Lấy danh sách sản phẩm |
| `PUT` | `/products/{product_id}/target` | Cập nhật giá mục tiêu |
| `GET` | `/products/{product_id}/history` | Lấy lịch sử giá |

API Gateway invoke URL được cấu hình trong giao diện tại `src/main/webapp/index.html`. Khi triển khai một môi trường mới, cập nhật URL này theo endpoint của API mới.

## Chạy và triển khai

### Giao diện

- Mở `src/main/webapp/index.html` trong trình duyệt để kiểm tra giao diện với API đã cấu hình.
- Để triển khai, tải file giao diện lên bucket S3 và bật Static website hosting theo cấu hình môi trường AWS.

### Backend Java trong repository

Repository có cấu hình Maven tạo WAR cho Jakarta EE 8. Cần JDK 8+ và Maven:

```bash
mvn package
```

Artifact được tạo trong `target/`. Các luồng AWS `ProductAPI` và `PriceCrawler` được mô tả trong báo cáo triển khai; mã nguồn Lambda và hạ tầng AWS không nằm trong repository hiện tại.

## Demo và tài liệu

- [Video demo](https://drive.google.com/file/d/1E7xhtGTXPxPmbdu0t8GHfog5VK_zf_QA/view?usp=drive_link)
- Sơ đồ kiến trúc: [docs/architecture.png](docs/architecture.png)
- Tài liệu cấu hình và minh chứng theo tuần: `Cloud-tuan1.docx`, `Cloud-tuan2.docx`, `Cloud-tuan3.docx`, `Cloud-tuan4.docx`.
- Bản báo cáo lưu trong thư mục `BaoCao/`.

## Kết quả kiểm thử được báo cáo

Báo cáo tuần 4 ghi nhận kiểm thử end-to-end với Lambda `PriceCrawler`: giá sản phẩm thay đổi từ `25` xuống `19.99` khi giá mục tiêu là `20`; DynamoDB cập nhật giá và lịch sử; SNS gửi email cảnh báo; CloudWatch ghi nhận lần chạy thành công.

## Chi phí và quản lý tài nguyên AWS

Các số liệu dưới đây được ghi nhận trong báo cáo tuần 4 tại thời điểm kiểm tra trên AWS Learner Lab. Chi phí thực tế có thể thay đổi theo Region, mức sử dụng, hạn mức miễn phí và thời điểm xem Billing.

### Theo dõi Lambda

CloudWatch được dùng để xem số lượt gọi, thời gian chạy, lỗi và throttling trong khoảng thời gian báo cáo (3 giờ):

| Chỉ số | `ProductAPI` | `PriceCrawler` |
|---|---:|---:|
| Số lượt gọi | 26 | 2 |
| Thời gian chạy trung bình | 65.47 ms | 543 ms |
| Thời gian chạy nhỏ nhất | 7.47 ms | 442 ms |
| Thời gian chạy lớn nhất | 162 ms | 643 ms |
| Lỗi | 0 (100% thành công) | 0 (100% thành công) |
| Throttling | 0 | 0 |

| Tài nguyên Lambda | `ProductAPI` | `PriceCrawler` |
|---|---:|---:|
| Memory cấp phát | 256 MB | 512 MB |
| Timeout | 30 giây | 60 giây |
| Ephemeral storage | 512 MB | 512 MB |

Theo báo cáo, `PriceCrawler` dùng tối đa 95 MB trong lần kiểm thử ghi nhận. Có thể đánh giá giảm memory xuống 256 MB hoặc 128 MB để giảm chi phí theo GB-giây, nhưng cần chạy lại kiểm thử và theo dõi duration/lỗi trước khi áp dụng. Hai Lambda không bật SnapStart.

### DynamoDB và chi phí ghi nhận

| Bảng / dịch vụ | Mức sử dụng ghi nhận | Chi phí ghi nhận |
|---|---|---:|
| `Products` | 2 sản phẩm; lần Scan ghi nhận 2 RCUs | $0.00 |
| `PriceHistory` | 27 bản ghi; lần Scan ghi nhận 2 RCUs | $0.00 |
| Lambda | 28 lượt gọi tổng cộng | $0.00 |
| S3 | Lưu trữ giao diện | $0.00 |
| API Gateway | Request API | $0.00 |
| SNS | Email cảnh báo đã gửi thành công | $0.00 |
| EventBridge | Lượt kích hoạt lịch | $0.00 |
| CloudWatch | Log stream và metrics cơ bản | $0.00 |

AWS Cost Explorer tại thời điểm báo cáo hiển thị **Total cost: $0.00** và **Average monthly cost: $0.00** (16 dịch vụ). Đây là số liệu của môi trường và thời điểm kiểm tra, không phải cam kết chi phí khi triển khai ở tài khoản khác hoặc khi vượt Free Tier.

### Biện pháp quản lý và tối ưu

- Dùng dịch vụ serverless và lịch kiểm tra 6 giờ/lần để tránh duy trì máy chủ chạy liên tục.
- Chọn memory và timeout Lambda theo workload; xem CloudWatch trước khi điều chỉnh cấu hình.
- Tránh ghi DynamoDB khi dữ liệu không thay đổi và theo dõi số lượng bản ghi/lượt đọc ghi.
- Cân nhắc cấu hình TTL cho `PriceHistory` nếu cần giới hạn thời gian lưu lịch sử.
- Theo dõi usage và chi phí bằng CloudWatch cùng Billing and Cost Management/Cost Explorer.
- Dọn tài nguyên thử nghiệm không còn sử dụng sau khi hoàn tất bài lab.

## Ghi chú vận hành

- Giá chỉ được lấy thành công nếu URL nguồn truy cập được và có định dạng mà crawler hỗ trợ.
- Với SNS, email cần xác nhận subscription trước khi nhận thông báo. Một subscription của topic nhận thông báo publish tới topic; trường `email` trong item DynamoDB không tự tạo subscription riêng.
- Cấu hình public access của S3 cần được đánh giá theo cách phân phối frontend thực tế; không đưa credential, account ID hay thông tin cá nhân vào repository.
- Có thể cân nhắc TTL cho `PriceHistory` nếu cần giới hạn thời gian lưu dữ liệu và giảm tăng trưởng dung lượng.
