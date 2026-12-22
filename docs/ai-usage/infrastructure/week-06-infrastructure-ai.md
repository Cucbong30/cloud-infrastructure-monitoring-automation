# Nhật ký AI Infrastructure – Tuần 6

- Sinh viên: Đỗ Đặng Thái Bảo
- Công cụ: Gemini Argon 4
- Tuần thực hiện: 6

## Mục đích sử dụng

Xây dựng các tình huống lỗi thực tế nhằm kiểm thử Controlled Auto-remediation, Failure Handling, Retry và Verification mà không thay đổi Production Playbook.

## Prompt đã sử dụng

```text
I am building a controlled auto-remediation lab using Ansible.
I need realistic failure scenarios for:

WEB01: Nginx
APP01: Docker container
WIN01: Windows Exporter

I want to test:
1. remediation success
2. execution failure
3. management channel unavailable
4. remediation succeeds but verification fails

Keep the production playbooks unchanged.
The failure should come from the actual target system state.
```

## Nội dung AI phản hồi và sử dụng

| AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|
| Sử dụng cấu hình Nginx không hợp lệ để tạo Execution Failed trên WEB01. | Kiểm thử lỗi thực thi và xác minh cấu hình bằng nginx -t. |
| Thay đổi tên container hoặc port mapping trên APP01 để tạo failure scenario. | Kiểm thử Execution Failed và Verification Failed dựa trên trạng thái Docker thực tế. |
| Thay đổi service binary path hoặc port của Windows Exporter trên WIN01. | Kiểm tra các tình huống lỗi Windows Service và Post-check. |
| Chặn remediation khi SSH hoặc WinRM không khả dụng. | Kiểm tra Management Pre-check và xác nhận không gọi playbook khi kênh quản trị down. |

## Kiểm chứng kết quả

- Kiểm thử bốn nhóm tình huống: Success, Execution Failed, Management Blocked và Verification Failed.
- Giữ nguyên Production Playbook trong quá trình tạo lỗi.
- Sử dụng systemctl, docker, nginx -t, ansible-playbook, Get-Service và sc.exe để xác minh.
- Điều chỉnh cú pháp sc.exe do AI đề xuất ban đầu gặp lỗi quoting.
- Phối hợp với Application kiểm tra Retry, Manual Required và kết quả Verification trên Portal.

## Xác nhận

Không sử dụng trực tiếp toàn bộ nội dung AI đề xuất. Sinh viên lựa chọn các tình huống phù hợp, điều chỉnh lệnh và kiểm tra trực tiếp trên môi trường lab trước khi ghi nhận kết quả.

**Người lập:** Đỗ Đặng Thái Bảo
