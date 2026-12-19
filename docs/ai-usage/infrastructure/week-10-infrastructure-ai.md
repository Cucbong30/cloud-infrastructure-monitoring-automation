# Nhật ký AI Infrastructure – Tuần 10

- Sinh viên: Đỗ Đặng Thái Bảo
- Công cụ: ChatGPT
- Tuần thực hiện: 10

## Mục đích sử dụng

Rà soát Production Playbook, xử lý lỗi Ansible Vault và phối hợp kiểm thử Incident Management trên môi trường Hybrid Cloud.

## Nội dung sử dụng AI

| Prompt | AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|---|
| Kiểm tra và tối ưu các remediation playbook hiện tại. | Bổ sung service status, port check, HTTP verification và timeout. | Cập nhật playbook và kiểm thử trực tiếp trên target thật. |
| Phân tích lỗi Vault khi chạy Ansible non-interactive. | Sử dụng Vault Password File và giới hạn quyền truy cập file. | Cấu hình trên MON01 và kiểm thử lại kết nối, thực thi playbook trên WIN01. |
| Tại sao Docker Service Down nhưng hệ thống vẫn chạy LOW Remediation? | Phân biệt Container Down và Docker Service Down trước khi lựa chọn action. | Kiểm tra trạng thái Docker thực tế và phối hợp với Application điều chỉnh logic phân loại sự cố. |

## Kiểm chứng kết quả

- Rà soát cấu hình và các Production Playbook.
- Kiểm tra Ansible Vault trong chế độ non-interactive.
- Xác minh kết quả remediation bằng trạng thái service và HTTP endpoint.
- Phối hợp kiểm thử Incident, Approval, Automation Job và Verification.
- Ghi nhận các lỗi phát sinh và kết quả xử lý thực tế.

## Xác nhận

AI được sử dụng để hỗ trợ phân tích lỗi và đề xuất phương án kỹ thuật. Sinh viên trực tiếp cập nhật cấu hình, kiểm thử trên target và chịu trách nhiệm về kết quả thực nghiệm.

Nội dung prompt và phản hồi được tổng hợp từ nhật ký AI đã khai báo.

**Người lập:** Đỗ Đặng Thái Bảo
