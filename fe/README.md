# Nous - Frontend

Ứng dụng giao diện người dùng (Frontend) cho hệ thống thương mại điện tử **Nous**, được xây dựng bằng Angular 19 và Tailwind CSS, phục vụ cả khách hàng mua sắm và quản trị viên (Admin).

## Giao diện trang chủ

<img width="1909" height="992" alt="Screenshot 2026-07-27 005453" src="https://github.com/user-attachments/assets/4b6cc63b-9d21-485e-a7c3-0a8e7e74d5e7" />

---

## Technologies (Công nghệ sử dụng)

- **Framework:** Angular 19 (`@angular/core` ^19.2.0, Angular CLI 19.2.16)
- **Ngôn ngữ:** TypeScript (~5.7.2)
- **Styling:** Tailwind CSS (^4.1.17), PostCSS (^8.5.6)
- **Reactive Programming:** RxJS (~7.8.0)
- **Testing:** Jasmine, Karma

---

## Features (Các chức năng chính)

### Trang khách hàng (`features/public/`)
- **Trang chủ & Giới thiệu:** Hiển thị danh mục sản phẩm, sản phẩm nổi bật, voucher khuyến mãi và trang giới thiệu (`about`).
- **Xác thực:** Đăng ký, đăng nhập (`login`, `register`), tự động đính kèm JWT token qua `auth.interceptor.ts` và xử lý lỗi qua `error.interceptor.ts`.
- **Sản phẩm:** Xem chi tiết sản phẩm, chọn kích cỡ (size), xem đánh giá từ người mua.
- **Giỏ hàng & Yêu thích:** Quản lý giỏ hàng qua `cart-drawer` và trang `cart`, lưu sản phẩm yêu thích (`wishlist`).
- **Thanh toán & Đơn hàng:** Trang đặt hàng (`checkout`), thông báo đặt hàng thành công (`order-success`), quản lý thông tin tài khoản (`account-info`) và theo dõi đơn hàng (`my-orders`).
- **AI Chatbot:** Tích hợp `chat-widget` hỗ trợ tư vấn trực tuyến.

### Trang quản trị (`features/admin/`)
- **Bảo vệ route:** Sử dụng `admin.guard.ts` để kiểm soát quyền truy cập khu vực Admin.
- **Dashboard & Thống kê:** Tổng quan hệ thống (`dashboard`) và báo cáo thống kê (`stats`).
- **Quản lý bán hàng:** Quản lý sản phẩm (`products`), danh mục (`categories`), kho hàng (`inventory`), đơn hàng (`orders`) và vận chuyển (`shipping`).
- **Quản lý khuyến mãi & tương tác:** Quản lý mã giảm giá (`voucher`) và kiểm duyệt đánh giá (`manage-reviews`).
- **Quản lý người dùng:** Danh sách khách hàng (`users`) và phân quyền (`roles`).

---

## Requirements (Công cụ cần cài đặt)

- **Node.js:** v18+ hoặc v20+ (khuyến nghị bản LTS tương thích Angular 19)
- **npm:** đi kèm theo Node.js
- **Backend API:** Cần chạy song song server Backend tại `http://localhost:8080` (xem hướng dẫn tại [be/README.md](../be/README.md))

---

## Installation (Hướng dẫn cài đặt)

Di chuyển vào thư mục `fe` và cài đặt các gói phụ thuộc:

```bash
cd fe
npm install
```

---

## Configuration (Cấu hình)

- Hiện tại các service trong `fe/src/app/core/services/` kết nối trực tiếp tới Backend mặc định tại `http://localhost:8080` (ví dụ: `auth.service.ts`, `cart.service.ts`, `category.service.ts`, `chat.service.ts`, `inventory.service.ts`).
- Nếu thay đổi port hoặc domain của Backend, cần cập nhật lại URL tương ứng trong các service tại `fe/src/app/core/services/`.

---

## Run Project (Hướng dẫn chạy dự án)

### Chạy môi trường phát triển (Development)
```bash
cd fe
npm start
# hoặc:
npx ng serve
```
Ứng dụng sẽ chạy tại `http://localhost:4200/` và tự động reload khi chỉnh sửa mã nguồn.

### Build Production
```bash
cd fe
npm run build
```
Kết quả build được lưu trong thư mục `fe/dist/`.

### Chạy Unit Test
```bash
cd fe
npm test
```
