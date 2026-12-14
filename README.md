# AI House Design & Remodel

Site tiếng Anh của MediaZcloud. Dùng trực tiếp thư mục gốc, không cài thư viện hay chạy build.

## Triển khai

- Cloudflare Pages → Workers & Pages → Create → Pages → Connect to Git → chọn repo. Chọn framework None, bỏ trống build command, output directory `/`. Thêm tên miền tại Custom domains.
- Vercel → Add New → Project → import repo. Chọn framework Other, tắt build command, output directory `.`. Thêm tên miền tại Settings → Domains.

## Kiểm tra khi gắn tên miền

Dùng đúng tên miền khai báo ở website nhà phát triển trên Google Play.

- Mở `https://<tên miền>/app-ads.txt` và đối chiếu đủ năm dòng, giữ cả dòng trùng.
- Khai báo Privacy Policy URL là `https://<tên miền>/policies.html`.
- Khai báo Data deletion URL là `https://<tên miền>/policies.html#delete-data`. Kiểm tra liên kết mở thẳng mục 9.
- Mở trang chủ trên điện thoại, thử nút Google Play, thư viện ảnh, FAQ, email và các liên kết cuối trang. Kiểm tra trang 404 bằng một đường dẫn không tồn tại.

## Cập nhật

`site.json` lưu metadata và danh sách ảnh để đối chiếu. Khi đổi thông tin, cập nhật cả HTML tương ứng, bao gồm dữ liệu có cấu trúc trong `index.html`. Tất cả các trang dùng chung `assets/style.css`.
