# Nhật ký AI Infrastructure – Tuần 14

- Sinh viên: Đỗ Đặng Thái Bảo
- Công cụ: ChatGPT
- Tuần thực hiện: 14

## Mục đích sử dụng

Hỗ trợ phân tích kết nối Azure, đánh giá khả năng thu thập Metrics và chuẩn bị kịch bản bảo vệ khóa luận.

## Nội dung sử dụng AI

| Prompt (tóm tắt) | AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|---|
| Kiểm tra nguyên nhân timeout trên AZURE01 như thế nào? | Kiểm tra trạng thái VM, NIC, Public IP, NSG và dịch vụ nội bộ. | Đối chiếu cấu hình trên Azure Portal và thực hiện Azure Run Command. |
| Làm thế nào để xác định NSG có chặn kết nối không? | Sử dụng IP Flow Verify trong Azure Network Watcher. | Kiểm tra TCP 22 và 9100, cả hai đều trả về Access allowed. |
| Phân tích kết nối TCP không ổn định bằng cách nào? | Sử dụng tcpdump kết hợp kiểm tra kết nối từ MON01. | Đối chiếu các gói SYN và SYN-ACK, ghi nhận giới hạn của phiên bắt gói. |
| Đánh giá Monitoring khi chưa đủ 24 giờ dữ liệu như thế nào? | Tính tỷ lệ thu thập thành công trong cửa sổ quan sát thực tế. | Ghi nhận 5.760/5.760 mẫu thành công trong 4 giờ, giữ M05 ở trạng thái Pending. |
| Chuẩn bị kịch bản demo Infrastructure như thế nào? | Đề xuất các tình huống Monitoring, Auto-remediation và Approval Workflow. | Xây dựng tài liệu kịch bản demo phục vụ bảo vệ khóa luận. |
| Rà soát nhật ký AI và bảng giờ làm việc theo nhận xét của giảng viên. | Đề xuất đối chiếu tên công cụ, lịch sử commit và thời gian thực hiện. | Xác định các nội dung cần đính chính và bổ sung bảng giờ làm việc. |

## Kiểm chứng kết quả

- Kiểm tra trực tiếp cấu hình AZURE01 trên Azure Portal.
- Xác nhận trạng thái các dịch vụ bằng Azure Run Command.
- Đối chiếu kết quả Network Watcher và tcpdump.
- Thực hiện truy vấn PromQL trên MON01.
- Rà soát tài liệu và lịch sử commit trên GitHub.

## Xác nhận

Sinh viên trực tiếp thực hiện kiểm tra, thu thập dữ liệu và đánh giá kết quả. AI hỗ trợ đề xuất phương pháp kiểm tra, phân tích kết quả và tổng hợp tài liệu.

Các vấn đề chưa xác định được nguyên nhân hoặc chưa đủ dữ liệu đánh giá được giữ nguyên trạng thái thực tế.

**Người lập:** Đỗ Đặng Thái Bảo
