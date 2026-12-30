# Bài 3. Đo tài nguyên máy chủ Linux

Chạy trong thư mục ex03 trên Linux với Docker Compose.

```bash
docker compose up -d
docker compose exec prometheus promtool check config /etc/prometheus/prometheus.yml
curl -fsS localhost:9090/api/v1/targets
```

Sau vài giây, mở [Targets](http://127.0.0.1:9090/targets) và kiểm tra `up{job="node"} == 1`. Khi thử xong chạy `docker compose down`.

| Nguồn trên máy chủ | Điểm gắn chỉ đọc | Dữ liệu |
|---|---|---|
| `/proc` | `/host/proc` | Thời gian CPU và RAM khả dụng |
| `/sys` | `/host/sys` | Thiết bị và thông tin phần cứng |
| `/` | `/host/root` | Dung lượng các hệ thống tệp |

Các cờ `--path.*` trỏ exporter đến đúng điểm gắn. `pid: host` cho phép nhìn thấy tiến trình máy chủ. `rslave` nhận các mount mới theo một chiều từ host. Nếu mount gốc là private như trong lab, cần cấu hình propagation phù hợp hoặc bỏ `rslave` khi chỉ cần các mount hiện có. Trong Docker-in-Docker, host ở đây là môi trường lab. Mạng bridge vẫn có namespace riêng nên không suy diễn lưu lượng toàn máy từ card mạng container.

Prometheus dùng DNS nội bộ `node-exporter:9100/metrics`. Cổng mặc định 9100 không được publish. Nếu công khai không xác thực, người ngoài có thể đọc dung lượng, thông tin hệ điều hành và mức tải. Chỉ giao diện Prometheus được bind vào loopback.

## Truy vấn

- `100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)` cho biết phần trăm RAM đang dùng.
- `100 * (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})` đo phần trăm dung lượng không còn khả dụng ở phân vùng gốc nếu exporter thu được mount này.

Kết quả chạy trong lab Ubuntu 24.04 với Docker-in-Docker nằm ở [run-output.txt](run-output.txt).

![Kết quả kiểm thử](node.png)
