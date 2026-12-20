# Recovery Performance

## Mục tiêu

Đánh giá thời gian thực thi các tác vụ phục hồi dịch vụ trên môi trường Hybrid Cloud.

## Phương pháp đánh giá

Sử dụng kết quả kiểm thử Service Recovery đã thực hiện ở tuần 10 để làm cơ sở đối chiếu hiệu năng.

## Kết quả

| Server | Dịch vụ | Recovery Execution Time |
|---|---|---:|
| WEB01 | Nginx | 2.116s |
| APP01 | Docker | 2.570s |
| WIN01 | Windows Exporter | 3.612s |
| AZURE01 | Nginx | 5.247s |
| Average | | 3.386s |

## Nhận xét

- Cả 4 trường hợp đều phục hồi dịch vụ thành công.
- WEB01 có thời gian thực thi thấp nhất.
- AZURE01 có thời gian thực thi cao nhất.
- Thời gian thực thi trung bình đạt 3.386 giây.

## Giới hạn đánh giá

Kết quả trên chỉ phản ánh thời gian thực thi tác vụ phục hồi.

Chỉ tiêu MTTR cần được đánh giá từ thời điểm phát sinh
sự cố đến khi hệ thống xác nhận dịch vụ phục hồi thành công
thông qua kiểm thử tích hợp với Application.
