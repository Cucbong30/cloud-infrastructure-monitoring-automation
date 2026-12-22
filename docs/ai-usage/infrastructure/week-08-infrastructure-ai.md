# Nhật ký AI Infrastructure – Tuần 8

- Sinh viên: Đỗ Đặng Thái Bảo
- Công cụ: Google Gemini
- Tuần thực hiện: 8

## Mục đích sử dụng

Xây dựng Operations Runbook, Action Matrix và kiểm thử Manual Remediation mà không bỏ qua các cơ chế an toàn đã triển khai.

## Prompt đã sử dụng

```text
I am building an infrastructure operations platform using Ansible.
Current targets:

WEB01: Nginx
APP01: Docker application
WIN01: Windows Exporter
AZURE01: Nginx on Azure

The system already supports controlled auto-remediation with:
management pre-check
execution
verification
retry
manual required

I now want to add Manual Remediation without bypassing the existing policy.

Please suggest:
1. a practical operations runbook structure
2. how manual remediation should reuse the same pre-check and verification logic
3. realistic failure states for execution failed, verification failed and management blocked
4. how to document the allowed action matrix for each target

Do not create fake playbook failures.
Use real infrastructure states.
```

## Nội dung AI phản hồi và sử dụng

| AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|
| Runbook gồm Detection, Action, Verification, Manual Recovery và Closure. | Xây dựng cấu trúc Runbook cho các target hiện có. |
| Manual Remediation phải sử dụng lại Management Pre-check và Verification. | Kiểm tra điều kiện thực thi trước và sau khi chạy action thủ công. |
| Tạo Execution Failed từ trạng thái service hoặc cấu hình thực tế. | Tạo tình huống lỗi trực tiếp trên target để kiểm tra Ansible. |
| Verification Failed xảy ra khi command thành công nhưng endpoint không hoạt động. | Kiểm tra trạng thái dịch vụ và kết quả Post-check. |
| Management Blocked phải được xác định trước khi gọi playbook. | Kiểm thử SSH/WinRM không khả dụng và xác nhận remediation bị chặn. |
| Action Matrix xác định rõ Target, Action, Verification và Risk. | Xây dựng danh sách các remediation action được phép thực hiện. |

## Kiểm chứng kết quả

- Kiểm tra các tình huống Manual Remediation trên môi trường lab.
- Xác minh trạng thái bằng systemctl, nginx -t, docker ps, curl và Ansible.
- Phối hợp với Application kiểm tra kết quả Execution, Verification và Audit.
- Giữ nguyên Production Playbook và tạo lỗi từ trạng thái thực tế của target.

## Xác nhận

Sinh viên sử dụng AI để tham khảo cấu trúc Runbook, Action Matrix và phương pháp kiểm thử. Toàn bộ kết quả đưa vào báo cáo được kiểm tra trực tiếp trên hệ thống thực tế.

**Người lập:** Đỗ Đặng Thái Bảo
