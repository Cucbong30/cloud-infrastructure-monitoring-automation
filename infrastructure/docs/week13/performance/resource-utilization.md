# Resource Utilization

## Mục tiêu

Đánh giá mức sử dụng CPU, RAM và Disk của các máy chủ trong môi trường Hybrid Cloud.

## Phương pháp thực hiện

- Công cụ giám sát: Prometheus.
- Linux: Node Exporter.
- Windows: Windows Exporter.
- CPU được tính trung bình trong 5 phút.
- RAM và Disk được ghi nhận tại thời điểm kiểm tra.
- Ngày thực hiện: 20/12/2026.

## Kết quả

| Server | CPU | RAM | Disk |
|---|---:|---:|---:|
| MON01 | 5.20% | 10.01% | 27.25% |
| WEB01 | 0.31% | 13.41% | 20.73% |
| APP01 | 0.66% | 14.44% | 20.94% |
| WIN01 | 5.58% | 18.10% | 12.95% |
| AZURE01 | 0.44% | 25.26% | 11.31% |

## Nhận xét

- WIN01 có mức sử dụng CPU cao nhất với 5.58%.
- AZURE01 có mức sử dụng RAM cao nhất với 25.26%.
- MON01 có tỷ lệ sử dụng Disk cao nhất với 27.25%.
- Chưa ghi nhận tình trạng quá tải tài nguyên tại thời điểm kiểm tra.

## Kết luận

Cả 5 máy chủ đều thu thập được đầy đủ thông tin CPU, RAM và Disk. Kết quả phản ánh trạng thái vận hành thông thường của môi trường Lab, chưa đánh giá khả năng chịu tải cao.
