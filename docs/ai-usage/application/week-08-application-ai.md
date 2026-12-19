# Nhật ký AI Application – Tuần 8

- Sinh viên: Nguyễn Thế Gia Bảo
- Công cụ: Cursor (Grok)
- Thời gian: 11/11/2026 – 13/11/2026
- Số prompt trong nhật ký gốc: 8

## Mục đích sử dụng

Hoàn thiện Manual Remediation, kiểm soát RBAC, Audit Trail, Duplicate Handling và Notification.

## Nội dung sử dụng AI

| Prompt (tóm tắt) | AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|---|
| Xây dựng Manual Remediation cho Admin và Operator, chặn Viewer tại backend. | Áp dụng RBAC trước khi thực thi và giữ nguyên remediation policy. | Kiểm tra quyền thực thi bằng ba tài khoản Admin, Operator và Viewer. |
| Phân biệt AUTO và MANUAL trong Job Detail và Audit Log. | Manual job lưu email, role người thực hiện; Auto job sử dụng actor SYSTEM. | Kiểm tra thông tin actor, role, target, action, mode và result. |
| Chặn yêu cầu remediation trùng khi job đang chạy. | Trả về DUPLICATE_SKIPPED và không gọi executor. | Kiểm thử duplicate request trên AZURE01 và kiểm tra trạng thái job. |
| Sửa lỗi Manual Remediation trên AZURE01 do sử dụng sai SSH key. | Không hardcode SSH key của AZURE01 trong Portal; sử dụng Ansible Inventory trên MON01. | Điều chỉnh inventory và kiểm tra lại Manual Remediation trên AZURE01. |
| Kiểm tra Execution Failed, Retry và Management Blocked. | Phân biệt Manual với Auto retry; kiểm tra management channel trước khi gọi playbook. | Tạo lỗi Nginx và gián đoạn SSH để kiểm tra trạng thái xử lý và notification. |
| Kiểm tra việc sử dụng Graphify trong quá trình phát triển. | Không lưu phản hồi AI riêng cho prompt này. | Rà soát môi trường và công cụ hỗ trợ phát triển. |
| Tổng hợp báo cáo tuần 8 và hình ảnh kiểm thử. | Không lưu phản hồi AI riêng cho prompt này. | Kiểm tra nội dung báo cáo và cập nhật tài liệu GitHub. |

Các prompt khởi động, dừng Portal và nội dung chi tiết được lưu trong nhật ký gốc.

## Kiểm chứng kết quả

- Kiểm tra RBAC bằng ba tài khoản thực tế.
- Thực hiện Manual Remediation trên WEB01 và AZURE01.
- Xác minh thông tin AUTO/MANUAL trong Audit Log.
- Kiểm tra Duplicate Handling và các notification liên quan.
- Thu thập 21 hình ảnh kiểm thử.
- Giữ lại Automation Job từ 60 đến 78 để đối chiếu.

## Xác nhận

Sinh viên trực tiếp kiểm tra hệ thống, điều chỉnh cấu hình và chịu trách nhiệm về mã nguồn, kết quả thực nghiệm và báo cáo. Private key không được commit lên GitHub.

**Ngày lập nhật ký:** 17/12/2026

**Người lập:** Nguyễn Thế Gia Bảo
