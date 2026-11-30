# Nous - Backend

Hệ thống API (Backend) cho nền tảng thương mại điện tử **Nous**, được xây dựng bằng Java 17 và Spring Boot 3.5.7, cung cấp RESTful API cho trang mua sắm khách hàng, trang quản trị Admin, thanh toán VNPay và chatbot AI Gemini.

---

## Technologies (Công nghệ sử dụng)

- **Ngôn ngữ & Framework:** Java 17, Spring Boot 3.5.7
- **Spring Modules:** Spring Web, Spring Data JPA, Spring Security, Spring Validation
- **Cơ sở dữ liệu:** MySQL (`mysql-connector-j`)
- **Xác thực & Bảo mật:** JWT (`io.jsonwebtoken` 0.11.5)
- **Tích hợp bên thứ ba:** VNPay Sandbox, Google Gemini API
- **Tiện ích & Build:** Lombok (1.18.32), Maven (kèm `mvnw` / `mvnw.cmd`)

---

## Features (Các chức năng chính)

- **Xác thực & Phân quyền:** Đăng ký, đăng nhập và cấp phát JWT token; phân quyền truy cập giữa người dùng và Admin.
- **Quản lý sản phẩm & danh mục:** CRUD sản phẩm, danh mục, tìm kiếm sản phẩm, lọc theo danh mục và upload/truy xuất hình ảnh (`uploads/`).
- **Giỏ hàng & Yêu thích:** Quản lý giỏ hàng theo người dùng, thêm/xóa sản phẩm khỏi danh sách yêu thích (Wishlist).
- **Đặt hàng & Thanh toán:** Tạo đơn hàng (`checkout`), quản lý trạng thái đơn hàng, hủy đơn hàng và tích hợp cổng thanh toán VNPay Sandbox.
- **Kho hàng (Inventory):** Cập nhật số lượng tồn kho và lưu lịch sử thay đổi tồn kho.
- **Khuyến mãi & Đánh giá:** Tạo/kiểm tra mã giảm giá (Voucher); gửi, ẩn/hiện và xóa đánh giá sản phẩm.
- **Thống kê & Người dùng:** API thống kê cho Admin, quản lý thông tin người dùng và phân quyền (Role).
- **AI Chatbot:** Tiếp nhận và phản hồi tin nhắn người dùng thông qua Google Gemini API.

---

## Requirements (Công cụ cần cài đặt)

- **JDK:** 17 trở lên
- **Maven:** 3.x (hoặc sử dụng Maven Wrapper `mvnw` / `mvnw.cmd` có sẵn)
- **MySQL Server:** 8.0 trở lên

---

## Installation (Hướng dẫn cài đặt)

### 1. Khởi tạo Database MySQL
Tạo database tên `nous` và import file dump `Dump20251218.sql` từ thư mục gốc của dự án:

```sql
CREATE DATABASE IF NOT EXISTS nous CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

```bash
mysql -u root -p nous < ../Dump20251218.sql
```

### 2. Cài đặt Dependencies & Build
```bash
cd be
# Windows:
.\mvnw.cmd clean install -DskipTests
# macOS/Linux:
./mvnw clean install -DskipTests
```

---

## Configuration (Cấu hình)

Cấu hình nằm tại file `be/src/main/resources/application.properties`:

```properties
spring.application.name=be

# Database (mặc định đang dùng port 3307, đổi thành 3306 nếu dùng port MySQL mặc định)
spring.datasource.url=jdbc:mysql://localhost:3307/nous
spring.datasource.username=root
spring.datasource.password=123456
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# Giới hạn dung lượng upload file
spring.servlet.multipart.max-request-size=10MB

# VNPay Sandbox
vnpay.tmn-code=<YOUR_VNPAY_TMN_CODE>
vnpay.hash-secret=<YOUR_VNPAY_HASH_SECRET>
vnpay.pay-url=https://sandbox.vnpayment.vn/paymentv2/vpcpay.html
vnpay.return-url=http://localhost:8080/api/vnpay/return

# Google Gemini API
gemini.api.key=<YOUR_GEMINI_API_KEY>
gemini.api.url=https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent

# JWT
jwt.secret=<YOUR_JWT_SECRET_AT_LEAST_32_BYTES>
jwt.expiration-ms=86400000
```

> **Lưu ý bảo mật:** Không commit API key, secret key hoặc mật khẩu thật lên repository công khai. Hãy sử dụng biến môi trường hoặc file cấu hình riêng khi deploy.

---

## Run Project (Hướng dẫn chạy dự án)

```bash
cd be
# Windows:
.\mvnw.cmd spring-boot:run
# macOS/Linux:
./mvnw spring-boot:run
```

Server sẽ chạy mặc định tại: `http://localhost:8080`

---

## API Documentation (Danh sách API)

Base URL: `http://localhost:8080`

### Authentication (`/auth`)
| Method | Endpoint | Mô tả |
| --- | --- | --- |
| `POST` | `/auth/register` | Đăng ký tài khoản mới |
| `POST` | `/auth/login` | Đăng nhập và nhận JWT token |

### Products (`/products`)
| Method | Endpoint | Mô tả |
| --- | --- | --- |
| `GET` | `/products` | Lấy danh sách sản phẩm |
| `GET` | `/products/{id}` | Xem chi tiết sản phẩm |
| `GET` | `/products/search` | Tìm kiếm sản phẩm |
| `GET` | `/products/category/{id}` | Lọc sản phẩm theo danh mục |
| `POST` | `/products` | Tạo sản phẩm mới (Admin) |
| `PUT` | `/products/{id}` | Cập nhật sản phẩm (Admin) |
| `DELETE` | `/products/{id}` | Xóa sản phẩm (Admin) |

### Categories (`/categories`)
| Method | Endpoint | Mô tả |
| --- | --- | --- |
| `GET` | `/categories` | Lấy danh sách danh mục |
| `GET` | `/categories/{id}` | Xem chi tiết danh mục |
| `POST` | `/categories` | Tạo danh mục mới (Admin) |
| `PUT` | `/categories/{id}` | Cập nhật danh mục (Admin) |
| `DELETE` | `/categories/{id}` | Xóa danh mục (Admin) |

### Cart (`/api/cart`)
| Method | Endpoint | Mô tả |
| --- | --- | --- |
| `GET` | `/api/cart` | Lấy thông tin giỏ hàng hiện tại |
| `POST` | `/api/cart/add` | Thêm sản phẩm vào giỏ hàng |
| `PUT` | `/api/cart/update/{itemId}` | Cập nhật số lượng sản phẩm trong giỏ |
| `DELETE` | `/api/cart/remove/{itemId}` | Xóa sản phẩm khỏi giỏ hàng |

### Orders (`/api/orders`)
| Method | Endpoint | Mô tả |
| --- | --- | --- |
| `POST` | `/api/orders/checkout` | Đặt hàng / Thanh toán |
| `GET` | `/api/orders` | Lấy tất cả đơn hàng (Admin) |
| `GET` | `/api/orders/my-orders` | Lấy danh sách đơn hàng của người dùng |
| `GET` | `/api/orders/{id}` | Xem chi tiết đơn hàng |
| `PUT` | `/api/orders/{id}/status` | Cập nhật trạng thái đơn hàng (Admin) |
| `PUT` | `/api/orders/{id}/cancel` | Hủy đơn hàng |
| `DELETE` | `/api/orders/{id}` | Xóa đơn hàng (Admin) |

### Vouchers (`/api/vouchers`)
| Method | Endpoint | Mô tả |
| --- | --- | --- |
| `GET` | `/api/vouchers/all` | Lấy danh sách voucher |
| `GET` | `/api/vouchers/check` | Kiểm tra tính hợp lệ của mã giảm giá |
| `POST` | `/api/vouchers/create` | Tạo voucher mới (Admin) |
| `PUT` | `/api/vouchers/admin/{id}` | Cập nhật voucher (Admin) |
| `DELETE` | `/api/vouchers/admin/{id}` | Xóa voucher (Admin) |

### Wishlist (`/api/wishlist`)
| Method | Endpoint | Mô tả |
| --- | --- | --- |
| `GET` | `/api/wishlist/{userId}` | Lấy danh sách yêu thích của người dùng |
| `GET` | `/api/wishlist/check` | Kiểm tra sản phẩm có trong wishlist |
| `POST` | `/api/wishlist/toggle` | Thêm hoặc bỏ sản phẩm khỏi wishlist |

### Reviews (`/api/reviews`)
| Method | Endpoint | Mô tả |
| --- | --- | --- |
| `POST` | `/api/reviews` | Gửi đánh giá sản phẩm |
| `GET` | `/api/reviews/product/{productId}` | Lấy đánh giá theo sản phẩm |
| `GET` | `/api/reviews` | Lấy tất cả đánh giá (Admin) |
| `PUT` | `/api/reviews/{id}/toggle` | Ẩn/hiện đánh giá (Admin) |
| `DELETE` | `/api/reviews/{id}` | Xóa đánh giá (Admin) |

### Inventory, Users, Stats, Chat & Files
| Method | Endpoint | Mô tả |
| --- | --- | --- |
| `GET` | `/api/inventory` | Lấy danh sách tồn kho |
| `PUT` | `/api/inventory/{id}` | Cập nhật tồn kho |
| `GET` | `/api/inventory/{id}/history` | Xem lịch sử thay đổi tồn kho |
| `GET` | `/api/users` | Lấy danh sách người dùng (Admin) |
| `GET` | `/api/users/{id}` | Xem chi tiết người dùng |
| `PUT` | `/api/users/{id}` | Cập nhật thông tin người dùng |
| `PUT` | `/api/users/{id}/role` | Cập nhật quyền người dùng (Admin) |
| `DELETE` | `/api/users/{id}` | Xóa người dùng (Admin) |
| `GET` | `/api/admin/stats` | Lấy dữ liệu thống kê (Admin) |
| `POST` | `/api/chat/send` | Gửi tin nhắn tới AI Chatbot |
| `POST` | `/files/upload` | Upload file/hình ảnh |
| `GET` | `/files/{filename}` | Truy xuất file/hình ảnh đã upload |
