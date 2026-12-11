# Sửa hiển thị nhiệt độ cảm nhận

- Open-Meteo tiếp tục dùng `apparent_temperature` do nhà cung cấp trả về.
- Khi chuyển sang MET Norway, ứng dụng ước tính apparent temperature từ nhiệt độ không khí, độ ẩm tương đối và tốc độ gió theo công thức apparent temperature.
- Nếu thiếu một trong các đầu vào cần thiết, giá trị để trống thay vì tự tạo số liệu.
- Áp dụng cho dữ liệu hiện tại và các mốc dự báo giờ.

Lưu ý: Giá trị từ MET Norway là ước tính theo công thức, không phải trường apparent temperature do MET Norway cung cấp trực tiếp.
