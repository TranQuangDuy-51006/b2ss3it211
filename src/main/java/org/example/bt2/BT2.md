## Mục tiêu
Hiểu cấu trúc HTTP Request, HTTP Response, các HTTP Method và Status Code.
---
# Đề bài
Cho một yêu cầu (Request) và phản hồi (Response) HTTP giả định như sau:
## HTTP Request
```http
POST /api/sanpham HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer abc123
{
   "tenSanPham": "Laptop",
   "gia": 15000000
}
```
---
## HTTP Response
```http
HTTP/1.1 201 Created
Content-Type: application/json
{
   "message": "Tạo sản phẩm thành công"
}
```
---
# Yêu cầu
## 1. Liệt kê các thành phần có trong HTTP Request trên
HTTP Request gồm các thành phần:
- Method
- URL
- Headers
- Body
---
### a. Method
```http
POST
```
- `POST` là phương thức dùng để gửi dữ liệu lên server.
- Thường dùng để tạo mới dữ liệu hoặc tài nguyên.
---
### b. URL
```http
/api/sanpham
```
- Đây là đường dẫn API trên server.
- Trong ví dụ này dùng để thao tác với tài nguyên sản phẩm.
---
### c. Headers
#### Host
```http
Host: example.com
```
Ý nghĩa:
- Xác định tên miền của server nhận request.
---
#### Content-Type
```http
Content-Type: application/json
```
Ý nghĩa:
- Cho server biết dữ liệu gửi lên đang ở định dạng JSON.
---
#### Authorization
```http
Authorization: Bearer abc123
```
Ý nghĩa:
- Dùng để xác thực người dùng.
- `Bearer abc123` là access token được gửi kèm request.
---
### d. Body
```json
{
   "tenSanPham": "Laptop",
   "gia": 15000000
}
```
Ý nghĩa:
- Chứa dữ liệu client gửi lên server.
- Trong ví dụ là thông tin sản phẩm mới.
---
# 2. Liệt kê các thành phần có trong HTTP Response
HTTP Response gồm:
- Status Line
- Headers
- Body
---
## a. Status Line
```http
HTTP/1.1 201 Created
```
Gồm:
- Phiên bản HTTP
- Mã trạng thái HTTP
- Thông báo trạng thái

---

## b. Headers

```http
Content-Type: application/json
```
Ý nghĩa:
- Cho biết dữ liệu trả về ở định dạng JSON.
---
## c. Body
```json
{
   "message": "Tạo sản phẩm thành công"
}
```
Ý nghĩa:
- Nội dung phản hồi từ server gửi về client.
---
## Mã trạng thái `201 Created` thuộc nhóm nào?
- Thuộc nhóm `2xx Success`.
### Ý nghĩa:
- Request đã được xử lý thành công.
- Server đã tạo mới tài nguyên thành công.
---
# 3. Nếu client gửi request:
```http
GET /api/sanpham/999
```
Nhưng sản phẩm không tồn tại thì server sẽ trả về:

```http
404 Not Found
```
## Giải thích
- `404 Not Found` có nghĩa là:
    - Server không tìm thấy tài nguyên được yêu cầu.
    - ID sản phẩm `999` không tồn tại trong hệ thống.
---
# 4. Khi server gặp lỗi xử lý không xác định
Mã trạng thái thường dùng là:
```http
500 Internal Server Error
```
## Ý nghĩa
- Server gặp lỗi trong quá trình xử lý request.
- Đây là lỗi phía server và client không thể tự khắc phục.