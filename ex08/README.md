# CSE122 - Exercise 08

Trang tin tức tĩnh (news portal) xây dựng bằng HTML và CSS thuần, không dùng thư viện ngoài.

## Nội dung

- `index.html` - trang chủ: thanh điều hướng, banner, các khối tin tức (ẩm thực, nhạc dân ca, sức khỏe, cơm trưa, nhạc thiếu nhi, không khói thuốc, trà ướp cau).
- `css/style.css` - toàn bộ định dạng: bố cục, màu sắc, kiểu chữ, hiệu ứng hover.
- `images/` - ảnh minh họa dùng cho từng bài viết.

## Cách chạy

Mở trực tiếp `index.html` bằng trình duyệt, hoặc chạy một web server cục bộ tại thư mục dự án:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\serve.ps1
```

Sau đó mở `http://localhost:8080/ex08/` trong trình duyệt.

## Ghi chú

- Đường dẫn ảnh dùng thư mục tương đối `images/...`, đúng với vị trí của `index.html`.
- Bố cục dùng Flexbox cho hàng tin nổi bật và danh sách tin bên dưới.
