# Nhật ký AI Infrastructure – Tuần 12

- Sinh viên: Đỗ Đặng Thái Bảo
- Công cụ: ChatGPT
- Tuần thực hiện: 12

## Mục đích sử dụng

Xử lý các vấn đề bảo mật còn tồn tại, đánh giá độ ổn định của Monitoring và phối hợp kiểm thử khả năng phục hồi của hệ thống.

## Nội dung sử dụng AI

| Prompt | AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|---|
| Làm thế nào để thay đổi Ansible Vault Password mà không ảnh hưởng đến thông tin đăng nhập WIN01? | Backup Vault, tạo mật khẩu ngẫu nhiên, thực hiện Vault Rekey và kiểm thử Ansible. | Thay đổi Vault Password, kiểm tra giải mã và xác nhận WIN01 trả về pong. |
| Làm thế nào để đánh giá tỷ lệ thu thập Metrics trong 24 giờ bằng Prometheus? | Sử dụng PromQL để tính tỷ lệ scrape thành công và đối chiếu số mẫu dự kiến. | Thực hiện hai truy vấn, phân tích tỷ lệ thu thập và xác định dữ liệu chưa đủ 24 giờ. |
| Kiểm tra khả năng tự phục hồi của Alertmanager khi process bị dừng bất thường như thế nào? | Kiểm tra Restart Policy, mô phỏng process crash và xác minh Readiness. | Kiểm thử Alertmanager tự khởi động lại trên MON01 mà không thay đổi cấu hình systemd. |
| Tại sao Restart Docker Service thành công nhưng container vẫn không hoạt động? | Kiểm tra riêng trạng thái Docker Service và container, đối chiếu Remediation Action. | Xác nhận nguyên nhân Verification Failed và cung cấp kết quả cho Application. |

## Kiểm chứng kết quả

- Xác minh SHA-256 trực tiếp của 3 Production Playbook.
- Hoàn thành Vault Rekey với mật khẩu ngẫu nhiên 32 ký tự.
- Kiểm tra Vault Decryption và kết nối WIN01 thành công.
- Xác nhận Alertmanager tự phục hồi sau khi process bị dừng.
- Đánh giá Monitoring Availability và mức độ đầy đủ của dữ liệu.
- Phối hợp kiểm thử nhiều sự cố và khả năng phục hồi khi Prometheus không khả dụng.
- Ghi nhận SSH AZURE01 vẫn chưa hoàn toàn ổn định.

## Xác nhận

AI được sử dụng để tham khảo phương pháp bảo mật, kiểm thử và phân tích lỗi. Sinh viên trực tiếp thực hiện cấu hình, chạy lệnh và xác minh kết quả trên hệ thống.

Các nội dung chưa đạt hoặc chưa đủ dữ liệu được ghi nhận đúng trạng thái, không sử dụng kết quả giả định để kết luận PASS.

**Người lập:** Đỗ Đặng Thái Bảo
