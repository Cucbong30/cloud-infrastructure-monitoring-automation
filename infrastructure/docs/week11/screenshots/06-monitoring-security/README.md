# Monitoring Security

Hình ảnh kiểm tra tài khoản chạy dịch vụ Monitoring, cấu hình Alertmanager và kết quả kiểm tra sau khi vô hiệu hóa clustering trên MON01.

## Danh sách hình ảnh

| Hình ảnh | Nội dung |
|---|---|
| `21-monitoring-service-accounts.png` | Kiểm tra User và Group của Prometheus, Alertmanager, Grafana và Node Exporter |
| `22-alertmanager-cluster-hardening.png` | Vô hiệu hóa clustering, loại bỏ port 9094 và kiểm tra trạng thái Alertmanager |
| `23-monitoring-security-verification.png` | Kiểm tra Prometheus Targets và Monitoring API sau khi thay đổi cấu hình |

## Kết quả

- Service Account: 4/4 PASS.
- Alertmanager: Active, không còn lắng nghe trên port 9094.
- Prometheus Targets: 6/6 UP.
- Monitoring API: 3/3 HTTP 200.

Ngày thực hiện: 03/12/2026.
