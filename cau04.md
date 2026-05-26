Báo cáo phân tích kiến trúc: Lựa chọn SOAP và REST cho hệ thống tài chính
Phần 1 – Phân tích logic

Trong hệ thống công ty tài chính đang chuyển đổi số, hai nhóm hệ thống có yêu cầu hoàn toàn khác nhau:

Legacy Core Banking → ưu tiên tính toàn vẹn dữ liệu, bảo mật, độ tin cậy.
Microservices hiện đại → ưu tiên hiệu suất, mở rộng và tốc độ phát triển.

Do đó không nên dùng một giải pháp duy nhất cho cả hai.

1. Phân tích SOAP

SOAP (Simple Object Access Protocol) là một giao thức Web Service dựa trên XML.

Ưu điểm

Bảo mật mạnh

Hỗ trợ WS-Security
Hỗ trợ:
Digital Signature
Encryption
Authentication
Token Security
Phù hợp với ngân hàng và tài chính

Độ tin cậy cao

Hỗ trợ:
ACID transaction
Distributed transaction
Message reliability

Ví dụ:

Một giao dịch chuyển tiền:

Trừ tiền tài khoản A
↓
Cộng tiền tài khoản B
↓
Ghi lịch sử giao dịch

Nếu bước 3 lỗi:

Rollback toàn bộ

SOAP hỗ trợ tốt trường hợp này.

Hợp đồng dịch vụ rõ ràng

Thông qua:

WSDL
(Web Service Description Language)

Client và Server có hợp đồng cố định.

Nhược điểm

Hiệu suất thấp

Do XML:

<Transaction>
   <AccountId>123</AccountId>
   <Amount>1000</Amount>
</Transaction>

XML dài hơn JSON:

{
"accountId":123,
"amount":1000
}

→ tăng kích thước dữ liệu

→ tốn băng thông

→ xử lý chậm hơn

Phức tạp

Cần:

WSDL
XSD
SOAP Envelope
SOAP Header
SOAP Body

Khó phát triển nhanh.

2. Phân tích REST

REST (Representational State Transfer) là phong cách kiến trúc sử dụng HTTP.

Ưu điểm

Hiệu suất cao

Thông thường sử dụng JSON:

{
"id":1,
"name":"Phone"
}

JSON:

nhẹ
parse nhanh
ít băng thông

Stateless

Mỗi request độc lập:

GET /api/products/1

Không lưu trạng thái phiên trên server.

Lợi ích:

dễ scale ngang
dễ triển khai cloud

Phát triển nhanh

Dễ dùng:

GET
POST
PUT
DELETE

Tích hợp tốt:

Web
Mobile
IoT
Microservices

Khả năng mở rộng cao

Phù hợp:

Docker
Kubernetes
API Gateway
Nhược điểm

Bảo mật không mạnh bằng SOAP

REST thường dùng:

JWT
OAuth2
HTTPS

Không có chuẩn bảo mật tích hợp mạnh như:

WS-Security

Không hỗ trợ transaction phân tán tốt

Ví dụ:

Service A
↓
Service B
↓
Service C

Nếu B lỗi:

REST không tự rollback toàn bộ.

Phải dùng:

Saga Pattern
Event-driven architecture
So sánh trực tiếp
Tiêu chí	SOAP	REST
Dữ liệu	XML	JSON/XML
Hiệu suất	Thấp hơn	Cao
Bảo mật	Rất mạnh (WS-Security)	JWT/OAuth2
Transaction	Hỗ trợ tốt	Hạn chế
Độ phức tạp	Cao	Thấp
Khả năng mở rộng	Trung bình	Rất tốt
Phát triển nhanh	Chậm	Nhanh
Tích hợp mobile	Kém	Tốt
Đề xuất kiến trúc
Hệ thống Legacy Core Banking

Khuyến nghị: SOAP

Lý do

1. Bảo mật

Ngân hàng cần:

mã hóa
chữ ký số
xác thực mạnh

SOAP + WS-Security phù hợp.

2. Transaction

Ví dụ:

Chuyển khoản liên ngân hàng

Các bước:

Trừ tiền
↓
Gửi dữ liệu
↓
Cộng tiền
↓
Lưu log

Nếu lỗi:

Rollback toàn bộ

SOAP hỗ trợ tốt hơn.

3. Tuân thủ quy định tài chính

Nhiều hệ thống doanh nghiệp cũ:

ERP
Banking Core
Payment Gateway

vẫn dùng SOAP.

Hệ thống Microservices mới

Khuyến nghị: REST

Lý do

1. Hiệu suất

Ứng dụng:

mobile
web
API Gateway

cần:

phản hồi nhanh
payload nhỏ

REST + JSON phù hợp.

2. Dễ mở rộng

Microservices thường:

User Service
Order Service
Payment Service
Inventory Service

REST hỗ trợ:

Load Balancing
Docker
Kubernetes

rất tốt.

3. Tốc độ phát triển

Developer dễ tạo API:

@GetMapping
@PostMapping
@PutMapping
@DeleteMapping

Thời gian triển khai nhanh.

Kiến trúc tổng thể đề xuất
Mobile/Web App
|
|
API Gateway
|
--------------------------------
|              |              |
User Service   Order Service   Product Service
|              |              |
--------------------------------
|
|
REST + JSON
|
|
Integration Layer
|
|
SOAP Adapter Layer
|
|
Legacy Core Banking System

Ý tưởng:

Microservices giao tiếp bằng REST
Legacy giữ SOAP
Tầng Integration làm cầu nối

Tránh sửa trực tiếp hệ thống cũ.

Phần 2 – Glossary (Khái niệm cốt lõi)
SOAP

SOAP (Simple Object Access Protocol)

Giao thức Web Service
Dựa trên XML

WSDL

Web Service Description Language
Mô tả hợp đồng dịch vụ

WS-Security

Chuẩn bảo mật cho SOAP

SOAP Envelope

Khung chứa message SOAP

SOAP Body

Nội dung dữ liệu

SOAP Header

Metadata:
authentication
transaction
security
REST

REST

Kiến trúc Web Service dựa trên HTTP

Resource

Ví dụ:

/api/customers
/api/orders

Stateless

Server không lưu trạng thái request.

HTTP Methods

GET     → đọc dữ liệu
POST    → tạo mới
PUT     → cập nhật
DELETE  → xóa

JSON

JavaScript Object Notation

Ví dụ:

{
"id":1,
"name":"Laptop"
}
Kết luận cuối cùng

Khuyến nghị cho công ty:

Legacy Core Banking

SOAP + WS-Security

Lý do:

bảo mật cao
transaction mạnh
độ tin cậy cao

Microservices mới

REST + JSON + JWT + HTTPS

Lý do:

hiệu suất tốt
dễ mở rộng
phát triển nhanh
tích hợp mobile/web thuận lợi

Đây là mô hình phổ biến trong nhiều doanh nghiệp tài chính lớn: giữ phần lõi ổn định bằng SOAP và phát triển các dịch vụ mới bằng REST.