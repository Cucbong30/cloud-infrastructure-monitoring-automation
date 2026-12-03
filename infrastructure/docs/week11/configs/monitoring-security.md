# Monitoring Security – Week 11

## 1. Mục đích

Rà soát cấu hình bảo mật của các dịch vụ Monitoring trên MON01, kiểm tra quyền chạy dịch vụ và loại bỏ các cổng mạng không sử dụng.

Ngày thực hiện: 03/12/2026.

## 2. Kiểm tra Service Account

Kiểm tra User và Group của các dịch vụ bằng lệnh:

```bash
for svc in prometheus alertmanager grafana-server node_exporter; do
    systemctl show "$svc" -p Id -p User -p Group
done
```

### Kết quả

| Service | User | Group | Kết quả |
|---|---|---|---|
| Prometheus | prometheus | prometheus | PASS |
| Alertmanager | alertmanager | alertmanager | PASS |
| Grafana | grafana | grafana | PASS |
| Node Exporter | node_exporter | node_exporter | PASS |

Cả bốn dịch vụ đều được cấu hình sử dụng tài khoản riêng, không chạy bằng quyền root. Giữ nguyên cấu hình hiện tại.

## 3. Alertmanager Cluster Hardening

### 3.1. Hiện trạng

Alertmanager đang sử dụng hai cổng:

| Port | Protocol | Chức năng |
|---|---|---|
| 9093 | TCP | Web Interface và API |
| 9094 | TCP/UDP | Cluster Communication |

Kết quả kiểm tra Cluster:

- Cluster Status: ready.
- Số lượng thành viên: 1.
- Cluster Address: 192.168.10.10:9094.

Hệ thống chỉ sử dụng một Alertmanager Instance, không triển khai High Availability nên không cần sử dụng Cluster Communication.

### 3.2. Thay đổi cấu hình

Backup file cấu hình trước khi chỉnh sửa:

```bash
sudo cp /etc/systemd/system/alertmanager.service \
/etc/systemd/system/alertmanager.service.bak
```

File cấu hình:

`/etc/systemd/system/alertmanager.service`

Bổ sung tham số `--cluster.listen-address=""` vào ExecStart.

```ini
ExecStart=/usr/local/bin/alertmanager \
  --config.file=/etc/alertmanager/alertmanager.yml \
  --storage.path=/var/lib/alertmanager \
  --web.listen-address=0.0.0.0:9093 \
  --cluster.listen-address=""
```

Áp dụng cấu hình:

```bash
sudo systemctl daemon-reload
sudo systemctl restart alertmanager
```

### 3.3. Kết quả kiểm tra

| Hạng mục | Trước | Sau |
|---|---|---|
| Alertmanager Service | Active | Active |
| TCP 9093 | Listening | Listening |
| TCP 9094 | Listening | Not Listening |
| UDP 9094 | Listening | Not Listening |
| Readiness Check | — | OK |

Alertmanager hoạt động bình thường sau khi vô hiệu hóa clustering. Giữ nguyên port 9093, Alert Rules, Receiver và API đang sử dụng.

## 4. Monitoring Verification

### 4.1. Prometheus Targets

Kiểm tra trạng thái các Target thông qua Prometheus API.

| Target | Endpoint | Trạng thái |
|---|---|---|
| MON01 | 192.168.10.10:9100 | UP |
| WEB01 | 192.168.10.11:9100 | UP |
| APP01 | 192.168.10.12:9100 | UP |
| WIN01 | 192.168.10.13:9182 | UP |
| AZURE01 | 20.243.24.91:9100 | UP |
| Prometheus | localhost:9090 | UP |

Kết quả: 6/6 Target UP.

### 4.2. Monitoring API

| Service | Endpoint | Kết quả |
|---|---|---|
| Prometheus | localhost:9090/-/ready | HTTP 200 |
| Alertmanager | localhost:9093/api/v2/status | HTTP 200 |
| Grafana | localhost:3000/api/health | HTTP 200 |

Kết quả: 3/3 kiểm tra thành công.

## 5. Tổng hợp kết quả

| Nội dung | Kết quả |
|---|---|
| Service Account | 4/4 PASS |
| Alertmanager Cluster Hardening | PASS |
| Prometheus Targets | 6/6 UP |
| Monitoring API | 3/3 HTTP 200 |

## 6. Kết luận

Các dịch vụ Monitoring đã sử dụng tài khoản riêng nên không cần thay đổi quyền chạy dịch vụ.

Đã vô hiệu hóa Alertmanager Clustering và loại bỏ port 9094 không sử dụng. Các Target và Monitoring API vẫn hoạt động sau khi thay đổi.

Kết nối từ Application đến Monitoring API sẽ được kiểm tra bổ sung trong Security Regression Testing.
