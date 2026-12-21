# Fast Byte Demo - Next.js

Ứng dụng frontend Fast Byte được xây dựng bằng Next.js 16 và React 19. Repository này chỉ chứa mã nguồn và cấu hình triển khai frontend; không còn container, database, plugin hay cấu hình vận hành WordPress nội bộ.

## Chạy local

Yêu cầu Node.js 20.9 trở lên, khuyến nghị Node.js 22.

```powershell
Copy-Item .env.example .env.local
npm ci
npm run dev
```

Điền các URL trong `.env.local` trước khi chạy. Phần blog của frontend hiện đọc dữ liệu từ một WordPress REST API bên ngoài; repository không cài đặt hoặc vận hành CMS đó.

## Kiểm tra source

```powershell
npm run lint
npm run test:plans
npm run build
```

## Cấu trúc chính

```text
app/                    Next.js App Router
components/             Component giao diện
content/                Nội dung trang chính sách
lib/wordpress/          REST client dùng bởi frontend blog
public/                 Static assets
nextjs/Dockerfile       Docker image cho Next.js
nginx/conf.d/app.conf   Reverse proxy chỉ cho frontend
docker-compose.yml      Next.js và Nginx
```

Không commit `.env`, `.env.local`, secret, private key, `.next` hoặc `node_modules`.

## Biến môi trường

```env
NEXT_PUBLIC_SITE_URL=https://app.example.com
NEXT_PUBLIC_ASSET_BASE_URL=https://cdn.example.com
NEXT_PUBLIC_ALLOW_INDEXING=true

WORDPRESS_API_URL=https://cms.example.com/wp-json/wp/v2
WORDPRESS_SITE_URL=https://cms.example.com
WORDPRESS_REVALIDATE_SECRET=replace-with-a-random-secret
```

Ba biến `WORDPRESS_*` ở trên chỉ là cấu hình runtime của Next.js cho blog và webhook xóa cache. Chúng không khởi tạo WordPress, PHP hoặc database trong repository này.

## Best Plans — Special Plans VPS Platinum

Homepage lấy tên, giá theo chu kỳ, thông số, quyền lợi và URL đăng ký từ danh mục [VPS Platinum Special Plans](https://id.thuevpsgiare.vn/store/vps-platinum-special-plans). Máy chủ ưu tiên API WHMCS [`GetProducts`](https://developers.whmcs.com/api-reference/getproducts/) khi có `WHMCS_API_IDENTIFIER`, `WHMCS_API_SECRET` và `WHMCS_PLATINUM_GROUP_ID` là ID của danh mục trong WHMCS. Tài khoản API cần quyền `GetProducts`. Next.js cache dữ liệu và trang chủ trong 900 giây. Lượt truy cập sau thời hạn này kích hoạt cập nhật nền.

Tab **1 năm / 2 năm / 3 năm** hiển thị tổng tiền VND từng chu kỳ. Liên kết đăng ký truyền `billingcycle=annually|biennially|triennially` để portal chọn sẵn chu kỳ. Chu kỳ thiếu giá sẽ hiện thông báo và khóa nút đăng ký.

Khi API thiếu cấu hình hoặc gặp lỗi, máy chủ đọc trang bán hàng công khai và đối chiếu từng chu kỳ tại trang cấu hình của sản phẩm. Nếu trang cấu hình gặp lỗi, giá dự phòng chỉ được dùng khi đúng sản phẩm và khớp giá năm hiện tại. Nếu cả danh mục công khai gặp lỗi, homepage dùng bản chụp 6 gói đã đối chiếu ngày 21/12/2026.

`npm run test:plans` kiểm tra dữ liệu portal mẫu, giá cả 3 chu kỳ, thay đổi giá/thông số/danh sách gói, redirect phiên riêng, thao tác tab bằng chuột/bàn phím, liên kết đặt hàng và các tình huống lỗi.

## Bảng giá VPS Lite

Bảng giá homepage đồng bộ tên gói, thông số, giá VND theo chu kỳ và liên kết đặt hàng của danh mục [VPS Giá Rẻ](https://id.thuevpsgiare.vn/store/vps-gia-re). Để dùng API WHMCS `GetProducts`, đặt biến môi trường phía máy chủ `WHMCS_API_IDENTIFIER`, `WHMCS_API_SECRET` và `WHMCS_VPS_LITE_GROUP_ID` với ID nhóm trong trang quản trị WHMCS. Cấp quyền `GetProducts` cho thông tin xác thực này.

Khi chưa cấu hình API hoặc API gặp lỗi, ứng dụng đọc danh mục và chu kỳ thanh toán từ trang bán hàng công khai. Nếu portal không truy cập được, bảng giá dùng dữ liệu đối chiếu ngày 26/11/2026. Dữ liệu portal được cache 15 phút.

## Triển khai

Có thể chạy trực tiếp bằng Node.js/PM2 hoặc dùng Docker Compose. Xem [DEPLOYMENT.md](./DEPLOYMENT.md) cho quy trình Docker chỉ gồm Next.js và Nginx.
