# Project Naufal

Bộ sưu tập các trang web mini tương tác, được xây dựng bằng HTML, CSS và JavaScript. Mỗi trang là một file HTML độc lập; `index.html` là trang giới thiệu và liên kết đến các project.

## Các project

| File | Mô tả |
| --- | --- |
| `index.html` | Trang chủ, liệt kê và liên kết đến các project. |
| `animasi.html` | Trang danh thiếp cá nhân có hiệu ứng động. |
| `bunga.html` | Hiệu ứng bó hoa vũ trụ và pháo hoa, kèm thông điệp. |
| `love.html` | Trang hiệu ứng/chủ đề tình yêu. |
| `tatasurya.html` | Mô phỏng hệ Mặt Trời 3D bằng Three.js. |
| `tngn.html` | Điều khiển hiệu ứng hạt bằng nhận diện cử chỉ bàn tay. |
| `naruto.html` | Hiệu ứng Rasengan/Chakra theo dõi bàn tay, dùng Three.js và MediaPipe Hands. |
| `camera.html` | Hiệu ứng làm mờ hình ảnh từ camera bằng nhận diện bàn tay. |

## Chạy dự án

Không cần cài đặt hoặc build. Vì `camera.html`, `naruto.html` và `tngn.html` sử dụng camera, hãy mở dự án qua máy chủ web cục bộ thay vì mở trực tiếp bằng `file://`:

```bash
py -m http.server 8000 --bind 127.0.0.1
```

Sau đó truy cập [http://localhost:8000](http://localhost:8000) và chọn project từ trang chủ. Có thể mở trực tiếp từng file HTML khác trong trình duyệt.

Các trang dùng Three.js và MediaPipe tải thư viện từ CDN, do đó cần kết nối Internet. Khi được hỏi, hãy cấp quyền truy cập camera; camera thường chỉ hoạt động trên `localhost` hoặc trang HTTPS. Trình duyệt hiện đại được khuyến nghị.

## Công nghệ

- HTML, CSS và JavaScript thuần.
- Three.js cho đồ họa 3D trong `tatasurya.html`, `naruto.html` và `tngn.html`.
- MediaPipe Hands và Camera Utils cho nhận diện bàn tay/camera trong `camera.html`, `naruto.html` và `tngn.html`.

Các thư viện JavaScript được nạp trực tiếp từ CDN trong từng trang; dự án hiện không có quy trình build hay backend.
