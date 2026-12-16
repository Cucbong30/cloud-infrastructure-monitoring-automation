# Azure Connectivity Reliability

## Mục đích

Đánh giá độ ổn định kết nối giữa MON01 và AZURE01 sau khi thực hiện Azure NSG Hardening ở tuần 11.

Kiểm tra tình trạng SSH timeout và Node Exporter không ổn định theo góp ý của GVHD.

## Môi trường thực hiện

| Thành phần | Thông tin |
|---|---|
| Management Server | MON01 |
| Target | AZURE01 |
| Cloud Provider | Microsoft Azure |
| Azure Public IP | 20.243.24.91 |
| Management Public IP | 14.191.94.48 |
| Network Security Group | AZURE01-nsg |
| Ngày thực hiện | 15/12/2026 |

## Kiểm tra độ ổn định kết nối

Thực hiện 10 lần kiểm tra TCP từ MON01 đến AZURE01 trên ba cổng dịch vụ:

- TCP 22: SSH Management.
- TCP 80: Nginx HTTP.
- TCP 9100: Node Exporter.

```bash
for i in {1..10}; do
    echo "=== Test $i | $(date +%T) ==="
    for port in 22 80 9100; do
        if nc -z -w 3 20.243.24.91 "$port"; then
            echo "Port $port: PASS"
        else
            echo "Port $port: FAIL"
        fi
    done
    sleep 1
done
```

## Kết quả kiểm thử

| Service | Port | Total | Passed | Failed | Success Rate |
|---|---|---|---|---|---|
| SSH | 22 | 10 | 6 | 4 | 60% |
| Nginx | 80 | 10 | 10 | 0 | 100% |
| Node Exporter | 9100 | 10 | 7 | 3 | 70% |

Kết quả cho thấy kết nối HTTP hoạt động ổn định trong phạm vi kiểm thử, trong khi SSH và Node Exporter vẫn xuất hiện timeout.

Public IP của mạng lab không thay đổi so với thời điểm cấu hình Azure NSG ở tuần 11.

## Kiểm tra trạng thái dịch vụ

Kiểm tra trực tiếp trên AZURE01 để đánh giá tình trạng hoạt động của các dịch vụ.

| Hạng mục | Kết quả |
|---|---|
| SSH Service | active |
| Nginx Service | active |
| Node Exporter Service | active |
| TCP 22 Listener | Listening |
| TCP 80 Listener | Listening |
| TCP 9100 Listener | Listening |
| UFW | inactive |
| iptables INPUT Policy | ACCEPT |
| Local Node Exporter Metrics | HTTP 200 |

Không phát hiện lỗi dịch vụ trong quá trình kiểm tra trực tiếp trên AZURE01.

## Kiểm tra kết nối quản trị

Thực hiện kiểm tra Ansible với thời gian chờ SSH là 15 giây:

```bash
ansible AZURE01 -m ping -e ansible_ssh_timeout=15
```

Kết quả:

```text
AZURE01 | UNREACHABLE!
ssh: connect to host 20.243.24.91 port 22: Connection timed out
```

Kiểm tra bổ sung từ laptop quản trị bằng PowerShell:

```powershell
Test-NetConnection 20.243.24.91 -Port 22
```

Kết quả:

```text
TcpTestSucceeded : False
```

Lỗi SSH timeout được ghi nhận trên cả MON01 và laptop quản trị tại thời điểm kiểm thử.

## Cấu hình bảo mật

Giữ nguyên cấu hình Azure NSG đã triển khai trong tuần 11.

| Service | Port | Allowed Source |
|---|---|---|
| SSH | 22 | 14.191.94.48/32 |
| HTTP | 80 | Any |
| Node Exporter | 9100 | 14.191.94.48/32 |

Không mở rộng phạm vi truy cập SSH hoặc thay đổi cấu hình bảo mật khi chưa xác định được nguyên nhân chính xác của lỗi kết nối.

## Đánh giá kết quả

- Các dịch vụ trên AZURE01 vẫn hoạt động tại thời điểm kiểm tra trực tiếp.
- Kết nối HTTP đạt 100% trong 10 lần kiểm thử.
- SSH và Node Exporter chưa đạt độ ổn định mong muốn.
- Chưa đủ căn cứ xác định nguyên nhân timeout thuộc NSG, đường truyền hoặc thành phần mạng khác.
- Không thực hiện thay đổi cấu hình Infrastructure trong quá trình kiểm tra.

## Minh chứng

- azure-connectivity-verification.png

## Kết luận

Đã hoàn thành việc đánh giá độ ổn định kết nối AZURE01 và xác nhận tình trạng timeout vẫn tồn tại.

Cấu hình Security Hardening của tuần 11 được giữ nguyên.

Vấn đề kết nối SSH và Node Exporter chưa được xác định nguyên nhân chính xác và chưa được xác nhận khắc phục hoàn toàn.

| Nội dung | Trạng thái |
|---|---|
| Connectivity Testing | Completed |
| Service Status Verification | PASS |
| SSH Stability | Not Passed |
| Node Exporter Stability | Not Passed |
| Connectivity Issue | Open |
