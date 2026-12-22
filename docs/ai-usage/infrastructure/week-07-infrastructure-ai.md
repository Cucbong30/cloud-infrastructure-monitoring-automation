# Nhật ký AI Infrastructure – Tuần 7

- Sinh viên: Đỗ Đặng Thái Bảo
- Công cụ AI: ChatGpt
- Tuần thực hiện: 7

## Mục đích sử dụng

Mở rộng Controlled Auto-remediation từ môi trường Local sang Microsoft Azure. Tham khảo các failure scenario thực tế trên AZURE01 và áp dụng lại Remediation Policy của tuần 6.

## Prompt đã sử dụng

```text
I am extending an existing controlled auto-remediation lab from local servers to an Azure Ubuntu VM.

Please suggest realistic Linux/Nginx failure scenarios for remediation success, execution failure, management channel unavailable, and verification failure.

Keep the production remediation logic unchanged. The failure should come from the actual target system state.
```

## Nội dung AI phản hồi và sử dụng

| AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|
| Dừng Nginx để tạo tình huống Service Down. | Kiểm thử remediation và xác minh HTTP sau recovery trên AZURE01. |
| Sử dụng cấu hình Nginx không hợp lệ để tạo Execution Failed. | Kiểm tra lỗi thực thi và giới hạn Retry theo policy. |
| Dừng SSH để tạo tình huống Management Channel Unavailable. | Kiểm tra Management Pre-check và xác nhận remediation bị chặn. |
| Chuyển HTTP service sang port 8081 để tạo Verification Failed. | Kiểm tra trường hợp Nginx chạy nhưng HTTP port 80 không hoạt động. |
| Giữ nguyên logic Controlled Auto-remediation đã triển khai. | Áp dụng lại Remediation Policy của tuần 6 cho AZURE01. |

## Kiểm chứng kết quả

- Tạo các tình huống lỗi trực tiếp trên Azure VM.
- Kiểm tra trạng thái bằng systemctl, nginx -t, ss, curl, SSH và Ansible.
- Phối hợp với Application đối chiếu Automation Job và Verification.
- Không thay đổi Production Playbook để tạo kết quả kiểm thử giả.

## Xác nhận

AI được sử dụng để tham khảo phương pháp xây dựng failure scenario. Sinh viên trực tiếp cấu hình, tạo lỗi, kiểm thử và xác minh kết quả trên AZURE01.

**Người lập:** Đỗ Đặng Thái Bảo
