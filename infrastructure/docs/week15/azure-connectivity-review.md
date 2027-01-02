# Azure Connectivity Review

## 1. Mục tiêu

Tổng hợp kết quả kiểm tra kết nối AZURE01 theo góp ý của GVHD, đồng thời đánh giá khả năng duy trì giám sát máy chủ Azure trong 24 giờ liên tục.

## 2. Thông tin máy chủ

| Thông số | Giá trị |
|---|---|
| Virtual Machine | AZURE01 |
| Cloud Provider | Microsoft Azure |
| Region | Japan East |
| Operating System | Ubuntu Server 24.04 |
| Public IP | 20.243.24.91 |
| Private IP | 172.16.0.4 |
| Network Interface | azure0181 |
| Network Security Group | AZURE01-nsg |

## 3. Kết quả kiểm tra tuần 14

| Ngày kiểm tra | Hạng mục | Kết quả |
|---|---|---|
| 27/12/2026 | Virtual Machine | Running |
| 27/12/2026 | Azure VM Agent | Ready |
| 27/12/2026 | NIC và Public IP | Đúng cấu hình |
| 27/12/2026 | SSH, Nginx, Node Exporter | Active |
| 27/12/2026 | Nginx nội bộ | HTTP 200 |
| 27/12/2026 | Node Exporter nội bộ | HTTP 200 |
| 27/12/2026 | IP Flow Verify TCP 22 | Access allowed |
| 27/12/2026 | IP Flow Verify TCP 9100 | Access allowed |

Kết quả kiểm tra kết nối từ MON01:

| Ngày kiểm tra | Dịch vụ | Lần kiểm tra 1 | Lần kiểm tra 2 |
|---|---|---:|---:|
| 27/12/2026 | SSH – TCP 22 | 8/10 | 9/10 |
| 27/12/2026 | HTTP – TCP 80 | 10/10 | Không kiểm tra |
| 27/12/2026 | Node Exporter – TCP 9100 | 8/10 | 8/10 |

Phiên bắt gói bằng tcpdump ghi nhận 4 gói SYN đến máy chủ và 4 gói SYN-ACK phản hồi. Tuy nhiên, phiên bắt gói chưa bao phủ toàn bộ thời gian kiểm thử.

Ngày 29/12/2026, phía Application không truy cập được Azure Console để kiểm tra bổ sung.

## 4. Kết quả giám sát tuần 15

| Ngày kiểm tra | Hạng mục | Kết quả |
|---|---|---|
| 02/01/2027 | Target | AZURE01 |
| 02/01/2027 | Endpoint | 20.243.24.91:9100 |
| 02/01/2027 | Thời gian đánh giá | 24 giờ |
| 02/01/2027 | Scrape Interval | 15 giây |
| 02/01/2027 | Số mẫu dự kiến | 5.760 |
| 02/01/2027 | Monitoring Availability | 99,98% |
| 02/01/2027 | Ngưỡng yêu cầu | ≥ 99% |
| 02/01/2027 | M05 | PASS |

## 5. Đánh giá và giới hạn

Kết quả kiểm tra tuần 14 cho thấy máy ảo, cấu hình mạng và các dịch vụ nội bộ hoạt động bình thường tại thời điểm kiểm tra. NSG cho phép kết nối từ địa chỉ IP của mạng quản trị.

Hiện tượng timeout xuất hiện không liên tục trên đường kết nối công khai. Chưa đủ dữ liệu để xác định chính xác vị trí phát sinh mất gói.

Trong tuần 15, AZURE01 đạt tỷ lệ thu thập dữ liệu 99,98% trong 24 giờ. Kết quả này đáp ứng chỉ tiêu M05 nhưng chưa đủ cơ sở để xác nhận tình trạng timeout SSH đã được khắc phục hoàn toàn.

Nhóm giữ nguyên chính sách giới hạn truy cập NSG và tiếp tục ghi nhận vấn đề kết nối SSH trong danh sách hạn chế của hệ thống.
