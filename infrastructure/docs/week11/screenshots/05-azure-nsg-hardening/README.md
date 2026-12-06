# Week 11 – Azure NSG Hardening

## 1. Mục tiêu

Giới hạn phạm vi truy cập SSH vào máy chủ AZURE01 từ Internet, đồng thời đảm bảo các chức năng quản trị từ xa, giám sát và kiểm tra dịch vụ vẫn hoạt động sau khi thay đổi cấu hình bảo mật.

## 2. Môi trường thực hiện

| Thành phần | Thông tin |
|---|---|
| Target | AZURE01 |
| Cloud Provider | Microsoft Azure |
| Network Security Group | AZURE01-nsg |
| Virtual Network | vnet-kltn |
| Subnet | snet-japaneast-1 |
| Private IP | 172.16.0.4 |
| Public IP | 20.243.24.91 |
| Management Server | MON01 |
| Management Public IP | 14.191.94.48 |
| Ngày thực hiện | 06/12/2026 |

## 3. Kiểm tra cấu hình ban đầu

| Priority | Protocol | Port | Source | Action |
|---|---|---|---|---|
| 300 | TCP | 80 | Any | Allow |
| 310 | TCP | 9100 | 14.191.94.48/32 | Allow |
| 320 | TCP | 22 | Any | Allow |

Rule SSH ban đầu cho phép kết nối từ mọi địa chỉ IP, làm tăng phạm vi tiếp xúc của dịch vụ quản trị với Internet.

Node Exporter đã được giới hạn theo Public IP của mạng lab.

## 4. Thực hiện Hardening

Kiểm tra Public IP của MON01 và laptop quản trị trước khi thay đổi NSG.

Kết quả xác nhận cả hai thiết bị sử dụng chung Public IP 14.191.94.48.

Cập nhật rule SSH với Priority 320:

| Setting | Value |
|---|---|
| Source | IP Addresses |
| Source IP | 14.191.94.48/32 |
| Source Port | * |
| Destination | Any |
| Destination Port | 22 |
| Protocol | TCP |
| Action | Allow |
| Priority | 320 |

Giữ nguyên rule HTTP, Node Exporter và các Outbound Rules để không ảnh hưởng đến hoạt động hiện tại của hệ thống.

## 5. So sánh trước và sau Hardening

| Dịch vụ | Port | Before | After |
|---|---|---|---|
| SSH | 22 | Any | 14.191.94.48/32 |
| HTTP | 80 | Any | Any |
| Node Exporter | 9100 | 14.191.94.48/32 | 14.191.94.48/32 |

## 6. Kiểm thử sau Hardening

Thực hiện kiểm tra kết nối từ MON01 đến AZURE01.

| Test Case | Expected Result | Actual Result | Status |
|---|---|---|---|
| TCP SSH Connectivity | Connected | Connected | PASS |
| TCP Node Exporter Connectivity | Connected | Connected | PASS |
| Ansible SSH | pong | pong | PASS |
| Nginx HTTP | HTTP 200 | HTTP 200 | PASS |
| Node Exporter Metrics | HTTP 200 | HTTP 200 | PASS |

Kết quả: 5/5 kiểm tra chức năng thành công.

## 7. Vấn đề phát sinh

Trong lần kiểm tra đầu tiên sau khi thay đổi NSG, kết nối Ansible đến AZURE01 gặp lỗi SSH Connection Timed Out.

Các lần kiểm tra tiếp theo xác nhận TCP 22 và TCP 9100 có thể kết nối thành công.

Ansible vẫn ghi nhận cảnh báo timeout trong quá trình Python Interpreter Discovery, tuy nhiên kết quả thực thi cuối cùng trả về SUCCESS và pong.

Nguyên nhân timeout chưa được xác định chính xác. Vấn đề này được ghi nhận để tiếp tục đánh giá trong tuần 12 – Reliability and Stability Testing.

## 8. Hạn chế và lưu ý vận hành

- Rule SSH và Node Exporter phụ thuộc vào Public IP của mạng lab.
- Khi Public IP thay đổi, cần cập nhật NSG tương ứng.
- HTTP port 80 vẫn được mở công khai theo phạm vi triển khai hiện tại.
- Chưa thực hiện kiểm thử từ một Public IP ngoài danh sách được phép.
- Chưa có kết quả xác nhận SSH trực tiếp từ laptop sau khi thay đổi NSG.

## 9. Minh chứng

| Screenshot | Description |
|---|---|
| azure-nsg-baseline.png | Cấu hình NSG trước Hardening |
| azure-nsg-hardening.png | Cấu hình NSG sau Hardening |
| azure-nsg-verification.png | Kết quả kiểm thử kết nối sau Hardening |

## 10. Kết luận

Hoàn thành giới hạn nguồn truy cập SSH trên Azure Network Security Group.

Các chức năng quản trị bằng Ansible, truy cập Nginx và thu thập Node Exporter Metrics từ MON01 vẫn hoạt động sau khi thay đổi cấu hình.

Kết quả kiểm thử chức năng: PASS.

Độ ổn định của kết nối SSH cần tiếp tục được theo dõi trong tuần 12.
