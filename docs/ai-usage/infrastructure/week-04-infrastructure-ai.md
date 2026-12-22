# Nhật ký AI Infrastructure – Tuần 4

- Sinh viên: Đỗ Đặng Thái Bảo
- Công cụ: ChatGPT 5.6
- Thời gian: 23/10/2026 – 27/10/2026

## Mục đích sử dụng

Tham khảo cách triển khai Ansible trên MON01, cấu hình SSH/WinRM, xây dựng playbook và xử lý các lỗi phát sinh trong quá trình tích hợp Automation với Portal.

## Nội dung sử dụng AI

Nội dung prompt và phản hồi dưới đây được tóm tắt từ lịch sử trao đổi và nhật ký đã khai báo.

| Prompt | AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|---|
| Triển khai Ansible Controller để quản lý Linux và Windows Server như thế nào? | Tham khảo cách tổ chức Inventory, sử dụng SSH cho Linux và WinRM cho Windows. | Cài đặt Ansible trên MON01, cấu hình Inventory và kiểm tra kết nối target. |
| Tại sao Ansible báo lỗi credential rejected khi kết nối WIN01? | Kiểm tra thông tin xác thực và định dạng username Windows. | Điều chỉnh username thành `WIN01\Administrator` và kiểm tra lại WinRM. |
| Làm thế nào để automation chạy từ Portal mà không yêu cầu nhập sudo password? | Kiểm tra cơ chế privilege escalation và quyền thực thi Ansible. | Điều chỉnh cấu hình quyền phù hợp với môi trường lab. |
| Tại sao playbook gặp lỗi Jinja khi sử dụng docker inspect? | Kiểm tra xung đột cú pháp giữa Jinja và Docker format. | Điều chỉnh cú pháp playbook và chạy thử trực tiếp trên APP01. |
| Portal cần sử dụng SSH key nào để kết nối với MON01? | Phân biệt SSH key trên laptop chạy Portal với SSH key của Ansible Controller. | Cấu hình kết nối SSH từ laptop tới MON01 và kiểm tra quá trình gọi playbook. |
| Kiểm tra kết quả recovery sau khi chạy Ansible như thế nào? | Đối chiếu trạng thái service, port và HTTP endpoint thay vì chỉ dựa vào kết quả thực thi. | Kiểm tra trực tiếp Nginx, Docker Container và Windows Exporter sau remediation. |

## Kiểm chứng kết quả

- Triển khai Ansible Controller trên MON01.
- Kiểm tra SSH tới WEB01 và APP01.
- Kiểm tra WinRM tới WIN01.
- Thực hiện ba kịch bản recovery trên target thật.
- Xác nhận Nginx, Docker Container và Windows Exporter hoạt động trở lại.
- Phối hợp với Application kiểm tra luồng Portal → MON01 → Ansible → Target.

## Xác nhận

AI được sử dụng để tham khảo cú pháp, phân tích lỗi và đề xuất phương án xử lý. Sinh viên trực tiếp cấu hình, thực thi playbook, tạo sự cố và xác minh kết quả trên môi trường lab.

Nhật ký được tổng hợp từ lịch sử trao đổi và tài liệu đã khai báo. Không còn đầy đủ prompt và phản hồi nguyên văn.

**Người lập:** Đỗ Đặng Thái Bảo
