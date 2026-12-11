# Khắc phục Open-Meteo HTTP 429 và tăng khả năng sẵn sàng thời tiết

## Cơ chế mới
- Open-Meteo là nguồn chính.
- Khi Open-Meteo trả HTTP 429, hết quota, timeout hoặc lỗi dữ liệu/kết nối, ứng dụng tự chuyển sang MET Norway Locationforecast (API độc lập, không dùng quota Open-Meteo).
- Nếu nguồn dự phòng cũng lỗi, ứng dụng đọc cache thời tiết tốt gần nhất từ `data/weather_cache.json` và đánh dấu dữ liệu cũ kèm tuổi dữ liệu.
- Nếu đây là lần đầu chạy, chưa có cache và cả hai nhà cung cấp đều không truy cập được, ứng dụng hiển thị lỗi rõ ràng; tuyệt đối không bịa nhiệt độ/dự báo.
- Cache tồn tại qua lần khởi động lại server. Dữ liệu cache tối đa 24 giờ.

## Lưu ý triển khai
- Máy chủ cần có Internet outbound HTTPS tới `api.open-meteo.com` và `api.met.no`.
- MET Norway yêu cầu User-Agent nhận diện ứng dụng. Với triển khai công khai, nên thay User-Agent trong `app.py` bằng tên ứng dụng và địa chỉ email/website liên hệ thật của đơn vị vận hành theo chính sách của MET Norway.
- Không nhà cung cấp miễn phí nào bảo đảm hoạt động 100% mọi thời điểm. Thiết kế hai nhà cung cấp + cache giúp tăng đáng kể khả năng xem được thời tiết nhưng không thể bảo đảm khi mạng/máy chủ hoặc cả hai nhà cung cấp cùng gián đoạn.
- Chu kỳ kiểm tra giao diện 5 phút không có nghĩa mô hình thời tiết được cập nhật mỗi 5 phút.
