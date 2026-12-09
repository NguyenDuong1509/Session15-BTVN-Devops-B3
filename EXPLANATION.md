# BÁO CÁO PHÂN TÍCH: XỬ LÝ CẢNH BÁO GIẢ (FALSE ALARM) TRONG PROMETHEUS

## 1. Phân tích nguyên nhân gây "Bão cảnh báo giả" (Alert Fatigue)

Cấu hình ban đầu trong `alert_rules.yml`:
```yaml
expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100) > 20
for: 10s
```
1. **Ngưỡng quá thấp (`> 20%`):** Một máy chủ bình thường khi chạy cronjob, backup, hoặc có lượng người dùng trung bình rất dễ chạm mức 25%–40% CPU. Đây là trạng thái hoạt động khỏe mạnh, không phải sự cố.
2. **Thời gian đánh giá `for: 10s` quá ngắn:** Nếu có một tác vụ ngắn hạn (CPU spike) như khởi động worker hoặc nén file kéo dài 15 giây, Prometheus lập tức chuyển cảnh báo từ `Pending` sang `Firing` và gửi email spam tới đội DevOps.

---

## 2. File `alert_rules.yml` đã sửa chuẩn Production

```yaml
groups:
  - name: CPU_Alerts
    rules:
      - alert: HighCPUUsage
        expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage detected on {{ $labels.instance }}"
          description: "CPU usage on {{ $labels.instance }} has been above 85% for more than 5 minutes (current value: {{ printf \"%.2f\" $value }}%)."
```

### Giải thích cơ chế 3 trạng thái Alert của Prometheus:
1. **`Inactive` (Bình thường):** CPU ≤ 85%. Không có cảnh báo.
2. **`Pending` (Đang theo dõi):** Khi CPU vượt > 85%, Prometheus đánh dấu `Pending` và bắt đầu đếm ngược thời gian **`for: 5m`**. Nếu trong vòng 5 phút đó CPU giảm xuống dưới 85% (spike tạm thời), cảnh báo tự quay về `Inactive` và **KHÔNG gửi email rác**.
3. **`Firing` (Kích hoạt cảnh báo):** Chỉ khi CPU duy trì liên tục > 85% suốt **5 phút (`300s`)**, Prometheus mới gửi cảnh báo thật sự tới Alertmanager / Email / Slack.

---

## 3. Kiểm tra cú pháp bằng `promtool`

Trước khi reload Prometheus, luôn dùng `promtool check rules` để tránh lỗi cú pháp làm sập hoặc từ chối nạp file rule:
```bash
docker run --rm --entrypoint /bin/promtool \
  -v $(pwd)/prometheus/alert_rules.yml:/etc/prometheus/alert_rules.yml \
  prom/prometheus:v2.48.0 \
  check rules /etc/prometheus/alert_rules.yml
```
Kết quả trả về:
```text
Checking /etc/prometheus/alert_rules.yml
  SUCCESS: 1 rules found
```
Sau đó gọi `curl -X POST http://localhost:9090/-/reload` để áp dụng ngay lập tức.
