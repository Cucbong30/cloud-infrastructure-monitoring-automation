# Week 13 – Performance & Metrics Evaluation

## Mục tiêu

Đánh giá hiệu năng sử dụng tài nguyên, khả năng thu thập Metrics và độ ổn định kết nối của hệ thống Hybrid Cloud. Đối chiếu kết quả thực nghiệm với các chỉ tiêu đã cam kết.

## Nội dung thực hiện

- Đánh giá CPU, RAM và Disk trên 5 máy chủ.
- Kiểm tra phạm vi giám sát của Prometheus.
- Đánh giá tỷ lệ thu thập Metrics trong 15 phút.
- Kiểm tra lại các vấn đề kết nối AZURE01.
- Tổng hợp kết quả phục hồi dịch vụ từ các lần kiểm thử trước.

## Kết quả

| Hạng mục | Kết quả | Trạng thái |
|---|---|---|
| Monitoring Coverage | 5/5 máy chủ | PASS |
| Prometheus Targets | 6/6 UP | PASS |
| Resource Utilization | 5/5 máy chủ | Completed |
| Monitoring Availability (15 phút) | 100% | Completed |
| SSH AZURE01 | 7/10 | Open |
| Node Exporter AZURE01 | 9/10 | Open |
| Monitoring Availability (24 giờ) | Chưa đủ dữ liệu | Pending |

## Hạn chế

- Môi trường Lab chưa duy trì hoạt động liên tục trong 24 giờ để đánh giá đầy đủ chỉ tiêu M05.
- Kết nối SSH và Node Exporter trên AZURE01 vẫn xảy ra timeout không liên tục.

## Kết luận

Hệ thống giám sát bao phủ đầy đủ 5 máy chủ. Tài nguyên sử dụng ở mức thấp trong thời gian khảo sát. Hai vấn đề kết nối AZURE01 tiếp tục được ghi nhận trong danh sách defect.
