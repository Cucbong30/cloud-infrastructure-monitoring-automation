# Monitoring Availability – M05

## 1. Mục tiêu

Theo góp ý của GVHD tuần 14, thực hiện đánh giá khả năng thu thập dữ liệu giám sát liên tục trong 24 giờ trên môi trường Hybrid Cloud.

Chỉ tiêu M05 yêu cầu tỷ lệ thu thập dữ liệu thành công đạt tối thiểu 99%.

## 2. Phương pháp thực hiện

| Thông số | Giá trị |
|---|---|
| Ngày ghi nhận kết quả | 02/01/2027 |
| Thời gian đánh giá | 24 giờ liên tục |
| Monitoring Server | MON01 |
| Công cụ | Prometheus |
| Scrape Interval | 15 giây |
| Tổng số target | 6 |
| Số mẫu dự kiến mỗi target | 5.760 |
| Tổng số mẫu dự kiến | 34.560 |
| Ngưỡng yêu cầu | ≥ 99% |

Truy vấn PromQL sử dụng để đánh giá:

```promql
round(sum_over_time(up[24h]) / 5760 * 100, 0.01)
```

Mỗi target có số mẫu dự kiến trong 24 giờ bằng:

```text
24 × 60 × 60 / 15 = 5.760 mẫu
```

## 3. Kết quả thực nghiệm

| Ngày kiểm tra | Target | Instance | Availability | Kết quả |
|---|---|---|---:|---|
| 02/01/2027 | MON01 | 192.168.10.10:9100 | 100% | PASS |
| 02/01/2027 | WEB01 | 192.168.10.11:9100 | 100% | PASS |
| 02/01/2027 | APP01 | 192.168.10.12:9100 | 100% | PASS |
| 02/01/2027 | WIN01 | 192.168.10.13:9182 | 100% | PASS |
| 02/01/2027 | AZURE01 | 20.243.24.91:9100 | 99,98% | PASS |
| 02/01/2027 | Prometheus | localhost:9090 | 100% | PASS |

## 4. So sánh kết quả

| Tiêu chí | Tuần 14 | Tuần 15 |
|---|---|---|
| Ngày kiểm tra | 27/12/2026 | 02/01/2027 |
| Thời gian đánh giá | 4 giờ | 24 giờ |
| Tổng số mẫu dự kiến | 5.760 | 34.560 |
| Tỷ lệ thấp nhất | 100% | 99,98% |
| Target đạt ngưỡng 99% | 6/6 | 6/6 |
| Trạng thái M05 | Chưa đủ thời gian đánh giá | PASS |

## 5. Vấn đề phát sinh

Trong quá trình thực nghiệm ngày 01/01/2027, máy tính chạy VMware chuyển sang trạng thái Sleep và Hibernate, làm gián đoạn quá trình thu thập dữ liệu của Prometheus.

Sau khi hệ thống hoạt động trở lại, nhóm tiếp tục duy trì môi trường lab và thực hiện đánh giá trên một cửa sổ 24 giờ mới, không cộng dồn dữ liệu từ các khoảng thời gian bị gián đoạn.

## 6. Kết luận

Cả 6/6 target đều đạt tỷ lệ thu thập dữ liệu thành công trên 99% trong cùng cửa sổ 24 giờ.

AZURE01 ghi nhận tỷ lệ thấp nhất là 99,98%. Các target nội bộ đạt 100%.

Kết quả phản ánh khả năng thu thập dữ liệu của hệ thống giám sát trong thời gian thực nghiệm, không đại diện cho mức độ sẵn sàng của toàn bộ dịch vụ ứng dụng.

**M05 – Monitoring Availability: PASS.**
