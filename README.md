# Session 15 - Bài tập 3: Xử lý cảnh báo giả (False Alarm)

Dự án tối ưu hóa **Prometheus Alerting Rules (`alert_rules.yml`)** nhằm loại bỏ tình trạng spam email cảnh báo giả khi hệ thống vẫn hoạt động bình thường.

---

## 🛠️ File `prometheus/alert_rules.yml` đã sửa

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

- **Tăng ngưỡng:** Từ `> 20` lên **`> 85`** (85% CPU).
- **Tăng thời gian theo dõi `for`:** Từ `10s` lên **`5m`** (300 giây) để lọc bỏ các CPU spike tạm thời.

---

## ✅ Kiểm tra cú pháp bằng `promtool` & Reload

```bash
# 1. Kiểm tra cú pháp file rule:
docker run --rm --entrypoint /bin/promtool \
  -v $(pwd)/prometheus/alert_rules.yml:/etc/prometheus/alert_rules.yml \
  prom/prometheus:v2.48.0 check rules /etc/prometheus/alert_rules.yml

# 2. Reload Prometheus:
curl -X POST http://localhost:9090/-/reload
```

---

## 🖼️ Minh chứng hoàn thành (Proofs)

Các ảnh chụp màn hình minh chứng nằm trong `homework/session_15/exercise_03/`:
1. `alert_rules_false_alarm_before_proof.png`: Cấu hình cũ (`> 20`, `for: 10s`) gây spam cảnh báo `FIRING`.
2. `alert_rules_fixed_and_promtool_check_proof.png`: Sửa rule (`> 85`, `for: 5m`) và kiểm tra `promtool check rules` trả về `SUCCESS: 1 rules found`.
3. `prometheus_rules_reloaded_no_spam_proof.png`: Reload Prometheus thành công và xác nhận rule `duration: 300` (`5m`), `state: inactive`.
