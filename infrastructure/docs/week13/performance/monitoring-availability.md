# Monitoring Availability

## Mục tiêu

Đánh giá phạm vi giám sát và tỷ lệ thu thập Metrics thành công trên hệ thống Hybrid Cloud.

## Thông tin kiểm tra

| Thông số | Giá trị |
|---|---|
| Ngày thực hiện | 20/12/2026 |
| Công cụ | Prometheus |
| Scrape Interval | 15 giây |
| Thời gian đánh giá | 15 phút |
| Số mẫu dự kiến mỗi target | 60 |

## Monitoring Coverage

```promql
up
```

Kết quả ghi nhận 6/6 target UP, bao gồm 5 máy chủ và Prometheus.

## Monitoring Availability

```promql
round(sum_over_time(up[15m]) / 60 * 100, 0.01)
```

| Target | Successful Samples | Availability |
|---|---:|---:|
| MON01 | 60/60 | 100% |
| WEB01 | 60/60 | 100% |
| APP01 | 60/60 | 100% |
| WIN01 | 60/60 | 100% |
| AZURE01 | 60/60 | 100% |
| Prometheus | 60/60 | 100% |

## Đánh giá

- Monitoring Coverage đạt 5/5 máy chủ, đáp ứng M01.
- Tổng số mẫu thu thập thành công đạt 360/360 trong cửa sổ 15 phút cuối.
- Các lần kiểm tra trước đó có ghi nhận gián đoạn thu thập Metrics trên một số target.
- Chưa đủ dữ liệu vận hành liên tục trong 24 giờ để kết luận M05.

## Kết luận

Hệ thống đạt tỷ lệ thu thập Metrics 100% trong cửa sổ đánh giá cuối cùng. Cần tiếp tục theo dõi trong thời gian dài hơn để đánh giá độ ổn định.
