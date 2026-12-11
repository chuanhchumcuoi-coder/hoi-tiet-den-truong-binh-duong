# Sửa lỗi Open-Meteo HTTP 429

- Nhận diện HTTP 429 và nội dung `Daily API request limit exceeded` riêng với lỗi quá tải tạm thời.
- Khi hết quota ngày, khóa request Open-Meteo đến 00:05 (giờ Việt Nam) ngày kế tiếp.
- Không retry batch theo từng tọa độ khi đã xác định hết quota, tránh tiếp tục tiêu hao request.
- Với lỗi batch thông thường, vẫn giữ cơ chế thử từng tọa độ độc lập.
- Tăng thời gian giữ dữ liệu Open-Meteo gần nhất lên tối đa 24 giờ; dữ liệu cũ luôn có `stale` và thời gian cũ để giao diện phân biệt.
- Không tạo dữ liệu thời tiết giả và không đổi nhà cung cấp dữ liệu.

Lưu ý: trạng thái khóa quota và cache hiện nằm trong bộ nhớ tiến trình. Nếu khởi động lại server, trạng thái khóa sẽ được làm mới; tuy nhiên request tiếp theo vẫn nhận 429 thì khóa lại đến ngày kế tiếp. Cache gần nhất cũng mất khi tiến trình khởi động lại.
