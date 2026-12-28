# Azure Connectivity Analysis

## Mục tiêu

Kiểm tra nguyên nhân kết nối không ổn định giữa MON01 và AZURE01 đối với hai vấn đề DEF-07 và DEF-08 theo nhận xét của GVHD tuần 13.

Ngày thực hiện: 27/12/2026.

## Kiểm tra cấu hình Azure

| Thành phần | Kết quả |
|---|---|
| Virtual Machine | AZURE01 |
| VM Status | Running |
| Agent Status | Ready |
| Operating System | Ubuntu 24.04 |
| Region | Japan East |
| Network Interface | azure0181 |
| Public IP | 20.243.24.91 |
| Private IP | 172.16.0.4 |
| Network Security Group | AZURE01-nsg |

Public IP và Network Interface khớp với cấu hình triển khai hiện tại.

## Kiểm tra Network Security Group

| Port | Source | Action |
|---|---|---|
| TCP 22 | 14.191.94.48/32 | Allow |
| TCP 80 | Any | Allow |
| TCP 9100 | 14.191.94.48/32 | Allow |

Public IP của MON01 tại thời điểm kiểm tra là 14.191.94.48, khớp với địa chỉ được phép trong NSG.

## Kiểm tra dịch vụ nội bộ

Sử dụng Azure Run Command để kiểm tra trực tiếp các dịch vụ bên trong máy ảo.

| Dịch vụ | Trạng thái | Kết quả |
|---|---|---|
| SSH | Active | Port 22 Listening |
| Nginx | Active | HTTP 200 |
| Node Exporter | Active | HTTP 200 |

Các dịch vụ hoạt động bình thường tại thời điểm kiểm tra.

## Azure Network Watcher

Sử dụng IP Flow Verify để kiểm tra quy tắc bảo mật đối với kết nối TCP Inbound từ MON01.

| Port | Security Rule | Kết quả |
|---|---|---|
| 22 | SSH | Access allowed |
| 9100 | Allow-Prometheus-NodeExporter | Access allowed |

NSG cho phép cả hai luồng kết nối được kiểm tra. Không thay đổi cấu hình bảo mật hiện có.

## Kết quả kiểm tra kết nối

Thực hiện 10 lần kiểm tra TCP từ MON01 đến từng cổng dịch vụ trên AZURE01.

| Dịch vụ | Tuần 12 | Tuần 13 | Tuần 14 |
|---|---:|---:|---:|
| SSH | 60% | 70% | 80% |
| HTTP | 100% | Chưa đo | 100% |
| Node Exporter | 70% | 90% | 80% |

## Phân tích TCP bằng tcpdump

Thực hiện bắt gói tin trên AZURE01 và kiểm tra kết nối từ MON01.

| Nội dung | Kết quả |
|---|---:|
| SSH Connectivity | 9/10 |
| Node Exporter Connectivity | 8/10 |
| TCP SYN ghi nhận tại VM | 4 |
| TCP SYN-ACK phản hồi | 4 |
| Packets dropped by kernel | 0 |

Trong khoảng thời gian bắt gói, VM phản hồi đầy đủ các TCP SYN được ghi nhận.

Hai lần kết nối Node Exporter thất bại lúc 20:27:10 và 20:27:15 không ghi nhận gói SYN tương ứng tại VM.

Do thời gian bắt gói chưa bao phủ toàn bộ quá trình kiểm tra, kết quả chưa đủ để xác định chính xác vị trí xảy ra gián đoạn.

## Trạng thái Defect

| ID | Nội dung | Trạng thái |
|---|---|---|
| DEF-07 | SSH AZURE01 kết nối không ổn định | Open |
| DEF-08 | Node Exporter AZURE01 kết nối không ổn định | Open |

## Kết luận

Đã kiểm tra trực tiếp trạng thái VM, NIC, Public IP, NSG và các dịch vụ trên AZURE01.

Kết quả cho thấy các dịch vụ hoạt động bình thường và NSG cho phép các luồng kết nối được kiểm tra. Tuy nhiên, kết nối từ MON01 vẫn xảy ra timeout không liên tục.

Chưa đủ bằng chứng xác định nguyên nhân thuộc đường truyền Internet, NAT hoặc hạ tầng mạng Azure. Hai defect tiếp tục được theo dõi.
