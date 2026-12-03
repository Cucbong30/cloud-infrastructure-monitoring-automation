# Security Baseline Audit – Week 11

## 1. Mục đích

Đánh giá hiện trạng bảo mật của hệ thống hạ tầng trước khi thực hiện Security Hardening.

Nội dung kiểm tra:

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
| IPTables INPUT | ACCEPT |
| IPTables FORWARD | ACCEPT |
| IPTables OUTPUT | ACCEPT |

**Nhận xét:**

- Các dịch vụ Monitoring đang lắng nghe trên tất cả giao diện mạng.
- Chưa có chính sách giới hạn truy cập thông qua UFW.
- Port 9094 cần được rà soát do hệ thống sử dụng Alertmanager đơn lẻ.
- Cần duy trì kết nối từ Application đến các dịch vụ Monitoring và Automation khi thực hiện hardening.

**Minh chứng:**

![MON01 Security Baseline](../screenshots/02-security-baseline/02-mon01-security-baseline.png)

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
- Chưa có rule giới hạn nguồn truy cập SSH và Node Exporter trong cấu hình Firewall đã kiểm tra.
- Cần duy trì kết nối SSH, Monitoring và Service Verification từ MON01 khi thực hiện hardening.

**Minh chứng:**

![WEB01 Security Baseline](../screenshots/02-security-baseline/03-web01-security-baseline.png)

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
- Chưa có rule giới hạn nguồn truy cập riêng trong chain `DOCKER-USER`.
- Docker Port Publishing có thể không chịu sự kiểm soát của các rule UFW thông thường.
- Cần kiểm tra cả Firewall và Docker IPTables khi giới hạn truy cập port 8080.

**Minh chứng:**

![APP01 Security Baseline](../screenshots/02-security-baseline/04-app01-security-baseline.png)

### 2.4. WIN01 – Windows Server

Các hạng mục kiểm tra bao gồm:

- WinRM Listener – TCP 5985.
- Windows Exporter – TCP 9182.
- Windows Defender Firewall.
- Trạng thái dịch vụ WinRM và Windows Exporter.

**Nhận xét:**

- WinRM sử dụng HTTP trên port 5985.
- Cần rà soát các Firewall Rule liên quan đến WinRM và Windows Exporter.
- Kết quả chi tiết của Firewall và Listening Ports cần được đối chiếu với hình ảnh minh chứng trước khi thực hiện hardening.
- Các cấu hình xác thực và mã hóa WinRM được trình bày riêng trong Credential Security Audit.

**Minh chứng:**

![WIN01 Security Baseline](../screenshots/02-security-baseline/05-win01-security-baseline.png)

### 2.5. AZURE01 – Azure Cloud Server

| Hạng mục | Kết quả |
|---|---|
| SSH | TCP 22 |
| Nginx | TCP 80 |
| Node Exporter | TCP 9100 |
| UFW | Inactive |
| IPTables INPUT | ACCEPT |
| IPTables FORWARD | ACCEPT |
| IPTables OUTPUT | ACCEPT |
| SSH Service | Active |
| Nginx Service | Active |
| Node Exporter Service | Active |

**Nhận xét:**

- SSH, Nginx và Node Exporter đang hoạt động.
- Chưa có rule giới hạn truy cập trong cấu hình Firewall trên hệ điều hành đã kiểm tra.
- Cần kiểm tra Azure NSG để xác định phạm vi truy cập thực tế từ bên ngoài.
- Việc các cổng đang lắng nghe trên máy chủ không đồng nghĩa với việc tất cả các cổng đều có thể truy cập từ Internet.

**Minh chứng:**

![AZURE01 Security Baseline](../screenshots/02-security-baseline/06-azure01-security-baseline.png)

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
- Cần duy trì chức năng Subnet Routing khi thực hiện hardening.
- Không xóa hoặc thay đổi các rule Tailscale khi chưa xác định ảnh hưởng đến kết nối từ Application.
- Cần kiểm tra nguồn truy cập thực tế từ Application trước khi áp dụng các rule giới hạn kết nối.

**Minh chứng:**

![MGMT01 Security Baseline](../screenshots/02-security-baseline/07-mgmt01-security-baseline.png)

## 3. Tổng hợp các vấn đề bảo mật

| ID | Vấn đề phát hiện | Phạm vi | Trạng thái |
|---|---|---|---|
| SB-01 | UFW chưa được kích hoạt | Linux Servers | Open |
| SB-02 | Chưa có rule giới hạn nguồn truy cập các cổng quản trị tại Host Firewall | Linux Servers | Open |
| SB-03 | Monitoring Services lắng nghe trên tất cả giao diện mạng | MON01 | Open |
| SB-04 | Alertmanager Cluster Port cần rà soát | MON01 | Open |
| SB-05 | Docker Port Publishing cần kiểm soát | APP01 | Open |
| SB-06 | Windows Firewall cần đối chiếu kết quả | WIN01 | Pending Review |
| SB-07 | Azure NSG cần đánh giá | AZURE01 | Pending Audit |
| SB-08 | Cần duy trì Tailscale Subnet Routing khi hardening | MGMT01 | Open |

## 4. Nguyên tắc thực hiện Hardening

- Chỉ cho phép các kết nối cần thiết.
- Xác định nguồn truy cập thực tế trước khi áp dụng Firewall.
- Không làm gián đoạn hoạt động Monitoring và Automation.
- Duy trì kết nối giữa Application và Infrastructure.
- Không thay đổi các rule Docker và Tailscale khi chưa xác định ảnh hưởng.
- Duy trì khả năng quản trị và khôi phục hệ thống.
- Kiểm thử lại sau mỗi thay đổi cấu hình.

## 5. Kết luận

Đã thực hiện Security Baseline Audit trên 6 máy chủ. Kết quả chi tiết của 5 máy chủ Linux đã được ghi nhận. Kết quả Listening Ports và Windows Firewall trên WIN01 cần được đối chiếu bổ sung với minh chứng.

Các vấn đề cần xử lý tập trung vào kiểm soát truy cập mạng, Firewall, phạm vi truy cập các dịch vụ Monitoring, Docker Port Publishing và Azure NSG.

Kết quả kiểm tra được sử dụng làm cơ sở triển khai Security Hardening và so sánh cấu hình trước và sau khi thay đổi.

Tại thời điểm kiểm tra, chưa thực hiện thay đổi cấu hình bảo mật trên các máy chủ.
