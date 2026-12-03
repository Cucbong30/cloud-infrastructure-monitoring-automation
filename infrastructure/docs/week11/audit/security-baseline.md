# Security Baseline Audit – Week 11

## 1. Mục đích

Đánh giá hiện trạng bảo mật của hệ thống hạ tầng trước khi thực hiện Security Hardening, tập trung vào:

- Các cổng mạng đang lắng nghe.
- Trạng thái Firewall.
- Chính sách IPTables.
- Các dịch vụ đang hoạt động.
- Khả năng kết nối quản trị và giám sát.

**Ngày thực hiện:** 03/12/2026.

## 2. Kết quả kiểm tra

### 2.1. MON01 – Monitoring and Automation Controller

| Hạng mục | Kết quả |
|---|---|
| SSH | TCP 22 |
| Grafana | TCP 3000 |
| Prometheus | TCP 9090 |
| Alertmanager | TCP 9093 |
| Alertmanager Cluster | TCP/UDP 9094 |
| Node Exporter | TCP 9100 |
| UFW | Inactive |
| IPTables | INPUT, FORWARD, OUTPUT ACCEPT |

**Nhận xét:**

- Các dịch vụ Monitoring đang lắng nghe trên tất cả giao diện mạng.
- Chưa có chính sách giới hạn truy cập thông qua UFW.
- Port 9094 cần được rà soát do hệ thống sử dụng Alertmanager đơn lẻ.

**Minh chứng:**

![MON01 Security Baseline](../screenshots/02-mon01-security-baseline.png)

### 2.2. WEB01 – Linux Web Server

| Hạng mục | Kết quả |
|---|---|
| SSH | TCP 22 |
| Nginx | TCP 80 |
| Node Exporter | TCP 9100 |
| UFW | Inactive |
| IPTables INPUT | ACCEPT |
| IPTables FORWARD | DROP |
| IPTables OUTPUT | ACCEPT |

**Nhận xét:**

- Các dịch vụ chính đang hoạt động.
- Chưa giới hạn nguồn truy cập SSH và Node Exporter.
- Cần duy trì kết nối từ MON01 khi thực hiện hardening.

**Minh chứng:**

![WEB01 Security Baseline](../screenshots/03-web01-security-baseline.png)

### 2.3. APP01 – Docker Application Server

| Hạng mục | Kết quả |
|---|---|
| SSH | TCP 22 |
| Docker Application | TCP 8080 |
| Node Exporter | TCP 9100 |
| UFW | Inactive |
| IPTables INPUT | ACCEPT |
| IPTables FORWARD | DROP |
| IPTables OUTPUT | ACCEPT |
| Docker IPTables Rules | Available |

**Nhận xét:**

- Docker đã tạo các IPTables chain phục vụ kết nối container.
- Chưa có chính sách giới hạn nguồn truy cập riêng trong DOCKER-USER.
- Cần xem xét cơ chế Docker Port Publishing khi triển khai Firewall, tránh trường hợp cổng container không được kiểm soát bởi các rule UFW thông thường.

**Minh chứng:**

![APP01 Security Baseline](../screenshots/04-app01-security-baseline.png)

### 2.4. WIN01 – Windows Server

Các hạng mục kiểm tra bao gồm:

- WinRM Listener – TCP 5985.
- Windows Exporter – TCP 9182.
- Windows Defender Firewall.
- Trạng thái dịch vụ WinRM và Windows Exporter.

**Nhận xét:**

Đã xác nhận thực hiện bước kiểm tra. Kết quả chi tiết của Firewall và Listening Ports cần được đối chiếu với minh chứng trước khi thực hiện hardening.

**Minh chứng:**

![WIN01 Security Baseline](../screenshots/05-win01-security-baseline.png)

### 2.5. AZURE01 – Azure Cloud Server

| Hạng mục | Kết quả |
|---|---|
| SSH | TCP 22 |
| Nginx | TCP 80 |
| Node Exporter | TCP 9100 |
| UFW | Inactive |
| IPTables | INPUT, FORWARD, OUTPUT ACCEPT |
| SSH Service | Active |
| Nginx Service | Active |
| Node Exporter Service | Active |

**Nhận xét:**

- Các dịch vụ chính đang hoạt động.
- Chưa áp dụng giới hạn truy cập thông qua Firewall trên hệ điều hành.
- Cần kiểm tra Azure NSG để xác định phạm vi truy cập thực tế từ bên ngoài.

**Minh chứng:**

![AZURE01 Security Baseline](../screenshots/06-azure01-security-baseline.png)

### 2.6. MGMT01 – Management and Tailscale Subnet Router

| Hạng mục | Kết quả |
|---|---|
| SSH | TCP 22 |
| Tailscale | UDP 41641 |
| Tailscale Service | Active |
| IP Forwarding | Enabled |
| UFW | Inactive |
| IPTables INPUT | ACCEPT |
| IPTables FORWARD | ACCEPT |
| IPTables OUTPUT | ACCEPT |
| Tailscale IPTables Rules | Available |

**Nhận xét:**

- Tailscale đang hoạt động và IP Forwarding đã được bật.
- IPTables có các chain `ts-input` và `ts-forward` phục vụ Tailscale.
- Cần bảo toàn chức năng Subnet Routing khi thực hiện hardening.
- Không xóa hoặc thay đổi các rule Tailscale khi chưa đánh giá ảnh hưởng đến kết nối từ Application.

**Minh chứng:**

![MGMT01 Security Baseline](../screenshots/07-mgmt01-security-baseline.png)

## 3. Tổng hợp các vấn đề bảo mật

| ID | Vấn đề phát hiện | Phạm vi | Trạng thái |
|---|---|---|---|
| SB-01 | UFW chưa được kích hoạt | Linux Servers | Open |
| SB-02 | Chưa giới hạn nguồn truy cập các cổng quản trị | Linux Servers | Open |
| SB-03 | Monitoring Services lắng nghe trên tất cả giao diện | MON01 | Open |
| SB-04 | Alertmanager Cluster Port cần rà soát | MON01 | Open |
| SB-05 | Docker Port Publishing cần kiểm soát | APP01 | Open |
| SB-06 | Windows Firewall cần đối chiếu kết quả | WIN01 | Pending Review |
| SB-07 | Azure NSG cần đánh giá | AZURE01 | Pending Audit |
| SB-08 | Cần bảo toàn Tailscale Subnet Routing | MGMT01 | Open |

## 4. Nguyên tắc thực hiện Hardening

- Chỉ cho phép các kết nối cần thiết.
- Xác định nguồn truy cập thực tế trước khi áp dụng Firewall.
- Không làm gián đoạn Monitoring và Automation.
- Không ảnh hưởng kết nối giữa Application và Infrastructure.
- Duy trì khả năng quản trị và khôi phục hệ thống.
- Kiểm thử lại sau mỗi thay đổi cấu hình.

## 5. Kết luận

Đã thực hiện Security Baseline Audit trên 6 máy chủ, trong đó kết quả chi tiết của 5 máy chủ Linux đã được ghi nhận. Minh chứng Security Baseline của WIN01 cần được đối chiếu bổ sung.

Kết quả đánh giá được sử dụng làm cơ sở triển khai Security Hardening và Security Regression Testing trong tuần 11.

Tại thời điểm kiểm tra, chưa thực hiện thay đổi cấu hình bảo mật trên các máy chủ.
