# Monitoring Reliability

## Mục tiêu

Đánh giá độ ổn định của quá trình thu thập Metrics trên hệ thống Hybrid Cloud và đối chiếu với chỉ tiêu M05 trong cam kết sản phẩm.

Mục tiêu thu thập Metrics trong điều kiện vận hành bình thường là từ 99% trở lên trong 24 giờ.

## Môi trường thực hiện

| Thành phần | Thông tin |
|---|---|
| Monitoring Server | MON01 |
| Monitoring System | Prometheus |
| Scrape Interval | 15 giây |
| Monitoring Targets | 6 |
| Evaluation Window | 24 giờ |
| Ngày đánh giá | 16/12/2026 |

## Phương pháp đánh giá

Sử dụng dữ liệu lịch sử từ Prometheus để đánh giá tỷ lệ thu thập Metrics.

Tính tỷ lệ scrape thành công trên các mẫu đã ghi nhận:

```promql
avg_over_time(up[24h]) * 100
```

Tính tỷ lệ thu thập thành công so với số mẫu dự kiến trong 24 giờ:

```promql
sum_over_time(up[24h]) / 5760 * 100
```

Với Scrape Interval 15 giây, số mẫu dự kiến trên mỗi Target trong 24 giờ là:

86400 / 15 = 5760 mẫu.

Hai phép tính được sử dụng để phân biệt tỷ lệ scrape thành công trên dữ liệu hiện có và mức độ thu thập dữ liệu so với toàn bộ thời gian đánh giá.

## Kết quả Monitoring

| Target | Scrape Success Rate | 24-hour Successful Sample Coverage |
|---|---:|---:|
| MON01 | 100.00% | 7.41% |
| WEB01 | 100.00% | 7.41% |
| APP01 | 100.00% | 7.43% |
| WIN01 | 97.42% | 7.22% |
| AZURE01 | 89.91% | 6.67% |
| Prometheus | 100.00% | 7.41% |
| Average | 97.89% | 7.26% |

## Đánh giá kết quả

MON01, WEB01, APP01 và Prometheus đạt tỷ lệ scrape thành công 100% trên các mẫu đã ghi nhận.

WIN01 đạt tỷ lệ 97.42%, trong khi AZURE01 đạt 89.91%.

Kết quả của AZURE01 phù hợp với tình trạng kết nối Node Exporter không ổn định được ghi nhận trong quá trình kiểm thử kết nối Azure.

Tuy nhiên, số lượng mẫu hiện có chưa đủ để đại diện cho toàn bộ thời gian vận hành 24 giờ.

Khoảng thời gian thu thập mẫu tương đương khoảng 107 phút với Scrape Interval 15 giây.

Không sử dụng tỷ lệ scrape thành công trên dữ liệu hiện có để kết luận hệ thống đã đạt chỉ tiêu M05.

## Đối chiếu cam kết sản phẩm

| Metric | Target | Actual Result | Status |
|---|---|---|---|
| M05 - Metrics Collection Reliability | >= 99% trong 24 giờ vận hành bình thường | Chưa đủ dữ liệu 24 giờ | Not Evaluated |

Kết quả hiện tại được sử dụng để đánh giá sơ bộ độ ổn định và xác định các Target cần tiếp tục theo dõi.

## Hạn chế

- Chưa có đủ dữ liệu thu thập liên tục trong 24 giờ.
- Khoảng thời gian đánh giá có bao gồm các hoạt động kiểm thử gián đoạn dịch vụ.
- AZURE01 vẫn xuất hiện tình trạng kết nối không ổn định.
- Chưa xác định chính xác nguyên nhân làm giảm tỷ lệ scrape thành công trên WIN01.

## Kết luận

Đã thực hiện đánh giá sơ bộ Monitoring Reliability trên sáu Target.

Bốn Target đạt tỷ lệ scrape thành công 100% trên dữ liệu hiện có. Tỷ lệ trung bình của sáu Target đạt 97.89%.

Kết quả kiểm thử được lưu làm dữ liệu tham chiếu cho giai đoạn Performance and Metrics Evaluation.

Chỉ tiêu M05 sẽ được đánh giá chính thức khi có đủ dữ liệu trong 24 giờ vận hành bình thường.
