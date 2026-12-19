# Nhật ký AI Application – Tuần 6

- Sinh viên: Nguyễn Thế Gia Bảo
- Công cụ: Cursor (Grok)
- Thời gian sử dụng: 02/11/2026 – 04/11/2026
- Số prompt: 20

## Mục đích sử dụng

Xây dựng Controlled Auto-remediation, bổ sung các cơ chế an toàn, giới hạn retry, cooldown, duplicate prevention và xử lý các trạng thái thất bại.

## Nhật ký Prompt

Bảng dưới đây tóm tắt nội dung từng prompt. Nội dung đầy đủ được lưu trong Week06-Application-AI.docx.

| STT | Thời gian | Nội dung prompt |
|---|---|---|
| 1 | 02/11 20:55 | Xây dựng Controlled Auto-remediation từ Alert, áp dụng allow-list, management pre-check, cooldown, duplicate prevention, retry limit, verification và manual fallback. |
| 2 | 02/11 21:53 | Khởi động Portal. |
| 3 | 02/11 21:59 | Kiểm tra nguyên nhân hệ thống không tự động restart dịch vụ. |
| 4 | 02/11 22:10 | Kiểm tra log và lý do Auto-remediation không thực thi. |
| 5 | 02/11 22:13 | Giảm cooldown xuống 2 phút. |
| 6 | 02/11 22:15 | Hiển thị log và nguyên nhân xử lý rõ ràng hơn. |
| 7 | 02/11 22:23 | Hoàn thiện decision flow, retry, blocked, verification failure, maintenance mode và diagnostic-only action. |
| 8 | 02/11 22:35 | Cải thiện hiệu năng và độ mượt của giao diện. |
| 9 | 02/11 22:47 | Dừng Portal. |
| 10 | 04/11 17:58 | Hoàn thiện bốn failure scenario trên WEB01, APP01 và WIN01, giữ nguyên production playbook và bổ sung guardrail. |
| 11 | 04/11 19:57 | Khởi động Portal để kiểm thử. |
| 12 | 04/11 20:03 | Kiểm tra việc chuyển sang Manual Required trước khi thực hiện Auto-remediation. |
| 13 | 04/11 20:09 | Tách retry state theo từng incident, không sử dụng retry count của incident cũ cho incident mới. |
| 14 | 04/11 20:42 | Đồng nhất logic xử lý failure giữa WEB01, APP01 và WIN01. |
| 15 | 04/11 21:04 | Sửa lỗi phân loại Execution Failed và Verification Failed dựa trên giai đoạn thất bại của Ansible. |
| 16 | 04/11 21:31 | Điều chỉnh thông báo Verification Failed trên WIN01, không retry khi execution thành công nhưng post-check thất bại. |
| 17 | 04/11 21:57 | Tổng hợp nội dung báo cáo tuần 6 dựa trên công việc và hình ảnh kiểm thử đã cung cấp. |
| 18 | 04/11 22:24 | Cập nhật tài liệu và mã nguồn lên GitHub theo cấu trúc đã thống nhất. |
| 19 | 04/11 22:41 | Xuất bản báo cáo Word. |
| 20 | 04/11 22:46 | Dừng Portal sau khi hoàn thành công việc. |

## Nội dung AI hỗ trợ

- Xây dựng Controlled Auto-remediation và Decision Flow.
- Bổ sung cooldown 120 giây, retry limit và duplicate prevention.
- Phân biệt Execution Failed, Verification Failed và Management Blocked.
- Hỗ trợ xử lý lỗi retry state giữa các incident.
- Cải thiện Job Detail, Audit Log và giao diện.
- Hỗ trợ tổng hợp tài liệu và báo cáo.

## Phần sinh viên tự thực hiện

Sinh viên phối hợp tạo các failure scenario trên WEB01, APP01 và WIN01, kiểm tra hành vi Auto-remediation và đối chiếu kết quả thực tế. Các job từ 32 đến 48 được giữ lại để phục vụ kiểm chứng.

## Xác nhận

Sinh viên kiểm tra, điều chỉnh và chịu trách nhiệm về mã nguồn, kết quả kiểm thử và nội dung báo cáo. AI không thay thế việc nghiệm thu trên môi trường lab.

## Tài liệu liên quan

https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/main/application/docs/week06

**Ngày lập nhật ký:** 17/12/2026

**Người lập:** Nguyễn Thế Gia Bảo
