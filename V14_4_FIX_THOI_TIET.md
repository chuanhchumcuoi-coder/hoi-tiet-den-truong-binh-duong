# V14.4 – Khắc phục lỗi tải thời tiết Open-Meteo

- Tăng timeout gọi Open-Meteo phía máy chủ từ 7 lên 20 giây để tránh lỗi giả do phản hồi chậm.
- Tăng timeout chờ API ở trình duyệt từ 12 lên 50 giây, đồng bộ với quy trình thử batch rồi gọi riêng từng tọa độ ở backend.
- Đổi cache version Service Worker để trình duyệt tự loại bỏ app shell cũ và tải giao diện mới.
- Giữ nguyên nguồn dữ liệu Open-Meteo; không tạo dữ liệu thời tiết giả và không đổi sang nhà cung cấp khác.

Sau khi cập nhật mã nguồn lên GitHub và Deploy trên Render, tải lại trang bằng Ctrl + F5. Nếu Open-Meteo hoặc mạng của Render bị gián đoạn hoàn toàn, ứng dụng vẫn sẽ báo lỗi hoặc dùng dữ liệu Open-Meteo gần nhất có đánh dấu cũ; không thể bảo đảm API bên ngoài luôn hoạt động.
