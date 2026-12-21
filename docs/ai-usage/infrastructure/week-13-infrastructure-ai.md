# Nhật ký AI Infrastructure – Tuần 13

- Sinh viên: Đỗ Đặng Thái Bảo
- Công cụ: ChatGPT
- Tuần thực hiện: 13

## Mục đích sử dụng

Đánh giá tài nguyên máy chủ, khả năng thu thập dữ liệu của Prometheus và thời gian phục hồi Nginx trên WEB01 khi xử lý tự động và thủ công.

## Nội dung sử dụng AI

| Prompt (tóm tắt) | AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|---|
| Đánh giá CPU, RAM và dung lượng đĩa của các máy Linux và Windows như thế nào? | Đề xuất truy vấn PromQL riêng cho Node Exporter và Windows Exporter. | Đo CPU trung bình trong 5 phút, ghi nhận RAM và dung lượng đĩa tại thời điểm kiểm tra trên 5 máy chủ. |
| Có thể đánh giá Monitoring khi Lab không chạy liên tục 24 giờ không? | Dùng cửa sổ 15 phút và so sánh số lần thu thập thành công với 60 lần dự kiến trên mỗi target. | Chạy `sum_over_time(up[15m]) / 60 * 100` và ghi riêng kết quả ngắn hạn. Giữ M05 ở trạng thái chưa đủ dữ liệu. |
| Kiểm tra lại hai lỗi kết nối AZURE01 như thế nào? | Dùng `nc` từ MON01 để kiểm tra từng cổng TCP 10 lần. | So sánh kết quả cổng 22 và 9100 với tuần 12, tiếp tục theo dõi DEF-07 và DEF-08. |
| Portal chỉ hiển thị thời gian đến phút, làm sao đo thời gian phục hồi đến giây? | Dừng Nginx bằng Ansible, ghi thời điểm DOWN và dùng `curl` trên MON01 để phát hiện lần đầu WEB01 trả về HTTP 200. | Ghi lại thời gian phục hồi trong từng lần thử. Loại lần thử INC-119 khỏi phép tính trung bình vì thiếu thời điểm phục hồi chính xác đến giây. |
| So sánh thời gian phục hồi tự động và thủ công trên WEB01 như thế nào? | Tính trung bình từng nhóm và lấy mức chênh lệch chia cho thời gian trung bình xử lý thủ công. | Đối chiếu kết quả terminal của 3 lần tự động và 2 lần thủ công, tính tỷ lệ cải thiện trên các mẫu đã đo. |
| Tổng hợp báo cáo tuần 13 theo mẫu các tuần trước. | Đề xuất bảng kết quả, đối chiếu chỉ tiêu và liệt kê các vấn đề còn mở. | Dùng số liệu đo thực tế để lập báo cáo và ghi rõ giới hạn của từng phép đo. |

## Kiểm chứng kết quả

- Prometheus ghi nhận 6/6 target UP, gồm 5 máy chủ và Prometheus. Cửa sổ 15 phút cuối có 360/360 lần thu thập thành công.
- Trên AZURE01, kết nối TCP thành công 7/10 lần với cổng 22 và 9/10 lần với cổng 9100. Cả hai lỗi vẫn mở.
- WEB01 phục hồi tự động sau 21, 12 và 15 giây, trung bình 16 giây. Hai lần thủ công mất 127 và 68 giây, trung bình 97,5 giây.
- Thời gian trung bình giảm 83,59% trên các mẫu đã đo. Mốc kết thúc là lần đầu MON01 nhận HTTP 200. Thời điểm Portal nhận cảnh báo và hoàn tất xác minh cần được đối chiếu riêng với log ứng dụng.

## Xác nhận

Sinh viên trực tiếp thực hiện truy vấn Prometheus, chạy lệnh trên MON01 và phối hợp với thành viên phụ trách Application để kiểm thử WEB01. AI hỗ trợ xây dựng truy vấn, viết lệnh đo, tính toán và tổng hợp báo cáo.

**Người lập:** Đỗ Đặng Thái Bảo
 
