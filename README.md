# Ngàn Phương Foods – Full Stack E-commerce

Website bán đặc sản và quà quê nhà. Frontend React/Vite, API Node.js/Express, PostgreSQL (Neon) qua Prisma.

## Tính năng hiện có
- Trang chủ theo nhận diện Ngàn Phương Foods; sử dụng banner Fanpage trong `client/public/assets/page-banner.webp`.
- Danh mục, tìm kiếm, danh sách và trang chi tiết sản phẩm.
- Giỏ hàng phía trình duyệt, đăng ký/đăng nhập JWT.
- Tạo đơn hàng COD/chuyển khoản (ghi nhận phương thức; chưa tích hợp cổng thanh toán tự động).
- Xem đơn hàng cá nhân.
- API quản trị có phân quyền ADMIN: sản phẩm, đơn hàng, thống kê cơ bản.
- Seed danh mục/sản phẩm minh họa và tài khoản admin.

## Yêu cầu
- Node.js 20+
- PostgreSQL hoặc tài khoản Neon

## Cài đặt local

1. Tạo database PostgreSQL/Neon và lấy connection string.
2. Tạo file `server/.env` từ `server/.env.example`, điền `DATABASE_URL`, `JWT_SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`.
3. Tại thư mục gốc:

```bash
npm install
npm install -w server
npm install -w client
```

4. Tạo Prisma Client và schema:

```bash
cd server
npx prisma generate
npx prisma db push
node prisma/seed.js
cd ..
```

5. Chạy frontend + backend:

```bash
npm run dev
```

Frontend: http://localhost:5173  
API: http://localhost:4000/api/health

## Tài khoản quản trị
Được tạo bởi seed từ `ADMIN_EMAIL` và `ADMIN_PASSWORD` trong `server/.env`. Không dùng mật khẩu mẫu trên môi trường thật.

## Deploy
- Backend: Render Web Service, root directory `server`, build command `npm install && npx prisma generate`, start command `npm start`. Thêm biến môi trường `DATABASE_URL`, `JWT_SECRET`, `CLIENT_ORIGIN`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`.
- Frontend: Vercel, root directory `client`, build command `npm run build`, output `dist`. Đặt `VITE_API_URL` bằng URL backend + `/api`.
- Sau khi deploy backend, chạy `npx prisma db push` và `node prisma/seed.js` trong môi trường có quyền truy cập database.

## Việc cần cấu hình trước khi bán hàng thật
1. Thay dữ liệu minh họa bằng danh sách, giá, ảnh, tồn kho và nguồn gốc đã được doanh nghiệp xác nhận.
2. Cấu hình Cloudinary nếu cần tải ảnh lên từ Admin (hiện API nhận URL ảnh).
3. Bổ sung thông tin ngân hàng/QR và đối soát giao dịch; hiện chọn chuyển khoản chỉ ghi nhận phương thức, chưa tự xác nhận tiền.
4. Bổ sung email/SMS thông báo, vận chuyển, chính sách bảo mật/đổi trả, log và sao lưu.
5. Bổ sung giao diện quản trị đầy đủ và kiểm thử bảo mật trước khi mở bán.

## API chính
- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`
- `GET /api/products`, `GET /api/products/:slug`
- `POST /api/orders`, `GET /api/orders/my`
- Admin: `GET /api/admin/orders`, `PATCH /api/admin/orders/:id`, `POST/PATCH/DELETE /api/admin/products`, `GET /api/admin/stats`
"# nganphuongfood" 
"# nganphuongfood" 
