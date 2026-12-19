# Nhật ký AI Infrastructure – Tuần 5

- Sinh viên: Đỗ Đặng Thái Bảo
- Công cụ: Gemini Argon 4 
- Tuần thực hiện: 5

## Mục đích sử dụng

Tham khảo các kịch bản Failure Handling, Management Pre-check và Post-execution Verification trên WEB01, APP01 và WIN01.

## Nội dung sử dụng AI

| Prompt (tóm tắt) | AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|---|
| Làm thế nào để phân biệt Execution Failed và Unreachable trong Ansible? | Phân biệt kết quả failed và unreachable trong Ansible Recap. | Đối chiếu output Ansible khi task thực thi lỗi hoặc target mất kết nối. |
| Kiểm tra kênh quản trị trước khi thực hiện remediation như thế nào? | Kiểm tra SSH và WinRM trước khi gọi playbook. | Kiểm thử SSH port 22 trên WEB01/APP01 và WinRM port 5985 trên WIN01. |
| Playbook chạy thành công có đồng nghĩa với dịch vụ đã phục hồi không? | Bổ sung Post-check để xác nhận trạng thái dịch vụ thực tế. | Kiểm tra HTTP port 80, 8080 và Windows Exporter port 9182 sau recovery. |
| Làm thế nào để tạo tình huống Verification Failed? | Tạo trường hợp execution thành công nhưng điều kiện xác minh không đạt. | Kiểm thử verification trên các port không đúng với dịch vụ thực tế. |
| Xử lý thế nào khi service down và management channel không khả dụng? | Chặn remediation trước execution và ghi rõ nguyên nhân. | Kiểm thử các tình huống SSH/WinRM down và phối hợp xác nhận Portal chặn playbook. |
| Kiểm tra hệ thống sau khi khôi phục SSH hoặc WinRM. | Kiểm tra lại management channel trước khi cho phép remediation. | Khôi phục kết nối quản trị, chạy lại Ansible và xác minh trạng thái dịch vụ. |

## Kiểm chứng kết quả

- Kiểm tra Management Pre-check trên ba target.
- Kiểm thử Execution Failed và Verification Failed.
- Kiểm tra khả năng chặn remediation khi SSH hoặc WinRM down.
- Xác minh dịch vụ sau khi khôi phục.
- Giữ lại kết quả thất bại để phân tích và cải tiến hệ thống.

## Xác nhận

AI được sử dụng để tham khảo các kịch bản kiểm thử và phương pháp phân loại lỗi. Sinh viên trực tiếp tạo sự cố, thực thi lệnh, kiểm tra kết quả và thu thập hình ảnh trên môi trường lab.

Nội dung prompt được tóm tắt từ nhật ký đã khai báo, không phải bản trích nguyên văn lịch sử Gemini.

**Người lập:** Đỗ Đặng Thái Bảo
