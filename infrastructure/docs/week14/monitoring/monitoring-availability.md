# Monitoring Availability Evaluation

## Mục tiêu

Tiếp tục đánh giá chỉ tiêu M05 – Metric Collection Availability theo nhận xét của GVHD tuần 13.

Mục tiêu cam kết là tỷ lệ thu thập Metrics thành công từ 99% trở lên trong 24 giờ liên tục.

## Thông tin thực nghiệm

| Thông số | Giá trị |
|---|---|
| Ngày thực hiện | 27/12/2026 |
| Monitoring Server | MON01 |
| Công cụ | Prometheus |
| Scrape Interval | 15 giây |
| Monitoring Targets | 6 |
| Thời gian đánh giá | 4 giờ |
| Số mẫu dự kiến mỗi target | 960 |

## Phương pháp đánh giá

Kiểm tra số lượng mẫu đã thu thập trong 24 giờ gần nhất.

```promql
count_over_time(up[24h])
```

Kết quả ghi nhận từ 1.083 đến 1.084 mẫu trên mỗi target, chưa đủ 5.760 mẫu dự kiến trong 24 giờ.

Thực hiện đánh giá trên cửa sổ 4 giờ liên tục bằng truy vấn:

```promql
round(sum_over_time(up[4h]) / 960 * 100, 0.01)
```

## Kết quả thực nghiệm

| Target | Successful Samples | Availability |
|---|---:|---:|
| MON01 | 960/960 | 100% |
| WEB01 | 960/960 | 100% |
| APP01 | 960/960 | 100% |
| WIN01 | 960/960 | 100% |
| AZURE01 | 960/960 | 100% |
| Prometheus | 960/960 | 100% |
| Tổng cộng | 5.760/5.760 | 100% |

## So sánh kết quả

| Chỉ số | Tuần 13 | Tuần 14 |
|---|---:|---:|
| Thời gian đánh giá | 15 phút | 4 giờ |
| Số target | 6 | 6 |
| Tổng số mẫu thành công | 360 | 5.760 |
| Monitoring Availability | 100% | 100% |

Thời gian quan sát tăng 16 lần so với tuần 13. Hệ thống duy trì tỷ lệ thu thập Metrics thành công 100% trong cửa sổ đánh giá.

## Giới hạn thực nghiệm

Môi trường Lab sử dụng các máy ảo VMware trên máy tính cá nhân nên chưa duy trì được thời gian vận hành liên tục 24 giờ.

Kết quả thu thập Metrics thành công trong 4 giờ không loại trừ tình trạng kết nối TCP không ổn định được ghi nhận khi kiểm tra riêng AZURE01.

## Kết luận

Hệ thống đạt tỷ lệ thu thập Metrics 100% trong 4 giờ thực nghiệm.

Chỉ tiêu M05 tiếp tục được ghi nhận ở trạng thái Pending cho đến khi có đủ dữ liệu đánh giá trong 24 giờ liên tục.
