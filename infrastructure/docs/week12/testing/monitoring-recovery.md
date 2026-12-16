# Monitoring Recovery Testing

## Mục tiêu

Đánh giá khả năng phục hồi của các thành phần Monitoring trên MON01 khi dịch vụ gặp sự cố hoặc bị gián đoạn.

Kiểm thử tập trung vào Alertmanager Automatic Recovery và Prometheus Service Recovery, đảm bảo hệ thống có thể tiếp tục hoạt động sau khi dịch vụ được khôi phục.

## Môi trường thực hiện

| Thành phần | Thông tin |
|---|---|
| Monitoring Server | MON01 |
| Operating System | Ubuntu 24.04 LTS |
| Service Manager | systemd |
| Prometheus Port | 9090 |
| Alertmanager Port | 9093 |
| Ngày kiểm thử | 15–16/12/2026 |

## Service Recovery Policy

Kiểm tra chính sách tự khởi động lại của Prometheus và Alertmanager:

```bash
systemctl show prometheus alertmanager \
-p Id -p Restart -p RestartUSec
```

Kết quả:

| Service | Restart Policy | Restart Delay |
|---|---|---|
| Prometheus | on-failure | 5s |
| Alertmanager | on-failure | 5s |

Cả hai dịch vụ đã được cấu hình tự khởi động lại khi process gặp lỗi.

Không cần thay đổi cấu hình systemd hiện tại.

## Alertmanager Automatic Recovery

### Kịch bản kiểm thử

Mô phỏng tình huống Alertmanager process bị dừng bất thường để kiểm tra khả năng tự phục hồi thông qua systemd.

```bash
sudo systemctl kill --signal=SIGKILL --kill-who=main alertmanager

sleep 8

systemctl show alertmanager -p ActiveState -p SubState -p NRestarts

curl -s http://localhost:9093/-/ready
```

### Kết quả thực tế

Thời gian kiểm thử: 15/12/2026, 21:37.

```text
NRestarts=1
ActiveState=active
SubState=running
OK
```

| Nội dung | Expected Result | Actual Result | Status |
|---|---|---|---|
| Automatic Restart | Tự khởi động lại | NRestarts=1 | PASS |
| Service State | active | active | PASS |
| Process State | running | running | PASS |
| Readiness Check | OK | OK | PASS |

Alertmanager tự khởi động lại và sẵn sàng hoạt động tại thời điểm kiểm tra sau 8 giây.

Không cần thực hiện restart thủ công hoặc thay đổi cấu hình dịch vụ.

Kết quả: **PASS**.

## Prometheus Service Recovery

### Kịch bản kiểm thử

Phối hợp với Application mô phỏng tình huống Prometheus không khả dụng bằng cách dừng dịch vụ có kiểm soát.

```bash
sudo systemctl stop prometheus
```

Trong thời gian gián đoạn, Application vẫn có thể truy cập và nhận biết Monitoring Backend không khả dụng.

Sau khi hoàn thành kiểm tra trạng thái Application, khôi phục Prometheus:

```bash
sudo systemctl start prometheus

curl -s http://localhost:9090/-/ready
```

### Kết quả thực tế

Thời gian kiểm thử: 16/12/2026.

| Nội dung | Kết quả | Status |
|---|---|---|
| Monitoring Backend Failure Detection | Application nhận biết Prometheus DOWN | PASS |
| Application Availability | Portal vẫn truy cập được | PASS |
| Existing Data | Dữ liệu Incident và Job vẫn được giữ lại | PASS |
| Prometheus Service Recovery | Dịch vụ được khôi phục | PASS |
| Application Reconnection | Tiếp tục nhận dữ liệu Monitoring | PASS |

Kết quả xác nhận hệ thống có thể phục hồi sau khi Prometheus bị gián đoạn mà không cần khởi động lại Application.

Kịch bản này sử dụng thao tác stop/start có kiểm soát, không phải kiểm thử Prometheus Automatic Restart sau process crash.

Kết quả Service Recovery: **PASS**.

## Tổng hợp kết quả

| Service | Recovery Scenario | Result |
|---|---|---|
| Alertmanager | Automatic Recovery after Process Crash | PASS |
| Prometheus | Controlled Service Stop and Start | PASS |
| Prometheus | Automatic Recovery after Process Crash | Not Tested |
| Application | Monitoring Dependency Reconnection | PASS |

## Minh chứng

Alertmanager Automatic Recovery:

- alertmanager-automatic-recovery.png

Minh chứng Prometheus Service Recovery và Application Reconnection được lưu phía Application trong quá trình kiểm thử tích hợp.

## Kết luận

Alertmanager có khả năng tự phục hồi sau khi process bị dừng bất thường dựa trên chính sách Restart của systemd.

Prometheus có thể được khôi phục sau khi dịch vụ bị gián đoạn, đồng thời Application tiếp tục nhận dữ liệu Monitoring mà không cần khởi động lại.

Không thay đổi cấu hình Monitoring hoặc các Production Playbook trong quá trình kiểm thử.

Các kịch bản phục hồi đã thực hiện đều đạt yêu cầu.
