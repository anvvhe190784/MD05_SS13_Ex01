# MD05_SS13_Ex01 — Khắc phục lỗi Scrape Metrics (`localhost` & `/actuator/prometheus`)

## 1. Phân tích nguyên nhân lỗi `State: DOWN` (`connection refused`)
Cấu hình cũ:
```yaml
scrape_configs:
  - job_name: 'backend'
    static_configs:
      - targets: ['localhost:8080']
```

1. **Chữ `localhost` trong container Prometheus trỏ đi đâu?**
   - Mỗi Docker container có network namespace riêng. Bên trong container Prometheus, `localhost` (`127.0.0.1`) trỏ về **chính bản thân container Prometheus**, chứ **không** trỏ ra máy chủ thật (Host).
   - Vì trong container Prometheus không có ứng dụng nào lắng nghe ở cổng `8080` (chỉ có Prometheus lắng nghe cổng `9090`), kết quả scrape trả về `State: DOWN` với lỗi `connection refused`.
2. **Cách khắc phục địa chỉ đích:**
   - Đổi `localhost:8080` thành **`host.docker.internal:8080`** (hoặc địa chỉ **IP thật của VPS** trên mạng nội bộ/host).
   - *(Lưu ý trên Linux Docker)*: Cần chạy container Prometheus kèm `--add-host=host.docker.internal:host-gateway` (hoặc `extra_hosts: ["host.docker.internal:host-gateway"]` trong Docker Compose) để tên miền `host.docker.internal` phân giải về gateway IP của Docker host.

## 2. Trả lời câu hỏi bẫy: Endpoint mặc định của Spring Boot & chỉ thị `metrics_path`
- Mặc định Prometheus tự động gọi vào path **`/metrics`**.
- Đối với **Spring Boot** (Actuator + Micrometer), endpoint chuẩn xuất metrics cho Prometheus là **`/actuator/prometheus`** (không phải `/metrics`).
- Do đó, **bắt buộc phải thêm chỉ thị `metrics_path: '/actuator/prometheus'`** vào block `job_name: 'backend'`. Nếu không thêm, Prometheus gọi `/metrics` sẽ nhận lỗi `404 Not Found`.

## 3. File `prometheus.yml` sau khi sửa
Xem chi tiết tại [`prometheus.yml`](./prometheus.yml).

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'backend'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['host.docker.internal:8080']
```

### Lệnh chạy Prometheus trên Docker (Linux/Windows)
```bash
docker run -d --name prometheus \
  -p 9090:9090 \
  --add-host=host.docker.internal:host-gateway \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml:ro \
  prom/prometheus:latest
```

## 4. Kiểm chứng cấu hình
File `prometheus.yml` đã được kiểm tra bằng `promtool check config` (`prom/prometheus:latest`) cho kết quả `SUCCESS`.
