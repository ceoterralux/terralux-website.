# TERRALUX Website

Website tĩnh đa trang cho TERRALUX INTERIOR DESIGN AND CONSTRUCTION, có thể triển khai miễn phí bằng GitHub Pages.

## Cấu trúc
- `index.html`: Trang chủ
- `services.html`: Dịch vụ
- `about.html`: Giới thiệu
- `reviews.html`: Khách hàng đánh giá
- `faq.html`: Câu hỏi thường gặp
- `contact.html`: Liên hệ + Google Maps
- `quote.html`: Yêu cầu báo giá
- `assets/style.css`: Giao diện responsive
- `assets/main.js`: Menu mobile, FAQ, kiểm tra form cơ bản

## Trước khi xuất bản
1. **Logo:** Hiện tại dùng wordmark chữ TL làm logo tạm. Thay bằng logo gốc TerraLux trong phần `.brand` của từng trang khi có file logo chính thức.
2. **Biểu mẫu:** Trong `contact.html` và `quote.html`, thay `YOUR_EMAIL` trong URL `https://formsubmit.co/YOUR_EMAIL` bằng email nhận yêu cầu, ví dụ `support.terralux@gmail.com`. Lần gửi đầu tiên, FormSubmit sẽ yêu cầu xác nhận email nhận thư. Có thể cần kiểm tra thư rác.
3. **Hình ảnh:** Ảnh hiện dùng từ Unsplash để minh họa phong cách. Hãy thay bằng ảnh công trình và đội ngũ thực tế mà TerraLux có quyền sử dụng trước khi chạy quảng cáo.
4. **Đánh giá:** Trang đánh giá đang là khung nội dung chờ phản hồi xác thực. Chỉ đăng đánh giá khách hàng thật đã được đồng ý công khai.
5. **Địa chỉ:** Website chỉ hiển thị khu vực TP. Hồ Chí Minh, chưa gắn địa chỉ văn phòng cụ thể vì chưa có địa chỉ xác nhận.

## Đưa website lên GitHub Pages
1. Đăng nhập GitHub và tạo repository mới, ví dụ `terralux-website`.
2. Giải nén ZIP này, tải toàn bộ **nội dung bên trong thư mục** lên repository (các file HTML phải nằm ở thư mục gốc).
3. Mở **Settings → Pages**.
4. Ở **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn branch `main`, folder `/ (root)`, nhấn **Save**.
6. Chờ GitHub Pages triển khai; URL thường có dạng `https://TEN-GITHUB.github.io/terralux-website/`.

## Thông tin thương hiệu đang sử dụng
- Tên: CÔNG TY TNHH THIẾT KẾ VÀ XÂY DỰNG NỘI THẤT TERRALUX
- Hotline: 0903.39.1800
- Email: support.terralux@gmail.com
- Zalo OA: 0902.39.1296
- Website: https://terralux.vn/
- Facebook: https://www.facebook.com/profile.php?id=61588894393599

## Lưu ý
Đây là website tĩnh. GitHub Pages không tự lưu dữ liệu biểu mẫu vào cơ sở dữ liệu; biểu mẫu được chuyển qua dịch vụ FormSubmit sau khi cấu hình email xác nhận. Nếu cần CRM, quản lý lead, upload file bản vẽ hoặc dashboard, nên tích hợp backend/dịch vụ form chuyên dụng.
